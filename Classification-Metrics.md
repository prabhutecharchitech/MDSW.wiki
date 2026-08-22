
## Basics

* True Positive TP - correct predicted positive
* False Positive FP- wrong Predicted positive
* True Negative TN- correct predicted negative
* False Negative FN- wrong predicted negative

<img width="501" height="136" alt="image" src="https://github.com/user-attachments/assets/8ff4769b-55ad-4f88-8f33-7933b0e4cec4" />

<img width="725" height="526" alt="image" src="https://github.com/user-attachments/assets/f0c742bd-4f8c-4969-804b-0a9a18607f91" />





|predicted/real|	Real Neg |	Real Pos |
|:-|-|-:|
|Negative|	TN|	FN|
|Positive|	FP|	TP|


### Accuracy
$$
Accuracy = \frac{TP+TN}{TP + TN + FP + FN}
$$

In ideal condition if accuracy is 100% then we hardly have any need for other kinds of metrics. But accuracy is never hundred percent in reality, it can be very close to 100, like 99%. But if the 1% predicts a person to be negative while they may actually have cancer, we might end up not treating that one person and end in a morally disastrous situation. Those are situations where other metrics are required, that focus' on either side of the prediction like TP or TN. 

Another reason why accuracy does not reflect reality is that, we rarely get data that has balanced share of classes. Accuracy is not useful in cases where data is not balanced and accuracy does not reflect the nature of the data on which it is trained. If the data sample has majority of data reflecting one class while other class remain to be minority, then larger value of accuracy might be due to majority class of the data.

- Accuracy is not useful on imbalanced data
- Error types not distinct (FP or FN)
- Cost of error not reflected
- Multi-class problems not addressed
- Confidence in prediction not known due above issues


<img width="769" height="284" alt="image" src="https://github.com/user-attachments/assets/c653f063-e22d-4a62-9360-9e695c790885" />

> **Accuracy:** _Percentage of correct prediction **on given data**_
- How true are your predictions

$$
\frac{\text{All correct predictions (TP + TN)}}{\text{All predictions (TP + TN + FP + FN)}}
$$

> **Precision:** _Percentage of positive predictions that are correct_
- How true are your positive predictions

$$
\frac{\text{Correct positive predictions (TP)}}{\text{Total Positive predictions (TP + FP)}}
$$

> **Sensitivity/Recall:** _Percentage of real positives predicted_
- What percentage of real positives are predicted

$$
\frac{\text{Correct positive predictions (TP)}}{\text{Total real postives (TP + FN)}}
$$

> **Specificity:** _Percentage of real negatives predicted_
- What percentage of real negatives are predicted

$$
\frac{\text{Correct negative predictions (TN)}}{\text{Total real negatives (TN + FP)}}
$$

**Example:**
You are fishing. And you intend to catch only fishes, and not any other sea creature. Now you are pulling the net with loads of creatures caught on it.
You are starting to collect whatever you think is fish and put it in fish tub, and what ever you think is not fish you release to water.

1. Accuracy: *<b>Percentage of</b>* your **correct decisions**, *<b>out of</b>* **total decisions** made, to collect or release creatures from net
1. Precision: *<b>Percentage of</b>* **real fish out of all creatures** you collected *<b>in tub</b>*
1. Sensitivity: *<b>Percentage of</b>* **real fish collected** in tub, *<b>out of</b>* all **real fish caught** on net
1. Specificity: *<b>Percentage of</b>* **real non-fish creatures** you *released* from net, *<b>out of</b>* all **actual non-fish creatures** that was *caught* on net

### Precision and Sensitivity effects on each other
When we want to make sure we don't miss any real fish on net (i.e. **increase sensitivity**), we might tend to collect as much as possible in tub by relaxing rejection criteria of creatures, and we might end up having more non-fish creatures in tub. This reduces Precision of the collection in tub. 
So **increase in sensitivity tends to reduce precision**. 

But if we try to ensure that tub does not have any non-fish creatures then number of fish we might reject, through strict selection criteria, will be higher. So **increase in precision will reduce sensitivity**. On contrary **increase in precision increases specificity**

## Summary:
**Accuracy**: _Ensure maximum correct decisions_ - (Judgement is very **ACCURATE**)

**Precision**: _Ensure almost all positives are selected_ - (Selection should **PRECISE**LY contain only positive)

**Sensitivity**: _Select almost all available positives_ - (**SENSITIVE** to any traits of positive)

**Specificity**: _Reject almost all available negatives_ - (Very **SPECIFIC** about not letting negatives)