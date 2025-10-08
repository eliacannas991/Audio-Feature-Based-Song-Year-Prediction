# Audio-Feature-Based-Song-Year-Prediction
A machine learning project aimed at predicting the release year of songs based on their audio features. Using a dataset of 90 extracted features, the model explores how musical characteristics such as tempo, rhythm, and timbre evolve over time to identify the historical period of each track.
🎶 Song Publication Year Recognition 🔢
A project for the Data Analytics course, part of the Master's Degree in Computer Science at the University of Bologna.
Evaluation and implementation of various Machine Learning Regression models to predict the exact publication year of an audio track based on its musical characteristics.

The work focuses on an in-depth analysis of Preprocessing techniques (outlier management and standardization) and Feature Engineering (feature selection and PCA) to establish a temporal correlation between the 90 extracted features and the production year.

👨‍🎓 Authors:

Cannas Elia (ID: 0001097520)

Abruzzese Michele (ID: 0001097676)


Academic Year: 2023/24

📊 Main Dataset:

The project uses an unnamed song dataset containing 90 continuous numerical features extracted from audio tracks and a target column named "Year" indicating the publication year.


Note: The dataset exhibits an uneven data distribution, with a high concentration of songs published between 2000 and 2010 (approximately 60%), a factor that limited the final prediction accuracy.

🎯 Objectives:

The work carried out aims to:

Develop a Regression system that uses the 90 features to predict the publication year.

Determine the temporal evolution of musical characteristics (i.e., if feature values are predictive of the decade).

Compare the performance of seven different Machine Learning and Deep Learning models (SVR, TabNet, Random Forest, etc.) after applying various preprocessing and dimensionality reduction (PCA) strategies.

⚙️ Methodology and Key Results:

The complete results of our analysis can be found in the notebooks and the PDF report (Report_Data_Analytics.pdf).

Methodology (Pipeline):

Data Cleaning: Removal of duplicate rows (52) and outlier management through replacement with the median (a robust choice).

Feature Scaling: Application of the Standard Scaler to most models.

Feature Engineering (Experimental): For some models (e.g., Random Forest), Feature Selection was performed (reducing to 37 features with correlation > 0.7), followed by PCA (resulting in 32 principal components that preserve 95% of the variance).

Key Results:

Model	Metric (MAE)	Metric (R 
2
 )	Notes
Support Vector Regressor (SVR)	5.60 (Best)	0.33 (Tied for Best)	The model with the lowest Mean Absolute Deviation.
TabNet	6.12	0.33 (Best)	The best-performing Deep Learning model.
Models Average	~6.5	~0.28	The average prediction error is about 5-7 years.
The results, while consistent with the problem's complexity and the dataset's uneven nature, show that the audio features have a low but significant correlation with the publication year.

