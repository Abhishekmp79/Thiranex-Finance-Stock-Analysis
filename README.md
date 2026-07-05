# Tesla Stock Price Analysis & Prediction | Thiranex Internship (Task 4)

## Project Title
**Real-World Data Project in Finance Domain**  
Tesla (TSLA) Stock Price Analysis, Technical Indicators & Machine Learning Prediction

## Project Overview
This project performs a comprehensive analysis of Tesla (TSLA) stock data from January 2020 to July 2025. Using the `yfinance` library, the project covers data collection, cleaning, Exploratory Data Analysis (EDA), technical indicator generation, visualization, and predictive modeling using Machine Learning.

The main objective was to understand stock price behavior, volatility patterns, and build a model to support investment decision-making.

## Key Insights
- Tesla stock exhibited **high volatility** with several sharp upward and downward trends during the period.
- `High`, `Low`, and `Open` prices were the strongest predictors of the closing price.
- The **50-day and 200-day Moving Averages** proved effective in identifying long-term trends.
- Significant spikes in trading volume were observed during major price movements.
- The Random Forest model achieved a strong **R² score of 0.9959**, demonstrating high accuracy on historical data.

## Visualizations Created
- Tesla Stock Price Trend with 50-day & 200-day Moving Averages
- Closing Price vs 50-day & 200-day MA Crossover (Golden/Death Cross)
- Distribution of Daily Returns
- Trading Volume Over Time
- Correlation Heatmap
- Feature Importance Plot

## Business Recommendations
- Investors should closely monitor the crossover between the **50-day and 200-day Moving Averages** (Golden Cross for bullish signals and Death Cross for bearish signals).
- Due to high volatility, strict risk management strategies such as stop-loss orders are essential.
- Machine Learning models can be used as a supporting tool for short-term price prediction.
- Long-term investors should combine technical analysis with strong fundamental research of the company.

## Technologies Used
- **Python 3**
- `yfinance` – Live stock data collection
- Pandas & NumPy – Data manipulation and analysis
- Matplotlib & Seaborn – Data visualization
- Scikit-learn – Machine Learning (Random Forest Regressor)

## Dataset Information
- **Company**: Tesla, Inc. (TSLA)
- **Time Period**: January 2020 – July 2025
- **Frequency**: Daily
- **Source**: Yahoo Finance (via `yfinance`)
- **Records**: 1,383 trading days

## Project Structure
- `Tesla_Stock_Analysis.ipynb` → Main Jupyter Notebook
- `requirements.txt`
- `README.md`

## How to Run
```bash
# Install dependencies
pip install -r requirements.txt

# Launch the notebook
jupyter notebook Tesla_Stock_Analysis.ipynb