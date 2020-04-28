# Team Details
<table>
    <tr>
        <th>Student</th>
        <th>Email</th>
        <th>Team ID</th>
        <th>Class ID</th>
        <th>Contribution</th>
    </tr>
    <tr>
        <td>Bhashitha Siddareddy</td>
        <td>bstkg@mail.umkc.edu</td>
        <td>04</td>
        <td>04</td>
        <td>Ensemble Model</td> 
    </tr>
    <tr>
        <td>Lalith Chandra Attaluri</td>
        <td>la4kf@mail.umkc.edu</td>
        <td>04</td>
        <td>11</td>
        <td>Neural Networks Model</td>
    </tr>
    <tr>
        <td>Udaya Byredy</td>
        <td>ubx35@mail.umkc.edu</td>
        <td>04</td>
        <td>25</td>
        <td>Random Forest Classifier Model</td>
    </tr>

</table>

## Summary of Increment 1:
In Increment 1 we imported the data set and performed data cleaning. Then we have performed geographical visualization of District and wards crimes, monthly crime data and crime statistics according to primary crime type. Correlation had been performed to select relevant features and with the selected relevant features we have built KNN classification model whose accuracy is observed as 72.78%.

## Objectives of Increment 2:
* In this increment we are intended to improve the accuracy of KNN model which is 72.78% by implementing a Neural networks model.
* Also we have implemented Random Forest classifier.
* Finally we have implemented Ensemble model which combines all the features of previous 3 models to improve the accracy.

## Algorithm:
### Neural Networks Model:
We have implemented the MLP Classifier which is a Neural networks model and predict the result using test data. Please find the evaluation scores of the model below.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/Increment%202/eval_results_neural.PNG)

We can observe that accuracy had been improved to 76.67%
Then we have extracted the classification report of the model.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/Increment%202/class_report_values_neural.PNG)

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/Increment%202/class_report_neural.PNG)

### Random Forest Classifier:
We have implemented the Random Forest Classifier and predict the result using test data. Please find the evaluation scores of the model below.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/Increment%202/eval_results_random_forest.PNG)

Then we have extracted the classification report of the model.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/Increment%202/class_report_values_random_forest.PNG)

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/Increment%202/class_report_random_forest.PNG)

### Ensemble Model:
At last we have built a Voting classifier which is an Ensemble model that takes the features from above three models and predicts the result using test data. Please find the evaluation results of the model below.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/Increment%202/eval_results_ensemble_model.PNG)

Than we have extracted the evaluation results of the model.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/Increment%202/class_report_values_ensemble_model.PNG)

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/Increment%202/class_report_ensemble_model.PNG)

## Advantages and Disadvantages of each approach:
* In KNN classifier approach accuracy is just 72.7% but the execution speed is high.
* Whereas for MLP classifier(Neural Network model) the accuracy is improved to 76.67% but the execution speed had be dropped to a drastic level.
* Finally ensemble model, even though it had less execution speed it combines the features of all the earlier models to improve the accuracy.

## Remaining Tasks for final submission:
_Static Front end that consists of our results._

**_Jupyter notebook had been used to execute the source code._**