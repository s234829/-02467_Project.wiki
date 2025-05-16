## Dataset
This project we use Amazon Reviews 2023 provided by UCSD [1], which contains data from May. 1996 to Sep. 2023.
We have chosen to focus on a subset of the dataset. more specifically the "Movies and TV". The dataset consists of a metadata file, which contains information about the product in our case, a movie or TV show. Like title, price, number of rating, average rating and so on. And a review file, which contains all the information about all reviews on products in this category.
You can explore the subset for yourself via these links [Download meta](https://mcauleylab.ucsd.edu/public_datasets/data/amazon_2023/raw/meta_categories/meta_Movies_and_TV.jsonl.gz), [Download review](https://mcauleylab.ucsd.edu/public_datasets/data/amazon_2023/raw/review_categories/Movies_and_TV.jsonl.gz)

It contains 1.8M different user reviews across both a 'review' and 'meta' portion. The review portion simply contains the reviews, their associated user ID's, product ID's (called ASIN: Amazon Standard Identification Number. Which we will henceforth refer to simply as ASIN) and extra stuff like a timestamp, and a link to the product page jpg. Throughout the report we may refer to an ASIN as a product, a movie or a TV show. For all intents and purposes they are the same unless otherwise specified, since the dataset covers both physical media and digital Amazon Prime releases.

The meta portion contains the metadata. Most of it is not important. We will gather the movie titles, genres and rating number primarily. We have much more detailed information on the precise structure and removal of dataset features in our notebook which can be accessed on the root of this github page. Lets take a look at the distribution of reviews in the dataset:

![Histograms](https://github.com/s234829/-02467_Project/blob/main/Figures/dataset_hist1.png)

The left histogram shows that the vast majority of Movies have less than ~1000 reviews with a few extremely popular movies creating a long right tail. Similarly, the right plot shows an identical tendency among users. Most users have written less than ~50 reviews where a few prolific writers are in the 200+ range. 

Overall the dataset is quite large. 7GB uncompressed and 17M+ reviews (rows) and a whopping 1 Billion tokens. This needs to be cut down.

##  Data Cleaning

Our data cleaning efforts are immediately very easy. Since our goal is to create meaningful community analysis we want to remove noisy or 'irrelevant' review data that might not meaningfully contribute semantically, and structurally. 

Firstly we are removing all unverified purchases, people that never got a 'helpful vote' are removed as well. And to keep every entry as rich as possible we will only select reviews with 10 words or more. Since Amazon is an enormous marketplace and the world of cinema is vast, products with less than 15 reviews are also removed. We deem that these probably are not very popular movies - these would have a hard time contributing to communities and would introduce a lot of noise. 

After taking these precautions we reduce the size down to just 34,333 higher quality reviews. In spite of this, many of these entries do not have proper movie titles and so in future analysis we will have to reduce the dataset further to facilitate looking up movie titles. We will state as such explicitly if relevant. 

But, with this size the scope becomes computationally viable and as you will see - still with interesting insights.

##  Creating the Graph: Co-Reviews

Now that we have sizeable dataset we can create our graph. We start by connecting two ASIN's together if a single user has reviewed both. That means, each node is an ASIN with an associated movie title and one or more user reviews. The edge strength therefore represent _how many times_ some user has reviewed _both_ movies. That also means, if a single user has just 100 reviews they introduce:


$$ \text{Edges} = n \cdot (n - 1) / 2 = 100 \cdot 99 / 2 = 4,950 $$


Unique edges. Due to this effect, the unmodified graph explode in edge count (34,332 nodes and 2,651,063 edges). Besides, nodes with just weight 1 wont be particularly interesting for community analysis. We want to find communities that are actually representative of interests across _many_ people. Therefore we have pruned the graph to only include edges that have a weight of at least 2. This dramatically reduces the size of the graph, making it viable to compute on - but it also means the graph itself is more relevant in the sense that it better captures communities, not just single person interests. 

Our final graph then, has 20,711 nodes and 91,728 edges.



## Final dataset
This is the merged dataset, that we use for all further analysis. <br>
You can download it here (link, might not be possible since github file size limit)


## References
[1] Y. Hou, J. Li, Z. He, A. Yan, X. Chen, and J. McAuley, "Bridging Language and Items for Retrieval and Recommendation," *arXiv preprint arXiv:2403.03952*, 2024.  [arXiv link](https://arxiv.org/abs/2403.03952)