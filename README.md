# Cancel-Smart

Cancel-Smart is an AI-powered prediction tool that helps hotels identify which reservations are most likely to be canceled. The goal of this project was to explore how machine learning could help hotels reduce revenue loss and make better decisions when managing reservations.

Along with building and testing our models, we put together a business pitch using the Brenton Hotel in Newport, Rhode Island, as a hypothetical client. We compared how much a hotel could potentially earn with and without our tool and created a live demo that predicts whether a booking will be canceled and shows its potential financial impact.

This project was developed for CSCI 427 (Introduction to Artificial Intelligence) at Rhode Island College, taught by Professor Jeong, and was presented at Joint Shark Tank Day as our final group project.

**Team Members:** Jake Cain, Pathe Tolo, Tony Yang

## The Problem

Hotel cancellations can be difficult to manage, especially when they happen at the last minute. A canceled reservation can leave a hotel with an empty room that may not be filled in time, resulting in lost revenue.

We wanted to see if machine learning could help solve this problem by identifying reservations that are more likely to be canceled. Having this information ahead of time could allow hotel managers to better prepare for cancellations and reduce potential losses.

## The Dataset

We used the publicly available Hotel Booking Demand dataset, which contains reservation information from two hotels in Portugal: a city hotel and a resort hotel.

The original dataset includes:

- 119,390 hotel bookings
- 32 columns
- Reservations with arrival dates between July 2015 and August 2017

For our project, we used a stratified random sample of 10,000 bookings with a random seed of 427. Approximately 37.04% of these bookings were canceled.

During the data cleaning process, we removed columns that could give away the outcome of a reservation or provide little value to our models. Some of these included `reservation_status`, `reservation_status_date`, `assigned_room_type`, `agent`, and `company`.

After cleaning, we were left with 24 columns. We also kept the guest's country as a feature, which became an important part of our analysis later on.

## Model Development and Results

We tested multiple machine learning approaches to see which one performed best at identifying cancellations.

Each model used the same 80/20 stratified train-test split, with 8,000 bookings for training and 2,000 for testing. We also used the same scikit-learn preprocessing pipeline to handle missing values, scale numerical features, and encode categorical data.

| Model | Accuracy | Sensitivity | Precision | Estimated Annual Net Value |
|---|---:|---:|---:|---:|
| Baseline (no cancellations predicted) | 62.95% | 0% | N/A | -$370,500 |
| Decision Tree | 81.65% | 72.3% | 76.8% | $146,350 |
| Logistic Regression | 80.65% | 62.9% | 80.6% | $80,100 |
| Tuned Decision Tree | 80.05% | 79.4% | 70.5% | $192,050 |

Although the original decision tree had the highest accuracy, the tuned decision tree was able to catch more cancellations. This was important for our project because missing a cancellation could be more costly to a hotel than incorrectly flagging a reservation.

Our original goal was to achieve at least 70% sensitivity and 20% precision while performing better than random flagging. The tuned decision tree met both requirements, while logistic regression fell short of our sensitivity goal.

## Business and Financial Impact

To better understand the potential value of our tool, we created a hypothetical financial model based on the following assumptions:

- 10,000 hotel bookings per year
- $100 gained for each correctly predicted cancellation
- $15 lost for each false alarm
- $100 lost for each missed cancellation
- $7,000 in first-year implementation costs

Based on these assumptions, our tuned decision tree produced an estimated annual net value of $192,050.

These numbers are estimates that we developed for our business pitch and are not based on actual financial records from the Brenton Hotel. The assumptions can also be changed within our notebook to test different financial scenarios.

## What We Learned

One of the biggest takeaways from this project was that having the highest accuracy does not necessarily mean having the best model. In our case, identifying more cancellations was more valuable from a business perspective.

We also wanted to understand where our model performed well and where it struggled.

Some of our findings included:

- The model remained profitable at an estimated $92,050 per year after a stress test where five percentage points of all bookings shifted from correctly identified cancellations to missed cancellations.
- The estimated break-even point was around 53% sensitivity.
- Flagging every reservation as a potential cancellation actually performed better financially under our original assumption of $15 per false alarm.
- Our model became more financially valuable than flagging every reservation when the cost of a false alarm exceeded approximately $31.59.
- The model performed significantly better on Portuguese guests, with approximately 95% sensitivity compared to 54% for guests from other countries.
- When Portuguese bookings were removed, the tuned decision tree achieved approximately 67% sensitivity and an estimated annual net value of $57,000, falling below our original sensitivity goal.
- Depending on the financial assumptions, the estimated annual net value ranged from a loss of $66,700 to a gain of $396,425.

These findings helped us recognize some of the limitations of our approach. Since the original dataset came from hotels in Portugal, the model may not perform as well when applied to hotels in other countries.

Before implementing this tool in a real hotel, we would want to test it using that hotel's own reservation data and gain a better understanding of the actual costs associated with missed cancellations and false alarms.

## Repository Contents

| File | Description |
|---|---|
| `Final AI Project.ipynb` | Our initial data cleaning and preparation process. |
| `Hotel_Booking_Progress_Report.ipynb` | Early model development, baseline results, decision tree, cross-validation, and initial financial estimates. |
| `Final_Pitch_Additions_v2.ipynb` | Final model comparisons, hyperparameter tuning, financial analysis, stress testing, performance by country, and live demo. |
| `hotel_bookings_cleaned.csv` | The cleaned dataset containing 10,000 bookings. |
| `hotel_bookings.csv` | The original, full dataset. |
| `confusion_matrix.png` | Confusion matrix generated during our progress report. |

## How to Run the Project

Make sure Python 3 is installed, along with the following packages:

`pip install pandas numpy scikit-learn matplotlib jupyter`

1. Download or clone the repository.
2. Make sure `Final_Pitch_Additions_v2.ipynb` and `hotel_bookings_cleaned.csv` are in the same folder.
3. Open the notebook using Jupyter.
4. Select **Run All** to execute the notebook.

The grid search may take a minute or two to complete.

## Live Demo

The final section of our notebook includes an interactive demonstration of how Cancel-Smart could be used in a real-world scenario.

By calling the `predict_booking(...)` function and providing the details of a reservation, users can see the estimated probability of cancellation, the model's prediction, and its potential financial impact.

This was designed to demonstrate how a hotel manager could use our model as a decision-making tool rather than simply looking at model performance statistics.

## AI Use Statement

Throughout this project, we used Claude (Anthropic) as a supporting tool to help locate and describe the dataset, draft portions of our proposal and presentation, and assist with additional analyses. These included logistic regression, decision tree tuning, financial calculations, and stress testing.

The original baseline and decision tree results came from our own notebook. Team members also contributed their own explanations of why we selected this project and how we developed our cost breakdown.

Our team reviewed the results, calculations, and references before presenting the project.

## Dataset Credit

Antonio, N., Almeida, A., & Nunes, L. (2019). *Hotel booking demand datasets*. Data in Brief, 22, 41–49.

DOI: https://doi.org/10.1016/j.dib.2018.11.126

Dataset License: CC BY.
