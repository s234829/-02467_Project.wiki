### Amazon Movie Reviews Network

*insert about the project page here*

## The dataset

The dataset used in this project is the "Amazon Reviews" dataset collected in 2023 by McAuley Lab. You can check it out yourself by visiting:

https://amazon-reviews-2023.github.io/

Specifically, we are using a subset: 'Movies_and_TV'. It contains 1.8M different user reviews across both a 'review' and 'meta' portion. The review portion simply contains the reviews, their associated user ID's, product ID's (called ASIN: Amazon Standard Identification Number. Which we will henceforth refer to simply as ASIN) and extra stuff like a timestamp, and a link to the product page jpg. Throughout the report we may refer to an ASIN as a product, a movie or a TV show. For all intents and purposes they are the same unless otherwise specified, since the dataset covers both physical media and digital Amazon Prime releases.

The meta portion contains the metadata. Most of it is not important. We will gather the movie titles, genres and rating number primarily. We have much more detailed information on the precise structure and removal of dataset features in our notebook which can be accessed on the root of this github page. Lets take a look at the distribution of reviews in the dataset:

![Histograms](https://github.com/s234829/-02467_Project/blob/main/Figures/dataset_hist1.png)

The left histogram shows that the vast majority of Movies have less than ~1000 reviews with a few extremely popular movies creating a long right tail. Similarly, the right plot shows an identical tendency among users. Most users have written less than ~50 reviews where a few prolific writers are in the 200+ range. 

Overall the dataset is quite large. 7GB uncompressed and 17M+ reviews (rows). This needs to be cut down.

## Data Cleaning















































































