Here is a complete Python example using `pypdf`, `langchain-text-splitters`, `openai`, and `pinecone` to parse a curriculum PDF, chunk it with overlap, attach curriculum + HITL metadata, generate embeddings, and batch-upsert into a Pinecone serverless index.

### Setup

```bash
pip install pinecone pypdf langchain-text-splitters openai

```

```bash
export PINECONE_API_KEY="your-pinecone-api-key"
export OPENAI_API_KEY="your-openai-api-key"

```

---

### Python Code: Embed & Upsert a Curriculum PDF

```python
import os
from langchain_text_splitters import RecursiveCharacterTextSplitter
from openai import OpenAI
from pinecone import Pinecone, ServerlessSpec
from pypdf import PdfReader

# 1. Initialize clients
pc = Pinecone(api_key=os.environ["PINECONE_API_KEY"])
openai_client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])

INDEX_NAME = "curriculum-rag"
EMBED_MODEL = "text-embedding-3-small"
EMBED_DIM = 1536  # Matches text-embedding-3-small default dimension

# 2. Create serverless index if it does not exist
if not pc.has_index(INDEX_NAME):
    pc.create_index(
        name=INDEX_NAME,
        dimension=EMBED_DIM,
        metric="cosine",
        spec=ServerlessSpec(cloud="aws", region="us-east-1"),
    )

index = pc.Index(INDEX_NAME)


def extract_pages(pdf_path: str) -> list[tuple[int, str]]:
    """Extract (page_number, text) from a PDF."""
    reader = PdfReader(pdf_path)
    pages = []
    for idx, page in enumerate(reader.pages, start=1):
        text = (page.extract_text() or "").strip()
        if text:
            pages.append((idx, text))
    return pages


def chunk_curriculum_pages(
    pages: list[tuple[int, str]],
    doc_id: str,
    doc_version: str,
    grade: int,
    subject: str,
    approval_status: str = "draft",
) -> list[dict]:
    """Split pages into overlapping chunks with curriculum & HITL metadata."""
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=1000,
        chunk_overlap=150,
        separators=["\n\n", "\n", ". ", " ", ""],
    )

    records = []
    for page_num, page_text in pages:
        chunks = splitter.split_text(page_text)
        for chunk_idx, chunk_text in enumerate(chunks):
            vector_id = f"{doc_id}_{doc_version}_p{page_num}_c{chunk_idx}"
            records.append(
                {
                    "id": vector_id,
                    "text": chunk_text,
                    "metadata": {
                        "doc_id": doc_id,
                        "doc_version": doc_version,
                        "grade": grade,
                        "subject": subject,
                        "page": page_num,
                        "chunk_index": chunk_idx,
                        "approval_status": approval_status,  # "draft" | "approved"
                        "text": chunk_text,  # Stored so RAG/agents can read chunk text directly
                    },
                }
            )
    return records


def embed_and_upsert(records: list[dict], namespace: str, batch_size: int = 100) -> None:
    """Embed text in batches and upsert vectors into Pinecone."""
    for start in range(0, len(records), batch_size):
        batch = records[start : start + batch_size]
        texts = [r["text"] for r in batch]

        response = openai_client.embeddings.create(
            model=EMBED_MODEL,
            input=texts,
        )

        vectors = []
        for item, emb_data in zip(batch, response.data):
            vectors.append(
                {
                    "id": item["id"],
                    "values": emb_data.embedding,
                    "metadata": item["metadata"],
                }
            )

        index.upsert(vectors=vectors, namespace=namespace)
        print(f"Upserted {start + len(batch)}/{len(records)} chunks to namespace '{namespace}'")


if __name__ == "__main__":
    pdf_file = "grade8_science_ch12.pdf"
    pages = extract_pages(pdf_file)

    chunks = chunk_curriculum_pages(
        pages=pages,
        doc_id="sci_ch12",
        doc_version="v1",
        grade=8,
        subject="Science",
        approval_status="draft",  # Keep "draft" until HITL approves
    )

    # Use a namespace per school/district/curriculum cycle for clean isolation
    embed_and_upsert(chunks, namespace="district_a_2026")

```

---

### Querying with Metadata Filters (Example for Live RAG Q&A)

Once content passes HITL review, update `approval_status` to `"approved"` (e.g., via `index.update(id=..., set_metadata={"approval_status": "approved"}, namespace="district_a_2026")`) and filter queries so unapproved drafts aren't served to students:

```python
query_text = "How does photosynthesis convert light energy?"
query_vec = (
    openai_client.embeddings.create(model=EMBED_MODEL, input=[query_text])
    .data[0]
    .embedding
)

results = index.query(
    namespace="district_a_2026",
    vector=query_vec,
    top_k=5,
    include_metadata=True,
    filter={
        "grade": {"$eq": 8},
        "subject": {"$eq": "Science"},
        "approval_status": {"$eq": "approved"},
    },
)

for match in results.matches:
    print(match.id, round(match.score, 3), match.metadata["page"])

```

### Practical Notes for Heavy Curriculum PDFs

* **Scanned/image-heavy PDFs or math/diagrams:** `pypdf` extracts text layers only; if your curriculum PDFs have scanned pages, equations, or tables, swap `extract_pages` for a layout/OCR parser (such as PyMuPDF or a document parser) before chunking.
* **Metadata size limit:** Keep the `text` field inside metadata reasonable so you stay comfortably under Pinecone's per-vector metadata size limit, and include `trace_id` or `ingestion_job_id` if you want to link chunks back to your ingestion logs.