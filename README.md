# GTC ML Project 1 - Hotel Bookings

## Project Objective
This project focuses on **data cleaning and preprocessing** for a hotel booking cancellation prediction model. The goal is to prepare the raw dataset into a clean, machine-learning-ready format.

## Dataset
- File: `hotel_bookings.csv`
- Contains hotel booking information such as: guests, stay nights, ADR (Average Daily Rate), country, meal type, etc.

## Phases Completed
1. **Exploratory Data Analysis (EDA)**
   - Checked data types and summary statistics
   - Visualized missing values
   - Detected outliers in `adr` and `lead_time`

2. **Data Cleaning**
   - Handled missing values (`company`, `agent`, `country`, `children`)
   - Removed duplicate rows
   - Capped ADR values between realistic ranges (e.g., 60-150)
   - Fixed date columns (`arrival_date`, `reservation_status_date`)

3. **Feature Engineering & Preprocessing**
   - Created new features: `total_guests`, `total_nights`, `is_family`
   - One-Hot Encoding for low-cardinality features (`meal`, `market_segment`)
   - Grouped infrequent countries into "Other" and applied one-hot encoding
   - Removed data leakage columns (`reservation_status`, `reservation_status_date`)

4. **Train/Test Split**
   - Split dataset into training (80%) and testing (20%) sets

## How to Run
1. Open the `hotel_bookings.ipynb` notebook in Google Colab or Jupyter Notebook.
2. Upload the `hotel_bookings.csv` dataset.
3. Run all cells sequentially.

## Notes
- This project focuses on data cleaning and preprocessing only.
- The dataset is ready for building machine learning models after these steps.
