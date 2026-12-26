# What should I learn for a data job?

**About:** I am Mehrdad, a computer science student in Łódź. This is part of my data analytics portfolio.

## 1. My question
Which tools do people in data jobs really use?

- Which tools does a data analyst need, and which ones are more for data engineers?
- How different are the salaries?

## 2. Data and source
[Stack Overflow Developer Survey 2025](https://survey.stackoverflow.co/) (ODbL). The full file has 49,191 answers ([download](https://github.com/StackExchange/Survey)). The file in this repository has only the 2,547 people with a data job and 9 columns, and it has the same licence.

## 3. Tools
Python, pandas, Matplotlib

## 4. What I did
- Split the answers, because one person can choose many tools.
- Calculated the share of people in each job who use a tool.
- Drew a heatmap of 14 tools and 5 jobs.
- Removed impossible salaries and compared the jobs with a box plot.

## 5. What I found
**Tools:** Python and SQL are the base for everybody. 76% of data analysts use Python, and 76% use SQL. Terraform and Snowflake are mostly for data engineers.

![Tools](images/tools.png)

**Salaries:** data analysts have the lowest median salary (about 58,000 dollars per year), and AI/ML engineers the highest (about 93,000). This is a mix of all countries. In the USA the numbers are much higher.

![Salaries](images/salaries.png)


## 6. What was tricky in this project
- Many people skipped questions, so every percentage is calculated only from the people who answered that question.
- Some salaries are impossible, for example 1 dollar per year. I kept only salaries between 1,000 and 500,000 dollars.

## 7. Limits
- People choose to answer this survey, so it is not a perfect picture. Excel is not in the list, and many analysts use it.
- Most people in the survey have many years of experience, so these are not junior salaries.

## 8. How to run it
```
pip install -r requirements.txt
jupyter notebook data_jobs.ipynb
```
Then choose Run All. It also works in Google Colab.

Credit: project idea from [DataCamp](https://www.datacamp.com/blog/data-analytics-projects-all-levels).
