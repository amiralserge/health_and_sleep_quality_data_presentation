# Udacity Statistics for Data Analysis Project: Health and Sleep Quality Data Analysis

This project uses descriptive statistics and visualizations to explore relationships between sleep, health, and daily habits in the Sleep Health and Lifestyle Dataset.

## Dataset

The notebook downloads the dataset from Kaggle at runtime using `kagglehub`; no local data file is required.

Source: [Sleep Health and Lifestyle Dataset](https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset)

The data includes demographic and lifestyle measures such as age, occupation, sleep duration and quality, physical activity, stress, BMI category, blood pressure, heart rate, daily steps, and sleep disorders.

## Analysis

The notebook:

- Reviews the dataset structure and identifies examples of continuous, integer, ordinal, and nominal variables.
- Uses a histogram and mean, median, and mode to examine daily physical activity.
- Uses a histogram and descriptive statistics (including spread and quartiles) to examine daily steps.
- Uses a histogram and boxplot, along with mean, median, and mode, to examine heart rates.

### Findings

- Physical activity levels appear reasonably balanced, with the mean and median relatively close.
- Daily steps are centered around 7,000 (mean approximately 6,817; median 7,000; mode 8,000). The standard deviation is approximately 1,618 steps, and the range is 7,000 steps, indicating noticeable variation.
- Heart rates are centered around 70 BPM (mean approximately 70.17; median 70; mode 68). The visualizations suggest a slight right skew, with several higher outliers between 80 and 86 BPM.

These are descriptive observations from the dataset and do not establish causal relationships.

## Run the notebook

1. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Start Jupyter:

   ```bash
   jupyter notebook workbook.ipynb
   ```

3. Run the notebook cells. The first cells download the dataset through KaggleHub.
