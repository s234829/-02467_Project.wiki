We chose to look closer at the sentiment of the reviews in general and investigate the most impactful movies from our community clustering. 

## Sentiment analysis
At first, we looked at the general sentiment of all reviews. We used Natural Language Toolkit[1] (NLTK) to get a sentiment analysis of the review text. NLTK is a tool, that can provide a combined sentiment score based on the entire text. It uses a lexicon with known words and scores. The sentiment score will be a result from -1 to 1, where -1 is very negative and 1 is very positive. 
<div align="center">
<table><tr>
  <td><img src="https://github.com/s234829/-02467_Project/blob/main/Figures/sentiment%20category%20distribution.png" width="500"></td>
  <td><img src="https://github.com/s234829/-02467_Project/blob/main/Figures/distribution%20of%20sentiment%20scores.png" width="500"></td>
</tr></table>
<figcaption>Figure 1: Sentiment categories, with a neutral threshold of -0.1 to 0.1. Figure 2: Sentiment distributions in the range -1 to 1 </figcaption>
</div> <br>

We see that a clear majority of the reviews are positive. We created a histogram of the sentiment distribution to see if the neutral threshold has set correctly. From Figure 2 we could see that a large part of the reviews were significantly positive. 

##  Word cloud
A word cloud is a way of visualizing the most frequent words used in the reviews of a community. This can both help use see what the community is about and, which kinds of words are used to describe its members. 

<div align="center">
<img src="https://github.com/s234829/-02467_Project/blob/main/Figures/word_cloud.png" width="900">
</div>

<figcaption>Figure 3: Word cloud showing most frequent words from each community</figcaption>

## References
[1] S. Bird, E. Klein, and E. Loper, Natural Language Toolkit (NLTK). Available: [NLTK Documentation](https://www.nltk.org/index.html)