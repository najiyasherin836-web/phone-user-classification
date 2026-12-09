# 📱 Phone User Classification using Unsupervised Learning

## Overview
This project classifies mobile phone users into groups based on their usage
behavior, without using pre-labeled data. Unsupervised learning algorithms
find hidden patterns and group similar users together.

## Objectives
- Explore and clean the phone usage dataset
- Group users into meaningful clusters
- Identify the characteristics of each user group
- Visualize the results clearly

## Dataset
The dataset contains phone usage details such as:
- Daily screen time
- Number of apps used
- Data usage
- Call duration
- Battery usage

(Replace with the actual columns in your dataset.)

## Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Jupyter Notebook

## Methodology
1. Data collection and cleaning
2. Feature scaling (StandardScaler)
3. Dimensionality reduction (PCA)
4. Finding the best number of clusters (Elbow Method, Silhouette Score)
5. Applying K-Means clustering
6. Visualizing and interpreting clusters

## Sample Output
| Cluster | User Type        | Description                                  |
|---------|------------------|----------------------------------------------|
| 0       | Light users      | Low screen time, mostly calls and messages   |
| 1       | Moderate users   | Balanced app and data usage                  |
| 2       | Heavy users      | High screen time, heavy data and gaming use  |

(Update with your real results.)

## How to Run
git clone https://github.com/your-username/phone-user-classification.git
cd phone-user-classification
pip install -r requirements.txt
jupyter notebook

## Project Structure
├── data/            # Dataset
├── notebooks/       # Jupyter notebooks
├── requirements.txt
└── README.md

## Results
Users were successfully grouped into distinct clusters, which can help in
targeted recommendations, plan suggestions, and user behavior analysis.

## Future Improvements
- Try DBSCAN and Hierarchical Clustering
- Build a simple web app for predictions
- Use a larger real-world dataset

## Author
Najiya
BCA (AI & Robotics) Student
