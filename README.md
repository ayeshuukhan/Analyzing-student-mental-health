# Analyzing Student Mental Health

## Project Overview

This project aims to explore and analyze the mental health of **international students** based on their **length of stay** at the university.  
The main question we are trying to answer:

> How does the length of stay affect average mental health scores (depression, self-compassion, and acculturative stress) among international students?

Mental health scores included in the dataset:
- **PHQ-9 (todep)**: Measures depression levels (higher score → higher depression)
- **SCS (tosc)**: Measures self-compassion (higher score → better emotional resilience)
- **ASISS (toas)**: Measures acculturative stress (higher score → more stress adapting to a new culture)

Understanding these trends can help universities provide better mental health support and identify high-risk students.


## Dataset Description

The dataset contains the following columns:

| Column       | Description                                      |
|--------------|--------------------------------------------------|
| `stay`       | Length of stay of the student (years)           |
| `inter_dom`  | Student type: 'Inter' (International) or 'Dom' |
| `todep`      | PHQ-9 depression score                           |
| `tosc`       | Self-Compassion Scale (SCS) score               |
| `toas`       | Acculturative Stress Scale (ASISS) score        |

> Only **international students** are analyzed in the main project query.

## Project Methodology

### Step 1: Data Aggregation (SQL)

The basic analysis uses SQL to calculate the following for each `stay` group:

- Number of international students (`count_int`)
- Average PHQ-9 depression score (`average_phq`)
- Average SCS score (`average_scs`)
- Average ASISS score (`average_as`)

SQL Query:

```sql
SELECT stay, 
       COUNT(*) AS count_int,
       ROUND(AVG(todep), 2) AS average_phq, 
       ROUND(AVG(tosc), 2) AS average_scs, 
       ROUND(AVG(toas), 2) AS average_as
FROM students
WHERE inter_dom = 'Inter'
GROUP BY stay
ORDER BY stay DESC;
