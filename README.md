# PRODIGY_DS_04

## Sentiment Analysis and Visualization of Twitter Data

As part of Task 04 of my Data Science Internship at Prodigy InfoTech, I worked on analyzing Twitter sentiment data to understand how people feel about different brands and topics.

The goal of this project was not to build a complex machine learning model but to explore, clean, analyze, and visualize sentiment information from a real-world dataset. Through this project, I learned how social media data can be used to understand public opinion and brand perception.

---

## About the Dataset

The dataset contains tweets along with:

- Tweet ID
- Entity (Brand/Product)
- Sentiment
- Tweet Content

The sentiment labels include:

- Positive
- Negative
- Neutral
- Irrelevant

These categories help identify how users react to different brands and topics on Twitter.

---

## What I Did

### 1. Loaded the Dataset

I imported the dataset using Pandas and explored its structure to understand the available features.

```python
df = pd.read_csv('twitter_training.csv', names=col_names)
```

---

### 2. Data Cleaning

Before starting the analysis, I cleaned the dataset by:

- Removing rows with missing values
- Removing duplicate records
- Checking dataset dimensions
- Verifying data quality

```python
df.dropna(inplace=True)
df.drop_duplicates(inplace=True)
```

This step ensured that the visualizations and observations were based on valid data.

---

### 3. Sentiment Distribution Analysis

I analyzed the overall sentiment distribution of tweets in the dataset.

```python
sentiment_counts = df['Sentiment'].value_counts()
```

Using a bar chart, I visualized how many tweets fall under each sentiment category.

This helped me understand the overall mood of the dataset.

---

### 4. Brand-Specific Sentiment Analysis

To make the analysis more focused, I selected tweets related to Microsoft.

```python
brand_data = df[
    df['Entity'].str.contains(
        'Microsoft',
        case=False
    )
]
```

I then calculated the sentiment distribution specifically for Microsoft-related tweets.

---

### 5. Data Visualization

#### Overall Sentiment Distribution

A bar chart was created to compare different sentiment categories.

```python
plt.figure(figsize=(6,3))
sentiment_counts.plot(kind='bar')
```

#### Microsoft Sentiment Distribution

A pie chart was used to visualize the proportion of sentiments associated with Microsoft.

```python
plt.pie(
    brand_sentiment_counts,
    labels=brand_sentiment_counts.index,
    autopct='%1.1f%%'
)
```

These visualizations make it easier to interpret public opinion at a glance.

---

## Libraries Used

- Pandas
- Matplotlib
- TextBlob
- Python

---

## Project Structure

```text
PRODIGY_DS_04/
│
├── twitter_training.csv
├── PRODIGY_DS_04.ipynb
├── README.md
└── LICENSE
```

---

## Key Learnings

While working on this project, I learned:

- How sentiment datasets are structured
- Data cleaning techniques using Pandas
- Handling missing and duplicate data
- Basic sentiment analysis workflow
- Creating meaningful visualizations with Matplotlib
- Extracting insights from social media data

---

## Sample Insights

Some observations that can be drawn from this analysis include:

- The dataset contains a mix of positive, negative, neutral, and irrelevant tweets.
- Brand-specific sentiment can differ significantly from overall sentiment.
- Visualization helps quickly identify public perception trends.
- Social media data can be useful for understanding customer opinions and brand reputation.

---

## Future Improvements

Some enhancements that can be added in the future:

- Perform sentiment prediction using machine learning models
- Compare multiple brands simultaneously
- Generate word clouds for each sentiment category
- Apply NLP preprocessing techniques
- Create interactive dashboards using Plotly or Power BI

---

## Internship Task

**Prodigy InfoTech - Data Science Internship**

**Task 04:** Analyze and visualize sentiment patterns in social media data to understand public opinion and attitudes toward specific topics or brands.

---

## Author

**Ayush Sharma**

M.Tech in Artificial Intelligence and Machine Learning  
Indian Institute of Technology Madras

GitHub: https://github.com/Ayush-Sharmaaa
