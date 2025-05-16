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
A word cloud is a way of visualizing the most frequent words used in the reviews of a community. This can both help use see what the community is about and, which kinds of words are used to describe its members. The most frequent words were found by calculating the TF-IDF (Term Frequency - Inverse Document Frequency) which measures how important a particular word, is relative to a collection of documents. It downweights frequent words (such as "the", "is", and "and") and highlights rare but important words in a specific document. The following figure shows the word clouds that we generated for each community.

<div align="center">
<img src="https://github.com/s234829/-02467_Project/blob/main/Figures/word_cloud.png" width="900">
</div>

<figcaption>Figure 3: Word cloud showing most frequent words from each community</figcaption>

For most of the communities, the TF-IDF words include common and generic terms such as 'love', 'movi(e)', 'great', and 'watch', which do not provide much specific insight into the nature of the community or the type of content its members are engaging with. These communities appear to be centered around general entertainment, covering a broad range of popular movies and shows without a strong thematic focus. The only way we know more about these communities is through the top title in each community. However, communities 44 and 37 stand out from the rest as we can see that the TF-IDF words do in fact provide information about the nature of the community. Hence, we have decided to focus and describe these in further detail.

Community 44:
This community's top TF-IDF words include: 'workout', 'yoga', 'dvd', 'exercise', and 'routine'. The top movie in this community is The Green Mile (Single Disc) which is a fantasy/crime/drama movie, however, the dominant words in the word cloud indicate that the community is centered around fitness, health, and exercise-related video content. This suggests that the users in this community are likely to be interested in home workout DVDs, yoga sessions, and guided fitness routines, which reflects in the frequent use of words associated with fitness. The presence of The Green Mile as the top reviewed movie could indicate that this community contains a small subgroup that reviews both fitness DVDs and classic drama movies. It is also possible that users interested in fitness DVDs also happen to engage with certain popular movies, like The Green Mile.

Community 37:
This community's top TF-IDF words include: 'anime', 'season', 'love', 'series', 'episode', and 'dvd'. The top reviewed movie is Masterpiece Classic: Downton Abbey, Season 3 [Blu-ray] which is a Western period drama, however, the dominant vocabulary strongly reflects a focus on anime and serialized storytelling genres. Nevertheless, Downtown Abbey being the top reviewed show still makes sense because it is a series and the frequent mention of words such as 'anime', 'series', and 'episode' suggests that this community gravitates toward episodic content where fans engage by reviewing shows season by season.

## References
[1] S. Bird, E. Klein, and E. Loper, Natural Language Toolkit (NLTK). Available: [NLTK Documentation](https://www.nltk.org/index.html)