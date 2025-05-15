We chose to look closer at the sentiment of the reviews in general and investigate the most impactful movies from our community clustering. 

## Sentiment analysis
At first we looked at the general sentiment of all reviews. We used nltk to **short explaintion of what NLTK is and how we have used it

<div align="center">
  <img src="https://github.com/s234829/-02467_Project/blob/main/Figures/Sentiment_category.png" alt=" Sentiment distribution in 3 categories (positive, neutral, negative)"> <br>
<figcaption>Figure 1: Sentiment distribution, with a neutral threshold of -0.1 to 0.1 </figcaption>
</div>

We see that a clear majority of the reviews are positive. We created a histogram of the sentiment distribution to see if the neutral threshold has set correctly.
<div align="center">
  <img src="https://github.com/s234829/-02467_Project/blob/main/Figures/Sentiment_scores.png" alt=" Histogram of sentiment scores in the range -1 to 1"> <br>
<figcaption>Figure 2: Sentiment scores</figcaption>
</div>
From Figure 2 we could see that a large part of the reviews were significantly positive. 

##  Word cloud
A word cloud is a way of visualizing the most frequent words used in the reviews of a community. This can both help use see what the community is about and, which kinds of words are used to describe its members. 