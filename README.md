# Student Performance Analysis EDA

This project performs an exploratory data analysis (EDA) on student performance data. It aims to analyze how different factors — such as gender, parental education, lunch type, test preparation, and study mode (online or offline) — influence student academic performance.

## Project Overview

This analysis examines various aspects of student performance, including:

- Statistical summaries of performance metrics
- Distribution analysis
- Relationships between different variables
- Patterns and trends in student data

## Dataset

The `StudentsPerformance.csv` file contains student performance data with various features and performance metrics.

## Visualizations

### Bar Chart - Gender Distribution
![Bar Chart Gender](Visualizations/bar%20chart%20gender.png)

### Bar Chart - Lunch Type Distribution
![Bar Chart Lunch Type](Visualizations/bar%20chart%20lunch%20type.png)

### Bar Chart - Parent Education Distribution
![Bar Chart Parent Education](Visualizations/bar%20chart%20parent%20education.png)

### Bar Chart - Test Course Distribution
![Bar Chart Test Course](Visualizations/bar%20chart%20test%20course.png)

## Key Findings

Based on our exploratory data analysis and machine learning models, the following key insights were discovered:

### Factors Influencing Student Performance

Several factors showed a strong association with student performance:

- **Test Preparation Course**: Students who **completed** the test preparation course achieved notably higher average scores compared to those who did not. This is one of the strongest predictors of performance improvement.

- **Lunch Type**: Students with a **standard lunch** tend to have higher average scores than those with free/reduced lunch, suggesting socioeconomic factors play a role in academic performance.

- **Parental Level of Education**: Students whose parents have a **higher level of education** (Master's degree, Bachelor's degree, Associate's degree) generally perform better on average than those whose parents have high school education or below.

- **Gender**: **Female** students tend to have slightly higher average scores than male students across all subject areas (Math, Reading, and Writing).

- **Race/Ethnicity**: Certain racial/ethnic groups show higher average scores, indicating potential disparities in educational outcomes.

- **Digital Learning Mode**: Students in the **online mode** showed a slightly higher average performance compared to offline mode. 

---

### Machine Learning Model Performance

A Random Forest classifier was trained to predict student performance categories (High, Average, Low):

- **Overall Accuracy**: 0.76 (76%)
- **Model Strengths**: The model performs well in predicting the 'Average' performance category with high precision and recall
- **Model Limitations**: The model struggles to accurately predict the 'High' and 'Low' performance categories, suggesting a bias towards predicting the majority class ('Average')

### Recommendations

Based on these findings, the following strategies could help improve student learning outcomes:

1. **Promote Test Preparation Courses**: Institutions should prioritize and encourage student participation in test preparation programs.
2. **Address Socioeconomic Disparities**: Provide additional support and resources to students from disadvantaged backgrounds.
3. **Parental Engagement**: Involve parents in education and encourage continued learning at home.
4. **Gender-Specific Support**: While female students show slightly higher performance, ensure equitable support for all students regardless of gender.
5. **Flexible Learning Models**: Continue exploring digital learning options as supplementary tools to traditional education.

---
## 🚀 How to Run

**Clone the Repository**  

   ```bash
   git clone https://github.com/emadadnan000/Student-Performance-Analysis.git
   cd Student-Performance-Analysis
   ```

--- 
## 👤 Author
- **Emad Adnan (SMIT Project)**
- 🌐 GitHub: [EmadAdnan](https://github.com/emadadnan000)
- 🔗LinkedIn:  [EmadAdnan](https://www.linkedin.com/in/emad-adnan/)