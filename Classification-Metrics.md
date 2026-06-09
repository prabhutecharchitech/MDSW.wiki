## Basics

* True Positive TP - predicted postive and its correct
* False Positive FP- Predicted positive and its wrong
* True Negative TN- predicted negative and its correct
* False Negative FN- predicted negative and its wrong


|predicted/real|	Real Ng |	Real Ps |
|:-|-|-:|
|Negative|	TN|	FN|
|Positive|	FP|	TP|


### Accuracy
$$
Accuracy = \frac{TP+TN}{TP + TN + FP + FN}
$$

In ideal condition if accuracy is 100% then we hardly have any need for other kinds of metrics. But accuracy is never hundred percent in reality, it can be very close to 100, like 99%. But if the 1% predicts a person to be negative while they may actually have cancer, we might end up not treating that one person and end in a morally disastrous situation. Those are situations where other parameters are required, that focus' on either side of the prediction like TP or TN. 

Another reason why accuracy does not reflect reality is due to reason, that we rarely get data that has balanced share of classes. Accuracy is not useful at cases when data is not balanced and accuracy does not reflect the nature of the data on which it is trained. If the data sample has majority of data reflecting one class while rest of class(s) remain to be minority, then larger value of accuracy might be due to majority class of the data.

- Accuracy is not useful on imbalanced data
- Error types not distinct (FP or FN)
- Cost of error not reflected
- Multi-class problems not addressed
- Confidence in prediction not known due above issues


<img width="769" height="284" alt="image" src="https://github.com/user-attachments/assets/c653f063-e22d-4a62-9360-9e695c790885" />

> **Accuracy:** _precentage of corrrect prediction **on given data**_
- how far am I correct
> **Precision:** _Percetage of predictions that has real postives_
- how precise am I in my positive prediction
> **Sensitivity:** _Percentage of real positives predicted_
- how sensitive am I to real positives
> **Specificity:** _Percentage of real negatives predicted_
- how specific am I about real negatives