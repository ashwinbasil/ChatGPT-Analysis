# ChatGPT Customer Review Sentiment Analysis

## Project Overview

This project analyses customer reviews of ChatGPT using Python and Natural Language Processing (NLP) techniques to understand customer satisfaction, identify recurring feedback patterns and highlight potential areas for product improvement.

Customer ratings provide a numerical indication of satisfaction, but they do not fully explain the reasons behind customer experiences. This project combines exploratory data analysis, sentiment analysis and text analysis to examine both numerical ratings and unstructured review text.

The primary objective is to answer the following business question:

**What do customers appreciate about ChatGPT, what problems do they frequently report, and how can these findings support product improvement?**

## Project Objectives

- Examine customer ratings and review patterns.
- Clean and prepare customer review data for analysis.
- Calculate sentiment polarity and subjectivity using TextBlob.
- Classify reviews into positive, neutral and negative sentiment categories.
- Compare text-based sentiment with numerical customer ratings.
- Extract frequently occurring keywords, bigrams and trigrams.
- Visualise customer feedback using charts and word clouds.
- Translate analytical findings into actionable business recommendations.

## Dataset Description

The dataset contains customer reviews of ChatGPT with the following attributes:

| Column | Description |
|---|---|
| Review ID | Identifier associated with each review |
| Review | Written customer feedback |
| Ratings | Customer rating from 1 to 5 |
| Review Date | Date and time when the review was submitted |

**Dataset source:** [Insert the original dataset source or download link here.]

The original dataset contained 196,727 records.

Following data cleaning and exact duplicate removal, the dataset contained 194,216 records, including six records with missing review text.

A total of 194,210 reviews with usable text were available for sentiment and text analysis.

## Technologies and Libraries

The project was implemented using Python in Google Colab.

| Technology / Library | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| TextBlob | Sentiment polarity and subjectivity |
| Scikit-learn | Keyword and phrase extraction |
| WordCloud | Word cloud visualisations |
| Regular Expressions (re) | Text cleaning and preprocessing |

## Project Workflow

### 1. Data Loading and Preparation

The dataset was loaded into a Pandas DataFrame and inspected to understand its structure, data types and quality.

Data preparation included:

- Standardising column names.
- Identifying missing values.
- Converting ratings into numeric format.
- Converting review dates into datetime format.
- Identifying and removing exact duplicate records.
- Investigating repeated Review IDs without automatically deleting potentially valid records.
- Cleaning whitespace and preparing review text for NLP analysis.

After removing 2,511 exact duplicate records, 194,216 records remained.

The six records with missing review text were retained in the cleaned dataset but excluded from text-based analysis.

### 2. Exploratory Data Analysis (EDA)

Exploratory analysis was performed to identify patterns in customer ratings, review volume and review characteristics.

Key analyses included:

- Customer rating distribution.
- Monthly review volume.
- Monthly average customer ratings.
- Review length distribution.
- Review length comparison across rating categories.
- Correlation analysis.

**Key EDA findings:**

- Average customer rating: approximately 4.50 out of 5.
- Five-star reviews: 76.34%.
- Median review length: 4 words.
- Average review length: approximately 8.77 words.
- Monthly average ratings ranged from 4.33 to 4.54.
- Lower-rated reviews generally contained more words than higher-rated reviews.

### 3. Sentiment Analysis

TextBlob was used to calculate sentiment polarity and subjectivity for each review containing usable text.

**Polarity** measures the sentiment expressed in the review, ranging from -1 to +1.

**Subjectivity** measures the degree to which the language is opinion-based, ranging from 0 to 1.

Reviews were classified according to polarity:

- Positive: Polarity greater than 0.
- Neutral: Polarity equal to 0.
- Negative: Polarity below 0.

**Sentiment analysis results:**

| Sentiment | Reviews | Percentage |
|---|---:|---:|
| Positive | 148,219 | 76.32% |
| Neutral | 37,922 | 19.53% |
| Negative | 8,069 | 4.15% |
| **Total** | **194,210** | **100%** |

Additional findings:

- Average polarity: 0.4469.
- Median polarity: 0.5000.
- Average subjectivity: 0.5167.
- Median subjectivity: 0.6000.

The analysis also compared TextBlob sentiment classifications with rating-based sentiment groups.

Approximately 26.03% of reviews showed disagreement between the two approaches. This highlights the differences between numerical ratings and automated text-based sentiment classification.

### 4. Text Analysis and Keyword Extraction

Positive and negative reviews were analysed separately to identify frequently occurring terms and phrases.

Text preprocessing included:

- Lowercase conversion.
- URL and HTML removal.
- Contraction expansion.
- Punctuation and special-character removal.
- Whitespace normalisation.
- Stopword removal while preserving important negation words such as "no", "not", "nor" and "never".

Keyword extraction was performed using Scikit-learn's CountVectorizer.

The following techniques were used:

**Unigram Analysis**

Identifies frequently occurring individual words.

Examples:

- Positive: good, best, great, helpful, useful and amazing.
- Negative: wrong, bad, answer, error, time and useless.

**Bigram Analysis**

Identifies frequently occurring two-word phrases.

Examples:

- Positive: good app, best app, great app and really helpful.
- Negative: not good, not working, wrong answer and wrong information.

**Trigram Analysis**

Identifies frequently occurring three-word phrases.

Examples:

- Positive: best AI app, really good app and user friendly interface.
- Negative: does not work, gives wrong answers and not able login.

Because positive and negative review groups differ substantially in size, keyword prevalence was also calculated per 1,000 reviews to enable a more meaningful comparison.

### 5. Word Cloud Visualisation

Separate word clouds were generated for positive and negative reviews.

The positive word cloud highlighted terms associated with usefulness, satisfaction, educational support and application features.

The negative word cloud highlighted terms associated with incorrect answers, technical issues, application performance and account accessibility.

Word clouds were used as supplementary visualisations alongside frequency tables and phrase analysis.

## Key Business Insights

The analysis identified several potential areas of business importance.

| Area | Observation | Recommendation |
|---|---|---|
| Response accuracy | Negative reviews frequently mentioned wrong answers and incorrect information. | Investigate response quality and improve uncertainty communication. |
| Application reliability | Reviews contained references to errors and application failures. | Monitor application stability and failed requests. |
| Account accessibility | Login and account-related terms appeared in negative feedback. | Investigate authentication and account access issues. |
| Performance | Terms such as slow and time appeared in negative reviews. | Examine application responsiveness and performance. |
| Educational support | Positive reviews frequently mentioned students, studying and homework. | Explore improvements to learning-oriented functionality. |
| Multimodal features | Voice and image-related terms appeared in customer feedback. | Investigate usability and customer experience across these features. |

These recommendations represent potential investigation priorities based on review patterns. They do not establish confirmed root causes.

## Project Limitations

- TextBlob is a general-purpose, lexicon-based sentiment analysis tool and may struggle with sarcasm, informal language, emojis, negation and mixed opinions.
- Sentiment classifications have not been independently validated against human-labelled ground truth.
- Numerical ratings and automated sentiment labels are not interchangeable measures.
- Keyword frequency does not independently establish the context or cause of customer dissatisfaction.
- The analysis represents the available dataset and may not generalise to the entire ChatGPT user population.
- The dataset covers a limited observation period.

The results should therefore be interpreted as exploratory findings rather than definitive measurements of customer satisfaction.

## Repository Structure

The repository is intended to contain the following project files:

```text
ChatGPT-Analysis/
│
├── README.md
├── ChatGPT_Analysis.ipynb
└── chatgpt_reviews.csv
```

The notebook and dataset filenames above are suggested names. Update this structure to match the files actually committed to the repository.

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/ashwinbasil/ChatGPT-Analysis.git
```

### 2. Navigate to the project directory

```bash
cd ChatGPT-Analysis
```

### 3. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn textblob scikit-learn wordcloud
```

### 4. Open the notebook

Open the project notebook using Jupyter Notebook or upload it to Google Colab.

If using Google Colab, upload the dataset when prompted or place it in the notebook's working directory.

### 5. Run the analysis

Execute the notebook cells sequentially, starting with data loading and preparation and continuing through exploratory analysis, sentiment analysis, keyword extraction and visualisation.

## Conclusion

This project demonstrates how Python and Natural Language Processing can be used to analyse large volumes of unstructured customer feedback.

By combining numerical ratings, sentiment classification, keyword extraction and visualisation, the analysis identifies recurring customer feedback patterns and translates them into potential product improvement opportunities.

The project highlights the value of combining structured and unstructured data to support customer experience analysis and data-driven decision-making.

---

**Project:** ChatGPT Customer Review Sentiment Analysis  
**Author:** Ashwin Basil  
**GitHub:** [ashwinbasil](https://github.com/ashwinbasil)  
**Repository:** [ChatGPT-Analysis](https://github.com/ashwinbasil/ChatGPT-Analysis)
