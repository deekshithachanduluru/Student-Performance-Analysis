# Student Performance Analysis Dashboard using Power BI

## 📌 Project Overview

This project focuses on analysing student academic performance using Microsoft Power BI. The dashboard provides insights into student scores in Mathematics, Reading, and Writing based on different factors such as gender, parental education, lunch type, and test preparation course.

The main objective of this project is to understand student performance patterns through data visualization and interactive dashboard reporting.

## 🎯 Project Objectives

- Analyse student performance across three subjects.
- Compare average scores based on gender.
- Understand the relationship between parental education and student performance.
- Analyse student participation in test preparation courses.
- Present important insights using an interactive Power BI dashboard.

## 📂 Dataset Information

The dataset contains information about 1,000 students with the following columns:

| Column | Description |
|---|---|
| Gender | Gender of the student |
| Lunch | Type of lunch |
| Math Score | Mathematics marks |
| Reading Score | Reading marks |
| Writing Score | Writing marks |
| Parental Level of Education | Parent's education level |
| Race/Ethnicity | Student group |
| Test Preparation Course | Test preparation status |

## 🛠️ Tools and Technologies Used

- **Microsoft Power BI** – Dashboard creation and data visualization
- **Power Query** – Data cleaning and transformation
- **DAX** – Creating measures and calculating KPIs

## 📊 Key Performance Indicators (KPIs)

The dashboard includes the following KPIs:

- Total Students: 1,000
- Average Math Score: Approximately 66
- Average Reading Score: 69.17
- Average Writing Score: 68.05

## 📈 Dashboard Features

1. **Average Scores by Gender** – Compares Mathematics, Reading, and Writing scores across genders.
2. **Performance by Parental Education** – Analyses overall average scores based on parental education level.
3. **Students by Test Preparation** – Shows the distribution of students who completed or did not complete the test preparation course.
4. **Interactive Slicers** – Allows users to filter the dashboard by Gender, Lunch, and Test Preparation Course.

## 🧮 DAX Measures Used

### Total Students
```dax
Total Students = COUNTROWS('Student')
```

### Average Math Score
```dax
Average Math Score = AVERAGE('Student'[math score])
```

### Average Reading Score
```dax
Average Reading Score = AVERAGE('Student'[reading score])
```

### Average Writing Score
```dax
Average Writing Score = AVERAGE('Student'[writing score])
```

### Overall Average Score
```dax
Overall Average Score =
(
    [Average Math Score] +
    [Average Reading Score] +
    [Average Writing Score]
) / 3
```

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Data cleaning and transformation.
- Creating calculated measures using DAX.
- Designing interactive dashboards.
- Using charts, cards, and slicers.
- Analysing data and presenting insights.

## 📁 Project Files

- `Student_Performance_Analysis.pbix` – Power BI project file.
- `Student_Performance_Analysis.pdf` – Exported dashboard report.

## 🚀 Conclusion

This project helped me understand how Power BI can be used to transform raw data into meaningful visual insights. It strengthened my
