# Netflix-TV-Shows-Clustering
TV Shows clustering analysis using Python, Pandas, Scikit-learn, K-Means and Hierarchical Clustering.

## Project Overview
This project applies unsupervised machine learning to group TV shows into meaningful clusters based on their numerical characteristics.

The objective is to identify patterns in the streaming catalogue using K-Means and Hierarchical Clustering.

## Dataset
- Original dataset: Netflix titles dataset
- Content analysed: TV Shows only
- TV Shows retained after removing records without ratings: **2,408**

## Tools & Technologies
- Python
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- SciPy
- Google Colab
- GitHub

## Methodology
1. Data cleaning and preparation.
2. Feature engineering using seasons, release year, maturity level, number of genres and number of countries.
3. Feature scaling using StandardScaler.
4. Selection of the number of clusters using the Elbow Method.
5. Clustering using K-Means with **K = 3**.
6. Hierarchical clustering using Ward linkage.
7. Comparison of clustering results and interpretation of groups.

## Key Findings
- Identified three clusters containing **1,602, 643 and 163 TV shows**.
- The second cluster had the highest share of Kids' TV titles at **59.7%**.
- Compared K-Means with Ward hierarchical clustering.
- Tested the impact of removing the number of production countries as a feature.

## Project Outcome
The project demonstrates how unsupervised learning can support catalogue segmentation and help identify broad patterns in TV show characteristics.

## Repository Files

- **Netflix_TV_Shows_Clustering.ipynb** – Main Python notebook containing data preparation, exploratory analysis and clustering.
- **Netflix_title.csv** – Original CSV dataset used by the notebook.
- **Netflix_Titles.xlsx** – Formatted Excel version for easy viewing.

## How to Run

1. Open the notebook in Google Colab.
2. Upload `Netflix_title.csv` when prompted.
3. Run the cells from top to bottom.



The clusters are exploratory groups and do not represent actual viewer preferences or popularity.

## Project File
`Netflix_TV_Shows_Clustering.ipynb`


