# 2nd Quarter Science 9 Test Result Analysis (School Year 2024-2025)
The project is about **test score analysis**, **item analysis**, and **performance diagnostic analysis** of *Science 9 periodical test result of Grade 9 students* in Guintarcan National High School (GNHS).

## Overview
This project was made to analyze *Grade 9 students' Science 9 second periodical test result* in Guintarcan National High School in school year 2024-2025, specifically:
1. **Test score**
2. **Questionnaire item**, and 
3. **Performance diagnosis**

Student ID and names were censored for privacy of the students.

There are 2 class sections in Grade 9 during this school year. Namely, **Miel** and **Bongkian** class sections. The analyst were the one who crafted questionnaire, administered the test, and collected the results of the test to create a dataset.

## Executive Summary (Key Insights)
- **Median Score of Grade 9 Students:** 15.5 points.
- **Range of Typical Score:** From 12 to 21 points.
- **Class Section Performance Comparison:** Miel class section generally performs better than Bongkian students.
- **Students that Performed Better than Usual:** There are 5 students.
    1) $41$ points by **Barsana, R.** from *Miel* section.
    2) $40$ points by **Najera, NK.** from *Bongkian* section.
    3) $40$ points by **Pacaña, D.** from *Bongkian* section.
    4) $39$ points by **Ragub, RJ.** from *Miel* section.
    5) $35$ points by **Barsana, KJ.** from *Miel* section.
- **Passing/Failing Rate:** $93$% of Grade 9 students failed the test, except 4 students.
- **Test Questionnaire Difficulty:** Mostly in average difficulty.
- **Test Discrimination Index:** 30 out of 50 (60%) items excellently distinguishes top scorers and bottom scorers.
- **Concerns in the Questionnaire:** 7 items are needed to be revised to increase quality of assessing student's learning.
- **Reason of 93% Failed Students (Teacher's Side):** Test questions are above average difficulty.

## Data Structure
### **Dataset 1:** 
- 2 separate data table from MySQL database.
- Bongkian and Miel exam score of each student.
- Also provided with demo but similar dataset in `.csv` if MySQL is inaccesible.

| Column Name       | Data Type     | Description                           |
| ---               | ---           | ---                                   |
| stuent_id         | `int64`       | Unique number identifier of student   |
| name              | `object`      | Name of the student                   |
| sex               | `object`      | Biological sex of student             |
| grade_level       | `int64`       | Grade level of student                |
| section           | `object`      | Class section of the student          |
| roll_num          | `int64`       | Unique identifier of test questionnaire and answer sheet of the student   |
| Total Marks       | `int64`       | Test score of the student             |
| Rank              | `int64`       | Ranking number based on the test score|

### **Dataset 2:** 
- 2 separate data table from MySQL database.
- Bongkian and Miel number of correct/incorrect answer in each item.
- Also provided with demo but similar dataset in `.csv` if MySQL is inaccesible.

| Column Name       | Data Type     | Description                           |
| ---               | ---           | ---                                   |
| stuent_id         | `int64`       | Unique number identifier of student   |
| name              | `object`      | Name of the student                   |
| sex               | `object`      | Biological sex of student             |
| grade_level       | `int64`       | Grade level of student                |
| section           | `object`      | Class section of the student          |
| Roll No           | `int64`       | Unique identifier of test questionnaire and answer sheet of the student   |
| Total Marks       | `float64`     | Test score of the student             |
| Rank              | `float64`     | Ranking number based on the test score|
| Not attempted     | `float64`     | Number of items with no answer        |
| 1                 | `float64`     | Mark in item 1                        |
| 2                 | `float64`     | Mark in item 2                        |
| 3                 | `float64`     | Mark in item 3                        |
| ...               | ...           | ...                                   |
| 50                | `float64`     | Mark in item 50                       |

## Visual Highlights
### **1. Dashboard**  
| Section               | Bongkain  | Miel      |
| ---                   | ---       | ---       |
| Number of Students    | 27        | 28        |
| Number of Takers      | 26        | 28        |
| > 25 Score            | 3         | 4         |
| Passed                | 2         | 2         |
| Median Score          | 15.5      | 15.5      |
| MAD Score             | 5.65      | 6.64      |
| Median Passing Rate   | 0.31      | 0.31      |

### **2. Comparing Score Distribution of Miel and Bongkian Class Section**
<img src="plots_and_graphs/KDE plot and Box Plot - Science 9 Test Scores.png" alt="Score Distribution Comparison Between Miel and Bongkian" width="600">  

### **3. Passed and Failed Students** 
<img src="plots_and_graphs/Bar Graph - Passed and Failed Students.png" alt="Number of Passed and Failed Students" width="600">  

### **4. Difficulty and Discrimination Index**
<img src="plots_and_graphs/Bar Graph - Difficulty and Discrimination Index.png" alt="Difficulty and Discrimination Index" width="600"> 

### **5. Number of Item based on Difficulty-Discrimination Index Pair**
<img src="plots_and_graphs/Bar Graph - Question Item Difficulty and Discrimination Indexes Count.png" alt="Item by Difficulty-Discrimination Index Pair" width="600"> 

## Installation & Reproducibility  
To explore or rerun the analysis:  

1. **Clone repo:**  
   ```bash
   git clone https://github.com/Ivan-Alexis-Tan/sy24_25_q2_science9_exam_result
   cd sy24_25_q2_science9_exam_result

2. **Create and activate a virtual environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate    # on Mac/Linux
    venv\Scripts\activate       # on Windows
    ```

3. **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4. **Run the program:**
    ```bash
    jupyter notebook "sy24-25_q2_science9_test_analysis.ipynb"
    ```

## Skills Demonstrated  

- **Data Cleaning & Transformation:** pandas for handling raw CSV → structured database format.  
- **Data Storage & Management:** MySQL integration for structured querying.  
- **Statistical Analysis:** Descriptive analysis, and expected value analysis.  
- **Data Visualization:** Matplotlib & Seaborn for trend analysis and dashboards.  
- **Diagnostic Analysis:** Finding possible reason why students are failing using available dataset.
- **Reproducible Research:** Jupyter Notebook workflows with requirements.txt for environment setup.  
- **Version Control:** Git/GitHub for project tracking and collaboration.  