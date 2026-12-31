# Sentiment Analysis

Analysis of sentiment and engagement in social media posts from Facebook, Instagram and Twitter, using Excel and Power BI.

![Dashboard](Dashboard.png)

## Objective
To find the overall mood of the posts, compare platforms and see which sentiment gets the most engagement.

## Tools
- **Excel:** data cleaning
- **Power BI and DAX:** interactive dashboard


## Data Cleaning
- Trimmed extra spaces
- Removed the index column and duplicate rows
- Grouped sentiments into Positive, Neutral and Negative
- Added an Engagement column (likes + retweets)

## Key Findings
- **58.6%** of posts are positive, **31.0%** negative and **10.4%** neutral.
- **Net sentiment** is +27.6 points.
- **Platforms are similar:** negative share ranges only from 30.0% to 32.2%.
- **Positive posts lead on every platform**, from 57.8% on Instagram to 60.1% on Facebook.
- **Positive posts get more engagement:** 70.0 on average, compared with 55.8 for negative and 59.9 for neutral.
  
## Limitations
- The dataset is small and may be synthetic.
- About 40% of posts are from 2023.
- Sentiment grouping involves manual judgement.

## Files
- `Cleaned Data.xlsx`: cleaned data
- `Sentimental analysis.pbix`: Power BI dashboard
- `Dashboard.png`: dashboard screenshot
