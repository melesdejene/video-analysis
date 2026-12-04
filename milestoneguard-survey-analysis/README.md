# MilestoneGuard Survey Analysis

## Project Overview

This project explores survey responses collected from computing students about university group work. It focuses on task allocation, submission challenges, task dependencies, communication, milestone scheduling, and collaboration.

The analysis aims to understand common difficulties students experience when working on group projects and identify features that could support a smoother workflow through MilestoneGuard.

## Dataset

The dataset contains 151 student responses and 10 survey questions.

- Original format: Excel (`.xlsx`)
- Prepared format: CSV (`.csv`)
- Original dataset: 151 rows and 11 columns
- Questions 1–9: No missing responses
- Question 10: 36 responses and 115 unanswered responses

## Project Structure

```text
milestoneguard-survey-analysis/
│
├── data/
│   ├── raw/
│   │   └── AAU_Computing_Student_Group_Work_&_Workflow_Survey_Responses.xlsx
│   │
│   └── processed/
│       └── survey_responses_cleaned.csv
│
├── notebooks/
│   ├── 01_data_understanding_cleaning.ipynb
│   └── 02_exploratory_data_analysis.ipynb
│
└── README.md
```

## Phase 1: Data Understanding and Cleaning

### Work Completed

- Inspected dataset dimensions, columns, and data types.
- Examined missing values and duplicate records.
- Explored multiple-selection survey questions.
- Counted complete answer options independently where necessary.
- Investigated communication challenges and task dependencies.
- Grouped open-ended student suggestions into themes.
- Prepared an analysis-ready CSV dataset.
- Preserved the original survey responses.

### Key Data Quality Findings

- 151 survey responses were collected.
- No duplicate survey rows were identified.
- Questions 1–9 had no missing responses.
- Question 10 was optional and had 36 submitted responses.

## Phase 2: Exploratory Data Analysis

### Work Completed

- Analyzed response patterns across all 10 survey questions.
- Examined task allocation and submission bottlenecks.
- Explored task dependencies and communication challenges.
- Analyzed student preferences for reminders and delay resolution.
- Investigated advisor feedback and task transparency.
- Grouped open-ended suggestions into common themes.
- Created visualizations using Matplotlib.
- Added interpretations connecting survey findings to potential MilestoneGuard features.

### Key Findings

- Many students organize task allocation as deadlines approach.
- Combining files and formatting documents are major submission challenges.
- Task dependencies frequently affect team progress.
- Students experience difficulties tracking progress and finding important information in group chats.
- Private reminders are the most preferred approach to handling delays.
- Students value contribution tracking and document version management.
- Notifications and reminders were the most frequently identified theme in open-ended suggestions.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Next Steps

- Explore relationships between different survey responses.
- Identify and prioritize MilestoneGuard features based on the findings.
- Develop further analysis to support feature planning and project design.