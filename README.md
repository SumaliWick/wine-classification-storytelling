Can Data Taste Wine?
Classifying Wine Types Using Two Features

This project explores a classification task using the Wine dataset from statistical learning, focusing on two features: alcohol content and diluted wine measurement.

Project Question

Can wine types be accurately classified using only two chemical features?

Approach

A linear regression model was used as a classifier by converting continuous predictions into class labels through rounding. This approach demonstrates how simple models can approximate classification.

Key Steps
Load and explore the dataset
Select two features
Split data into training and testing sets
Train the model and generate predictions
Evaluate performance using accuracy, confusion matrix, precision, and recall
Visualise decision boundaries
Results
Accuracy: ~70.37%
Highest Recall: Class 1
Highest Precision: Class 2
Key Insight

Even with limited features, the model captures meaningful structure. However, performance differences across classes highlight the importance of evaluating beyond accuracy.

Example

A wine with alcohol 13.8 and dilution 3.3 is classified as Class 0.
