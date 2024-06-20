Given Dataset

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/4bd580f4-90c5-4793-bdaa-64f8dac60fd3)

By reading this dataset in Google Colab, there are 23921 rows and 25 columns. There are several columns in the dataset that record different characteristics of each match. The teams engaged, date of encounter, venue where the match was played, final score and other statistical information are some characteristics. Finding patterns, trends and statistics pertaining to international football matches may be done by analysing this information. In order to analyse national team’s strengths and weaknesses and pinpoint the variables that influence successful results, researchers might look at prior performances. 

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/10af71fb-bdcc-4275-adf3-84dfff4c635a)

Data Pre-Processing

1) Visualizing NaN

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/cf7148bd-bb7e-4cad-a715-f3fbf5a0986d)

Individual Winning Percentage

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/0271139e-dcf2-4311-be2f-9ea6cab82cd7)

2) Heat Map

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/50044083-681b-459d-bd59-c746f6ca90c4)

3) Correlation

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/d14d8346-5bf6-4b36-87bd-6e3b1506860b)

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/141d92b4-f279-4f6e-8413-2aa5755388c5)

Here, data pre-processing is done in two ways and the accuracy of models are also checked.

Case 1 – 

First NaN’s are filled with mean feature. For those teams who were not available in FIFA game itself are considered below average teams as the teams are not fit for FIFA.

After all the NaN values are fixed, the dataset has been modified as below – 

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/726558ac-62de-478a-9564-08114659e918)

Model Selection and Training

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/a09babd3-e8f8-4e9a-b23a-0cb072c9cafa)

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/00f1a418-4e4b-4392-8b23-a93c9c445cc6)

Algorithm 1 - Decision Tree

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/6d566f53-238f-41e8-9908-d74d85d628c7)

Algorithm 2 - Random Forest Classifier

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/7adb2b55-a7ca-4cb0-b090-5200b4d0994c)

Algorithm 3 - Adaboost

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/44f642cd-23a8-4492-b4a0-997901a62228)

Algorithm 4 - XG Boost

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/863cf602-9399-4379-b4fa-0d9424f24f6c)

Algorithm 5 - Neural Network

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/09abe604-ad31-4b7d-800e-33ec7e0b71ec)

Checking other algorithm scores,
![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/8df7ed2d-934b-4c23-b03b-3fd656418c03)

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/c72c914c-c0be-4436-a2dc-aa0e00e17231)

Model Evaluation

Using Logistic Regression, 

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/1f8d1375-c59a-47c7-8f0e-3d2cdef65e7f)

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/55c4f47d-9727-4a77-9a7b-dcb0443db35d)

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/53da7f17-9402-468c-8175-38a67bca7c9a)

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/846d4047-1428-4308-a628-6f3d931b3f79)

After checking for other algorithm models as well, below is the overview,

![image](https://github.com/anjalisudhanengr/FIFA-World-Cup-Prediction-ML-/assets/173201280/781c128f-cf35-41f6-91b4-d2e80884ed37)

Conclusion

Predicting the winning team of FIFA World Cup 2022 is successfully performed by data analysis, pre-processing, model selection, evaluation and deployment. Logistic Regression showed the highest accuracy followed by Gaussian Naive Bayes. A total of three models (Logistic Regression, Gaussian Naive Bayes and Random Forest) were used to forecast and verify winning teams. Brazil is the winner that came up for all the models followed by Argentina with a majority result from two models (Logistic Regression and Gaussian Naive Bayes).
