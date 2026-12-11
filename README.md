Cancel-Smart

An AI-driven prediction tool that estimates whether a hotel booking will be canceled.

We also built a pitch for it: a business case for a small, hypothetical client (Brenton Hotel, Newport, RI), a comparison of what the hotel earns with and without our tool, and a live demo that scores a booking and shows the dollar difference.

Built for CSCI 427 (Rhode Island College, Prof. Jeong) as the final group project and presented at Joint Shark Tank Day.

Team: Jake Cain, Pathe Tolo, Tony Yang

The problem

A late cancellation can leave a room empty that is hard to resell. If a revenue manager knew which bookings were likely to cancel, the hotel could plan around them instead of absorbing the loss.

The data
Source: the public Hotel Booking Demand dataset (two Portuguese hotels, a city hotel and a resort hotel; arrivals July 2015 to August 2017; 119,390 bookings, 32 columns).
Paper: Antonio, Almeida & Nunes (2019), "Hotel booking demand datasets," Data in Brief 22. DOI: 10.1016/j.dib.2018.11.126. Licensed CC BY.
Our sample: a stratified random sample of 10,000 bookings (seed 427), 37.04% canceled.
Cleaning: columns that would leak the answer or add little were removed (for example reservation_status, reservation_status_date, assigned_room_type, agent, company), leaving 24 columns. Our guests' country is kept as a feature.
The models

All models use the same 80/20 stratified split (8,000 train / 2,000 test, seed 427) and the same scikit-learn preprocessing pipeline (impute, scale, one-hot encode).

Model	Accuracy	Sensitivity (cancellations caught)	Precision	Net value / year*
Baseline: never predicts a cancellation	62.95%	0%	n/a	-$370,500
Decision tree	81.65%	72.3%	76.8%	$146,350
Logistic regression	80.65%	62.9%	80.6%	$80,100
Decision tree, tuned (grid search on sensitivity)	80.05%	79.4%	70.5%	$192,050

*Dollar figures use our own assumptions, not a real hotel's books: 10,000 bookings a year, $100 gained per cancellation caught, $15 lost per false alarm, $100 lost per missed cancellation, and $7,000 of first-year costs. Change them in the notebook and re-run.

Our proposal target (sensitivity of at least 0.70 at precision of at least 0.20, beating random flagging) is met by the tuned tree and missed by logistic regression.

What we found, including the weak spots
The model is profitable under our assumptions, and stays profitable after a 5-point stress test (5 percentage points of all bookings moving from caught to missed): $92,050 a year. Break-even is a sensitivity of about 53%.
A trivial "flag every booking" rule beats the model at $15 per false alarm. The model wins once a false alarm costs more than about $31.59. The real cost per false alarm is something a pilot would have to measure.
The model is much better for Portuguese guests than for others: about 95% sensitivity for Portuguese guests and 54% for all other countries (tuned tree, test set). Without Portuguese bookings, the tuned tree reaches 67% sensitivity and about $57,000 a year, below our target.
Worst and best case across the dollar assumptions: -$66,700 to +$396,425 a year.
Repository contents
File	What it is
Final AI Project.ipynb	Data cleaning: builds the cleaned sample from the full dataset
Hotel_Booking_Progress_Report.ipynb	Early work: baseline, decision tree, cross-validation, first dollar estimate
Final_Pitch_Additions_v2.ipynb	Final analysis: second model, tuning, test results, dollars, break-even, stress tests, fairness by group, no-Portugal test, and the live demo
hotel_bookings_cleaned.csv	Cleaned 10,000-booking sample used by the final notebook
hotel_bookings.csv	Full original dataset
confusion_matrix.png	Confusion matrix image from the progress report
How to run it
Install Python 3 and the packages: pip install pandas numpy scikit-learn matplotlib jupyter
Put Final_Pitch_Additions_v2.ipynb and hotel_bookings_cleaned.csv in the same folder.
Open the notebook in Jupyter and choose Run All. The grid search takes a minute or two.

The last section is the live demo: call predict_booking(...) with a booking's details to get the model's cancellation probability and its keep/cancel call.

AI-use statement

We used Claude (Anthropic) as an assistant to find and describe the dataset, to draft the proposal and slides, and to run extra analyses (logistic regression, tuned-tree test scores, dollar and stress tests). The baseline and decision-tree results come from our own notebook. Teammates wrote the "why we chose this" and cost-breakdown content. The team checked the links and numbers before presenting.

Credit

Dataset: Nuno Antonio, Ana de Almeida and Luis Nunes (2019), Hotel booking demand datasets, Data in Brief 22, 41-49.
