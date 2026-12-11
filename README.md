# Instructor Effectiveness Analysis

## Project Overview

This project analyzes instructor effectiveness in an EdTech environment using batch-level course performance data. It develops an Instructor Effectiveness Score (IES), categorizes instructors into effectiveness tiers, and explores whether instructor workload and course allocation patterns can predict those tiers using machine learning.

## Objectives

- Perform Exploratory Data Analysis (EDA) on instructor and course batch data.
- Aggregate batch-level information into instructor-level metrics.
- Develop a weighted Instructor Effectiveness Score.
- Classify instructors into Low, Medium, and High effectiveness tiers.
- Train and evaluate classical machine learning classification models.
- Interpret model performance and identify limitations.

## Dataset Description

The dataset contains 2,000 course-batch records representing 120 instructors across 25 courses.

Key variables include:

- Completion rate
- Dropout rate
- Average score improvement
- Average quiz score
- Average watch time
- Assignment submission rate
- Forum activity rate
- Average feedback score
- Feedback response rate

*Note: The original dataset is not included in this repository.*

## Methodology

### 1. Data Exploration and Preprocessing

- Inspected dataset structure and statistical summaries.
- Checked for missing values and duplicate records.
- Analyzed distributions and relationships between numerical variables.
- Aggregated batch-level metrics at instructor level.

### 2. Instructor Effectiveness Score (IES)

A weighted scoring framework was developed using three dimensions:

| Dimension | Weight |
|---|---:|
| Learning Outcomes | 60% |
| Engagement | 25% |
| Satisfaction | 15% |

The metrics were normalized using Min-Max Scaling.

The final score was calculated as:

IES = (0.60 × Learning Score) + (0.25 × Engagement Score) + (0.15 × Satisfaction Score)

### 3. Effectiveness Classification

Instructors were categorized into three tiers using the 33rd and 67th percentile thresholds:

- Low
- Medium
- High

Each category contained 40 instructors.

### 4. Course Allocation Analysis

Three instructor-level features were developed:

- **Batch Count:** Total number of batches handled.
- **Course Diversity:** Number of distinct courses handled.
- **Herfindahl-Hirschman Index (HHI):** Measures the concentration of an instructor's batch allocation across courses.

### 5. Machine Learning

Two classification algorithms were explored:

- Decision Tree Classifier
- Random Forest Classifier

An 80:20 stratified train-test split was used.

The models were evaluated using accuracy, precision, recall, F1-score, and confusion matrices.

## Model Results

| Model | Accuracy |
|---|---:|
| Decision Tree | 29.17% |
| Random Forest | 25.00% |

### Random Forest Feature Importance

| Feature | Importance |
|---|---:|
| HHI | 37.47% |
| Batch Count | 32.93% |
| Course Diversity | 29.59% |

## Key Findings

- HHI was the most influential feature in the Random Forest model.
- Batch count and course diversity also contributed to model predictions.
- Both models demonstrated limited predictive performance.
- Course allocation and workload variables alone were insufficient to reliably predict outcome-defined instructor effectiveness tiers.

## Limitations

- The dataset contains only 120 unique instructors.
- Course difficulty and student background were not available.
- Workload and course allocation do not directly measure teaching quality.
- The effectiveness score depends on the selected metrics and assigned weights.
- The classification thresholds are relative to this dataset.
- Model performance may vary with different train-test splits.

## Ethical Considerations

The developed model should not be used as a standalone system for evaluating instructors or making employment decisions. Instructor performance requires broader contextual information, human judgment, and fair evaluation practices.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Project Structure

```text
instructor-effectiveness-analysis/
│
├── instructor_effectiveness_analysis.ipynb
├── README.md
└── requirements.txt
```

## How to Run

1. Clone this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Upload the original dataset (if you have permission to use it).
4. Install the required dependencies.
5. Execute the notebook cells sequentially.

## Conclusion

This project demonstrates an end-to-end analytical workflow, from exploratory data analysis and feature engineering to score development and machine learning evaluation.

The results highlight an important distinction between instructor workload patterns and actual teaching effectiveness, emphasizing the need for richer data and responsible interpretation when applying machine learning in educational environments.

---

**Project Category:** Data Science | Machine Learning | EdTech


