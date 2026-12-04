# Math-144 Personal Dataset Project
## Introduction & Motivation

The question I set out to answer was if level of education impacts personalities of individuals, measured by the Big Five personality test. I personally also have an interest in personality data, since personality can be hard to measure and is an elusive topic in psychology.

## Data Cleaning & Processing

Data was gathered from the bfs datqatest from R's psych package, which is widely posted in .csv format on GitHub. During data cleaning steps, I first decided to leave rows with blank columns in the dataset intact. The row is still useful despite missing a point of data, since there are five separate measurements of personality. I did, however, make a key change in the data. In 7 items on the Big Five survey, the questions were asked in a "reverse" order, so that a higher score on the item meant a lower score of the personality trait. I chose to flip these 7 items so that each survey question measured in the same direction by performing  7 - x on each item (the survey is on a scale of 1-6). The original columns were A1, C4, C5, E1, E2, O2, O5, and I added new columns A1_r, C4_r, C5_r, E1_r, E2_r, O2_r, and O5_r to represent the flipped columns. In AD2, I entered =IF(B2 ="", "", 7-B2), then repeated that for J2, K2, L2, M2, W2, Z2, in AE2:AJ2. I filled the formulas down to row 2801.

## Exploratory Data Analysis

<img width="1029" height="623" alt="Screenshot 2026-12-04 at 4 20 56 PM" src="https://github.com/user-attachments/assets/eb0a600d-1ec4-4526-b464-935b0ecd7764" />

<img width="1033" height="623" alt="Screenshot 2026-12-04 at 4 21 54 PM" src="https://github.com/user-attachments/assets/1ef1a899-7966-4b6d-b5e2-dfc0c14624d8" />



[EduExtraRplot.pdf](https://github.com/user-attachments/files/35892433/EduExtraRplot.pdf)

[EduAgreeRplot.pdf](https://github.com/user-attachments/files/35892440/EduAgreeRplot.pdf)

[EduNeuroRplot.pdf](https://github.com/user-attachments/files/35892443/EduNeuroRplot.pdf)


I used exploratory data analysis to compare groups. When comparing Big Five personality scores across education levels, little variation was observed for any trait (Extraversion, Agreeableness, Conscientiousness, Neuroticism, and Openness). Average Neuroticism scores were lower at higher education levels, but by roughly a third of a point or less on the 6-point scale, which is small. Average Openness scores were higher at higher education levels, but again by roughly a third of a point or less on the 6-point scale. Overall, the group averages look fairly similar across education levels, suggesting that education level was only weakly related to Big Five scores (judged visually).


