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
        <td>ML model Analysis, Model evaluation</td> 
    </tr>
    <tr>
        <td>Attaluri, Lalith Chandra</td>
        <td>la4kf@mail.umkc.edu</td>
        <td>04</td>
        <td>11</td>
        <td>Data cleaning, Geographical Visualization, Classification Report</td>
    </tr>
    <tr>
        <td>Udaya Byredy</td>
        <td>ubx35@mail.umkc.edu</td>
        <td>04</td>
        <td>25</td>
        <td>Bargraph Visualization, Documentation</td>
    </tr>

</table>

# Approach:
As the dataset is crimes in Chicago from 2001 to 2017 we have planned to classify the crimes based on the Primary Type of the crime. Hence we have implemented **_Classification_** approach in **_Supervised Learning_**. We have till now implemented K-Nearest Neighbors Machine learning model and we are planning to implement one of the classifier models in Neural Networks.
# Description of Data Set:
 The dataset we used is “Chicago Crimes Dataset” that comprises of reported incidents of crime (with the exception of murders where data exists for each victim) that occurred in the City of Chicago from 2001 to 2017. 
Please find the description of each column below

ID - Unique identifier for the record.
Case Number - The Chicago Police Department RD Number which is unique to the incident.
Date - Date when the incident occurred.
Block - The partially redacted address where the incident occurred, placing it on the same block as the actual address.
IUCR - The Illinois Unifrom Crime Reporting code. This is directly linked to the Primary Type and Description.
* **Primary Type** - The primary description of the IUCR code.
* **Description** - The secondary description of the IUCR code, a subcategory of the primary description.
* **Location Description** - Description of the location where the incident occurred.
* **Arrest** - Indicates whether an arrest was made.
* **Domestic** - Indicates whether the incident was domestic related as defined by the Illinois Domestic Violence Act.
* **District** - Indicates the police district where the incident occurred.
* **Ward** - The ward (City Council district) where the incident occurred. 
* **Community Area** - Indicates the community area where the incident occurred. Chicago has 77 community areas. 
* **FBI Code** - Indicates the crime classification as outlined in the FBI's National Incident-Based Reporting System. 
* **X Coordinate** - The x coordinate of the location where the incident occurred in State Plane Illinois East NAD 1983 projection. 
* **Y Coordinate** - The y coordinate of the location where the incident occurred in State Plane Illinois East NAD 1983 projection. 
* **Year** - Year the incident occurred.
* **Updated On** - Date and time the record was last updated.
* **Latitude** - The latitude of the location where the incident occurred. 
* **Longitude** - The longitude of the location where the incident occurred. 
* **Location** - The location where the incident occurred in a format that allows for creation of maps and other geographic operations on this data portal.
# Algorithm:
* Initially we have imported the dataset which consists of 4 csv files. Here for fast processing we have limited the records to 50K in each csv file and then we concatenate the all the dataframes to a single dataframe.
* Please find the dataframe description below

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/dataset_info.PNG)

* We have dropped unnecessary columns which are listed below
'Unnamed: 0', 'Case Number', 'IUCR', 'Updated On', 'FBI Code', 'Beat', 'Location'
* Here we have replaced the most infrequent cateogories in Location Description and Description columns with OTHERS
* We have plotted the number of crimes with respect to Districts on a geograpthical map.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/district_map.PNG)

* We have plotted the number of crimes with respect to Wards on a geograpthical map.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/ward_map.PNG)

* We have plotted monthly crimes for different years.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/crimes_monthly_year.PNG)

* We have plotted Crimes count with respect to Primary types which looks unbalanced.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/crimes_cateogory_unbalanced.PNG)

* To make the data balanced we have replaced the least 12 crime categories with others and plotted the graph again.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/crimes_cateogory_balanced.PNG)

* We plotted a heatmap to calculate the correlation of features.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/corr_plot.PNG)

* We have calculated the correlation of features with target which is primary_type.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/corr_target.PNG)

* We have selected only features which have correlation greater than 0.1 which are Description and Arrest
* Then we have implemented K Nearest Neighbors Machine learning model and predicted the result.
* Please find the evaluation scores of our model below.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/eval_results.PNG)

* Then finally we have extracted the classification report.

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/class_report_values.PNG)

![](https://github.com/LalithChandraAttaluri/Python_ML_Masters_Project/blob/master/Documentation/class_report_plot.PNG)

# Tasks Remaining:
* As KNN model accuracy is 72.7% we are planning to implement a Neural networks model and like to cross verify the improvement in Accuracy.
* Static Front end that consists of our results.
