## Dataset
This project we use Amazon Reviews 2023 provided by UCSD [1], which contains data from May. 1996 to Sep. 2023.
We have chosen to focus on a subset of the dataset. more specifically the "Movies and TV". The dataset consists of a metadata file, which contains information about the product in our case, a movie or TV show. Like title, price, number of rating, average rating and so on. And a review file, which contains all the information about all reviews on products in this category.
You can explore the subset for yourself via these links [Download meta](https://mcauleylab.ucsd.edu/public_datasets/data/amazon_2023/raw/meta_categories/meta_Movies_and_TV.jsonl.gz), [Download review](https://mcauleylab.ucsd.edu/public_datasets/data/amazon_2023/raw/review_categories/Movies_and_TV.jsonl.gz)

It contains 6.5M unique user reviews. Every review has an associated user ID and product ID (called ASIN: Amazon Standard Identification Number. Which we will henceforth refer to simply as ASIN), as well as a timestamp, a review title, and the review text. Throughout the report we may refer to an ASIN as a product, a movie or a TV show. For all intents and purposes they are the same unless otherwise specified, since the dataset covers both physical media and digital Amazon Prime releases.

The meta portion contains the metadata. Most of it is not important to our analysis. We primarily use the movie titles, genres, and rating numbers. We have much more detailed information on the precise structure and removal of dataset features in our [Explainer notebook](https://nbviewer.org/github/s234829/-02467_Project/blob/main/explainer_notebook.ipynb). Let's take a look at the distribution of reviews in the dataset:

![Histograms](https://github.com/s234829/-02467_Project/blob/main/Figures/dataset_hist1.png)

The left histogram shows that the vast majority of Movies have less than ~1000 reviews with a few extremely popular movies creating a long right tail. Similarly, the right plot shows an identical tendency among users. Most users have written less than ~50 reviews where a few prolific writers are in the 200+ range. 

Overall the review dataset is quite large. 7GB uncompressed and 17M+ reviews (rows) and a whopping 1 Billion tokens. 


##  Data Cleaning

Our data cleaning methods are simple. Since our goal is to create a meaningful community analysis, we want to remove noisy and 'irrelevant' review data that might not contribute semantically, and structurally. 

Firstly, we are removing all unverified purchases and reviews that have zero 'helpful vote'. To keep every entry as rich as possible, we only use reviews with 10 words or more. Since Amazon is an enormous marketplace and the world of cinema is vast, products with less than 15 reviews are also removed. We deem that these probably are not very popular movies - these would have a hard time contributing to communities and would introduce a lot of noise. 

After this cleaning, we reduce the size to just 34,333 products and 1,341,856 reviews. In spite of this, many of these products do not have proper movie titles and so in future analysis we will have to reduce the dataset further to facilitate looking up movie titles. We will state as such explicitly when it is relevant. 

But, with this size the scope becomes computationally viable and as you will see - still with interesting insights.


## Final dataset
We merge the meta and review data on ASIN, which means we connect the reviews to the movie.
This is the merged dataset, that we use for all further analysis. <br>
You can download it [here](https://drive.google.com/file/d/1ppGg2aazhYTRW9Bu_1ijs2bxDF1yMz9D/view?usp=sharing)

## References
[1] Y. Hou, J. Li, Z. He, A. Yan, X. Chen, and J. McAuley, "Bridging Language and Items for Retrieval and Recommendation," *arXiv preprint arXiv:2403.03952*, 2024.  [arXiv link](https://arxiv.org/abs/2403.03952)