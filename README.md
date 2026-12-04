# Math-144 Personal Dataset Project
## Introduction & Motivation

The question I set out to answer was if level of education impacts personalities of individuals, measured by the Big Five personality test. I personally also have an interest in personality data, since personality can be hard to measure and is an elusive topic in psychology.

## Data Cleaning & Processing

Data was gathered from the bfs datqatest from R's psych package, which is widely posted in .csv format on GitHub. During data cleaning steps, I first decided to leave rows with blank columns in the dataset intact. The row is still useful despite missing a point of data, since there are five separate measurements of personality. I did, however, make a key change in the data. In 7 items on the Big Five survey, the questions were asked in a "reverse" order, so that a higher score on the item meant a lower score of the personality trait. I chose to flip these 7 items so that each survey question measured in the same direction by performing  7 - x on each item (the survey is on a scale of 1-6). The original columns were A1, C4, C5, E1, E2, O2, O5, and I added new columns A1_r, C4_r, C5_r, E1_r, E2_r, O2_r, and O5_r to represent the flipped columns. In AD2, I entered =IF(B2 ="", "", 7-B2), then repeated that for J2, K2, L2, M2, W2, Z2, in AE2:AJ2. I filled the formulas down to row 2801.

## Exploratory Data Analysis

<img width="1029" height="623" alt="Screenshot 2026-12-04 at 4 20 56 PM" src="https://github.com/user-attachments/assets/eb0a600d-1ec4-4526-b464-935b0ecd7764" />

<img width="1033" height="623" alt="Screenshot 2026-12-04 at 4 21 54 PM" src="https://github.com/user-attachments/assets/1ef1a899-7966-4b6d-b5e2-dfc0c14624d8" />


<img width="1031" height="626" alt="Screenshot 2026-12-04 at 4 23 53 PM" src="https://github.com/user-attachments/assets/905817e6-4531-41c3-83bc-5f4bc405e041" />

<img width="1031" height="625" alt="Screenshot 2026-12-04 at 4 24 40 PM" src="https://github.com/user-attachments/assets/617d5611-3e06-41dc-ad46-f9dee157c9f4" />

<img width="1030" height="625" alt="Screenshot 2026-12-04 at 4 25 05 PM" src="https://github.com/user-attachments/assets/b3d59ab5-a339-4183-bb58-476c1f72b41a" />



I used exploratory data analysis to compare groups. When comparing Big Five personality scores across education levels, little variation was observed for any OCEAN trait (Openness, Conscientiousness, Extraversion, Agreeableness, Neuroticism). Average Neuroticism scores were lower at higher education levels, but by roughly a third of a point or less on the 6-point scale, which is small. Average Openness scores were higher at higher education levels, but again by roughly a third of a point or less on the 6-point scale. Overall, the group averages look fairly similar across education levels, suggesting that education level was only weakly related to Big Five scores (judged visually).


