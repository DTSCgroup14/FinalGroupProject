# 🎬 Content-Based Movie & TV Recommendation System

<p align="center">
  <strong> <strong>Matthew Thow • Sharon Adande • Harsimran Singh</strong>
  <br><br>
    University of North Carolina at Charlotte</strong><br>
  2302 Data Science Group Project
</p>

##  Project Overview

This project explores how a **content-based recommendation system** can use UNC Charlotte students' movie preferences to recommend relevant TV shows.

By combining movie ratings, genres, plot descriptions, and machine learning techniques, we investigate how content similarity can lead to personalized recommendations.

##  Research Question

> **How can a content-based system use UNC Charlotte students' movie preferences to recommend relevant TV shows while considering real-time Netflix availability?**

## Project Objectives

-  Analyze movie data to identify patterns associated with highly rated movies.
-  Apply machine learning models to predict movie ratings.
-  Use genres and plot descriptions to identify similar content.
-  Develop personalized TV show recommendations based on movie preferences.
-  Evaluate recommendation relevance through student feedback.
-  Consider Netflix availability when generating recommendations.

---

##  Dataset

The project uses a movie recommendation dataset merging Netflix catalog and IMDb ratings with:

| Feature | Description |
|---|---|
| Movie Title | Name of the movie |
| Release Year | Original release year |
| Genres | Movie categories |
| Plot Description | Text describing the storyline |
| IMDb Rating | Average audience rating |
| Number of Votes | Number of IMDb user ratings |


---

##  Methodology

### 1. Data Preparation
- Cleaned and organized the dataset.
- Selected relevant movie features.
- Prepared numerical and text-based variables for modeling.

### 2. Machine Learning Models

Three classification models were explored:

| Model | Purpose |
|---|---|
| Logistic Regression | Identify relationships between features and ratings |
| Decision Tree | Provide interpretable prediction rules |
| Random Forest | Predict highly rated movies using multiple decision trees |

### 3. Content-Based Recommendations

- Used **TF-IDF vectorization** to process plot descriptions.
- Compared movie and TV show content using similarity measures.
- Used genres and plot words to identify related recommendations.

### 4. Evaluation

Model performance was assessed using:
- ROC AUC
- F1 Score
- Confusion Matrix
- Precision@5

A pilot study involving **3 UNC Charlotte students**, with five recommended TV shows per participant, was used to explore recommendation relevance.

---

##  Key Findings

<details>
<summary><strong> Movie Rating Prediction</strong></summary>

- Random Forest achieved a test **ROC AUC of 0.559**.
- The test F1 score was **0.580**.
- Release year was the strongest predictive feature.
- Genre and plot descriptions contributed little to rating prediction.

</details>

<details>
<summary><strong> TV Show Recommendations</strong></summary>

- Content similarity helped identify related TV shows.
- The pilot evaluation achieved **40% Precision@5**.
- Adding a 30% quality weight reduced similarity scores in the tested recommendations.

</details>

<details>
<summary><strong> Model Limitations</strong></summary>

- IMDb ratings do not necessarily represent UNC Charlotte student preferences.
- Movie rating predictions were relatively weak.
- The small pilot sample limits conclusions about recommendation quality.
- Movie-trained models cannot be directly validated on TV shows.

</details>

---

##  Technologies Used

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" />
</p>

| Technology | Application |
|---|---|
| Python | Data analysis and modeling |
| Pandas & NumPy | Data cleaning and manipulation |
| Scikit-learn | Machine learning |
| TF-IDF | Text feature extraction |
| Jupyter Notebook | Analysis and experimentation |
| GitHub | Collaboration and version control |

---


##  Improvements

Potential improvements include:

- Collecting feedback from more UNC Charlotte students.
- Incorporating additional features such as directors and countries.
- Improving recommendation relevance using student preferences.
- Connecting the recommendation system to an updated Netflix catalog.

---

## Information

**Institution:** University of North Carolina at Charlotte

**Course:** DTSC-2302 Modeling and Society

**GitHub Repository:** [DTSCgroup14/FinalGroupProject](https://github.com/DTSCgroup14/FinalGroupProject)

**Project report:**  [DTSCgroup14/FinalGroupProject](https://github.com/DTSCgroup14/FinalGroupProject/tree/main/FinalReport)

**Poster:** [DTSCgroup14/FinalGroupProject](https://github.com/DTSCgroup14/FinalGroupProject/tree/main/Poster)
