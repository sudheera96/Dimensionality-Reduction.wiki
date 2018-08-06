## 1. Confusion Matrix

Confusion Matrix is the NxN matrix.Where N is the number of class predicted. Confusion matrix descries the performance of the model on the test data which the positive values are known.

I am describing the confusion matrix on binary classification.

![1](https://www.dataschool.io/content/images/2015/01/confusion_matrix_simple2.png)

* possibility of predictions are two classes YES and NO. If we are predicting the presence of disease Yes would mean we have the disease and NO we don't have the disease.

* n=165 means the total predictions are 165. i.e 165 patients are being tested for presence of disease.

* outof 165 we predicted presence of disease as 110 and no as 55.

* But in reality 105 having disease and 60 not.

### Terms for Confusion Matrix:
**True Positive(TP):**
We predicted yes and do have the yes i.e(presence of disease)

**True Negative(TN):**
We predicted no, and they don't have the disease.

**False positives (FP):**
We predicted yes, but they don't actually have the disease. (Also known as a "Type I error.")

**False negatives (FN):**
We predicted no, but they actually do have the disease. (Also known as a "Type II error.")
![1](https://www.dataschool.io/content/images/2015/01/confusion_matrix2.png)

**Accuracy:** 
Overall, how often is the classifier correct?
(TP+TN)/total = (100+50)/165 = 0.91

**Misclassification Rate:**
Overall, how often is it wrong?
(FP+FN)/total = (10+5)/165 = 0.09
equivalent to 1 minus Accuracy
also known as "**Error Rate**"

**True Positive Rate:**
When it's actually yes, how often does it predict yes?
TP/actual yes = 100/105 = 0.95
also known as "**Sensitivity**" or "**Recall**"

**False Positive Rate:**
When it's actually no, how often does it predict yes?
FP/actual no = 10/60 = 0.17

**Specificity:** 
When it's actually no, how often does it predict no?
TN/actual no = 50/60 = 0.83
equivalent to 1 minus False Positive Rate

**Precision:** 
When it predicts yes, how often is it correct?
TP/predicted yes = 100/110 = 0.91

**Prevalence:** 
How often does the yes condition actually occur in our sample?
actual yes/total = 105/165 = 0.64

**F Score:** 
This is a weighted average of the true positive rate (recall) and precision.
The F-score has been widely used in the natural language processing literature, such as the evaluation of named entity recognition and word segmentation.

