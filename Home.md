# Amazon Movie Reviews Network
## About the project

We wish to investigate how **constructing a co-reviews graph can find patterns in consumer behavior of Movies to make an intelligent recommendation system**

In this project we show how to use a public dataset of Amazon review data to construct a network with deep communities. By leveraging methods in social science, we explore how these insights can give consumers better movie recommendations to create superior streaming and shopping experiences. We discover that there are clear distinguishing communities within the review data, how sentiment of popular titles can curb over time and how consumers react in reviews across different genres.

**Our scope covers an easy to digest website covering the following:**

1. The data collection and cleaning:
> How we reduce and clean the [Amazon Dataset](https://amazon-reviews-2023.github.io/) to get it into a manageable and higher quality state.
2. Network statistics, community detection and overview
> Both visual and numeric methods are used to explore each community, using network science and exploratory analysis.
3. Natural Language Processing and sentiment analysis
> **

We have also attatched an explainer notebook which can be found in the root directory - containing more detailed analysis and particulars about the methods used or rationale behind our decisions. 

# The dataset

The dataset used in this project is the "Amazon Reviews" dataset collected in 2023 by McAuley Lab. You can check it out yourself by visiting:

https://amazon-reviews-2023.github.io/

Specifically, we are using a subset: 'Movies_and_TV'. It contains 1.8M different user reviews across both a 'review' and 'meta' portion. The review portion simply contains the reviews, their associated user ID's, product ID's (called ASIN: Amazon Standard Identification Number. Which we will henceforth refer to simply as ASIN) and extra stuff like a timestamp, and a link to the product page jpg. Throughout the report we may refer to an ASIN as a product, a movie or a TV show. For all intents and purposes they are the same unless otherwise specified, since the dataset covers both physical media and digital Amazon Prime releases.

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

# Network Analysis

In this section we wish to first investigate the general features of the graph. Getting an overview of its general structure will allow us to gain insights into what kind of communities are forming among the users, what movies tend to attract similar consumer habits and indeed what Movies might dominate the network. With these insights we can for instance generate intelligent recommendations to users. Lets first look at the degree distribution:

![Degree Distribution](https://github.com/s234829/-02467_Project/blob/main/Figures/degree_dist.png)

Each of our network nodes has a degree. This is simply the amount of edges connected to it. In other words, how many other nodes are connected to it. This degree distribution can tell us a lot about the structural make up of the network. On the loglog plot above you see on the x-axis the degree k of a node, and on the y-axis the probability that a node has degree k. We have plotted a random network for comparison with same probability and node count as our real network.

It is immediately obvious that there is a heavy right tail on our real network - following a power law distribution. And this should come as no surprise given the previous distribution plots we showed you. This points towards a so called "scale-free" network which is common in natural networks. The implication of this are large hubs within the network - large connected components. This is also evident by simply observing the visualization. 

More concretely it is evident that a few movies are hyper popular, and dominate the network landscape. Whereas a large amount of movies are much more sparsely connected. 

## Clustering Coefficient

This type of phenomena has been given a name by network scientists; the "Small World Property". To get a better feel for this property we will look at each giant component of the random vs. the real graph. These giant components are large structures that emerge in networks where most of the nodes exist within it. Our real network has entered into the so called supercritical regime where such a component can readily form. 

We can compute the average shortest paths between nodes in these components, as well as the clustering coefficient (CC). The CC tells us about the likelihood that neighbouring nodes are also connected to each other. In other words, it tells us about how closely related large clusters of nodes are, not just immediate neighbours. Computing these figures we get that - when selecting two random nodes from this giant component we are on average just 5 handshakes away in both networks. But the CC tells a different story: just 0.0005 for the random network. 0.1794 for the real network. So, a substantial increase in 'togetherness' between nodes. 

All of this evidence simply suggests that the network structure closely mimics that of other naturally emerging networks making it a great candidate for further community analysis:

## Community Detection and Genre Assortativity

![](https://github.com/s234829/-02467_Project/blob/main/Figures/network_communities.png)
![](https://github.com/s234829/-02467_Project/blob/main/Figures/output%20(1).png)

Now we will delve into communities. Using these we will be able to figure out what kind of movies are actually grouped together in the review network. These patterns are not just interesting because they will help explain the bulk of the graph structure itself, but also because we will get direct access to the consumer patterns of Amazon users. Namely, how niche communities emerge with particular interests in specific genres or movie types. This is a powerful tool in future movie recommendation. If you happen to like a movie in a particular niche there will be an immediate return of options from likeminded individuals. Community analysis therefore provide strong basis for a targeted recommendation algorithm. 

Above you will find a visualization of the graph which each community colored in. Clear clusters emerge. A large amount of smaller 'islands' with isolated nodes also occupy the periphery. These are the clusters of movies with just a few connections between them but are otherwise not connected to the rest of the graph. We wont be looking into these in detail.

For each of our communities of interest, we have also calculated a genre assortativity score. The assortativity score will help quantify the degree to which movies within each community are reviewed alongside ones with the same genre. A higher score therefore, indicates stronger genre cohesion within a community. Communities with high assortativity will be those with particular niche interests which again, can help evaluate the most appropriate recommendations. 

After finding communities we have sorted for those with at least 100 nodes to get the following table:

| Community ID | Size   | Dominant Genre     | Genre Assortativity  |
|--------------|--------|--------------------|----------------------|
| 17           | 423    | Drama              | 0.50                 |
| 5            | 865    | Science Fiction    | 0.32                 |
| 1            | 1783   | Comedy             | 0.30                 |
| 13           | 1075   | Drama              | 0.23                 |
| 3            | 548    | Drama              | 0.22                 |
| 2            | 3404   | Action             | 0.21                 |
| 147          | 2380   | Action             | 0.15                 |
| 37           | 122    | Anime              | 0.16                 |
| 44           | 428    | Fitness            | 0.14                 |
| 8            | 2868   | Drama              | 0.14                 |
| 10           | 2032   | Drama              | 0.11                 |
| 9            | 2304   | Drama              | 0.05                 |
| 11           | 224    | Drama              | -0.05                |

In terms of assortativity the main outlier is community 17 which almost entirely consists of drama movies. Drama also makes up the bulk of our communities with 6 other mainly, drama communities being detected of considerable sizes - Drama communities 8,9,10 and 11 are also closely related in the graph structure. And generally the community detection reveals that the network is in spite of our efforts quite noisy. Not necessarily in a bad way, but noisy in the sense that the co-reviews are not always very neatly relegated to particular niches. Off course, one would neither expect regular consumers to only purchase and review particular content from one genre - it seems that the vast majority of our users have varied taste which is evident by generally a lower assortativity score. But there are still clear differentiators among the communities. Particularly, science fiction and comedy have a moderately strong score indicating focussed communities. It's also important to note that these numbers are somewhat skewed due to many (but not all) movies having multiple genres listed. The dominant genre therefore, is the most prevalent. Action/Adventure were genres that were highly prevalent in all communities though rarely the highest. 

We have picked out communities, 44, 37, 17, 5, 1 and 2 to get a closer look. In each plot the most popular movies within each community as judged by the amount of reviews it got, as well as its genre frequency is plotted:

![](https://github.com/s234829/-02467_Project/blob/main/Figures/comm44.png)

This is clearly a hyper focussed fitness/exercise community. It consists almost exclusively of training videos.

![](https://github.com/s234829/-02467_Project/blob/main/Figures/comm37.png)

37 is another niche community consisting of Anime. Although Anime has recently caught on in western culture they remain a small part of our reviewer network.

![](https://github.com/s234829/-02467_Project/blob/main/Figures/comm17.png)

This was the community with the highest assortativity score. Movies seem to not just be drama related but specifically about religious themes which makes it unique compared to the other drama related communities.

![](https://github.com/s234829/-02467_Project/blob/main/Figures/comm5.png)

Science Fiction remains a highly popular genre, where community 5 had the second highest assortativity score. Surprisingly a movie like The Little Mermaid is also present here indicating that this community has a cross-over with generally popular content, or perhaps more kids targeted content in general. The broad genre frequency supports this. 

![](https://github.com/s234829/-02467_Project/blob/main/Figures/comm1.png)

Comedy is spearheaded by the popular sitcom Friends. But seem to also be generally targeted to classic american movies and TV shows.

![](https://github.com/s234829/-02467_Project/blob/main/Figures/comm2.png)

Lastly, action is dominated by popular superhero movies as well as epics like the lord of the rings. Here we also see a popular movie Titanic, again indicating that communities are rarely hyper specific but overlaps generally with popular content - yet shifted in particular directions. 

Overall these plots are meant to give the reader an overview of each community. The movies were picked based on access to a proper image URL and movie title in the original dataset. Therefore the top picks are not necessarily representative of the absolute most popular movies in each community - since many of these lacked the important metadata. This should still give a clear and interesting insight into the inner workings of the co-reviews network. 

## Centrality Measures

The last thing we want to look at before delving into natural language are the most influential movies in the network. As we have demonstrated thus far, a few hyper popular movies dominate our landscape. Centrality measures can help us locate these most dominating nodes. We will use two measures, eigen centrality and closeness centrality. 

Eigen centrality tells us about nodes that are part of dense, highly connected groups. Crucially they are nodes whose neighbours are themselves influential. It will pick out highly influential movies even from niches or smaller communities. 

Closeness centrality measures nodes that are efficiently connected to a diverse number of locations within the entire graph. They are movies that are just popular/co-reviewed independent of communities or niches. The big hitters. We have taken the top 10 movies (with available titles) for each score:

| Rank | Movie Title                        | Eigenvector Score |
|------|------------------------------------|-------------------|
| 1    | Star Wars: The Complete Saga       | 0.1827            |
| 2    | The Christmas Card                 | 0.1496            |
| 3    | Star Wars: The Force Awakens       | 0.1476            |
| 4    | A Christmas Kiss                   | 0.1366            |
| 5    | Batman v Superman: Ultimate Edition| 0.1335            |
| 6    | The Christmas Ornament             | 0.1330            |
| 7    | Man of Steel                       | 0.1320            |
| 8    | A Very Merry Mix-Up                | 0.1312            |
| 9    | Star Trek Beyond                   | 0.1274            |
| 10   | Best Christmas Party Ever          | 0.1196            |

| Rank | Movie Title                                | Closeness Score |
|------|--------------------------------------------|-----------------|
| 1    | Star Wars: The Complete Saga               | 0.2286          |
| 2    | Star Wars: The Force Awakens               | 0.2240          |
| 3    | Downton Abbey: Season 4                    | 0.2204          |
| 4    | The Avengers: The Complete Emma Peel Set   | 0.2180          |
| 5    | The Twilight Zone: Complete Collection     | 0.2143          |
| 6    | Man of Steel                               | 0.2113          |
| 7    | Firefly: The Complete Series               | 0.2107          |
| 8    | Batman v Superman: Ultimate Edition        | 0.2107          |
| 9    | The Hobbit: Desolation of Smaug (SE)       | 0.2104          |
| 10   | John Carter                                | 0.2094          |

Firstly, and very unsurprisingly Star Wars dominate the charts. As does various marvel movies/other superhero flicks and the usual suspects like The Twilight Zone and Downtown Abbey. These simply are extremely popular movies that many people have reviewed. The interesting takeaway here, is that christmas movies are uniquely present in the eigen centrality. All of these are Christmas/Drama movies which makes sense given the preponderance of drama in our dataset. Christmas movies therefore are niche but at the intersection of drama/extreme popularity that pushes them to the top. 

In terms of applications to real world recommendation systems, centrality measures within communities and in the broad graph structure can help identify movies with broad appeal that will also serve as gateway drugs into more niche ecosystems. Using these you can therefore make a highly effective recommendation system with the ability to give the user explorative items that are known to be "safe" picks, that may also introduce them to a new community interest. 

Thus we have gone over extensive numerical and visual analysis of the graph structure and shown how it can be a highly effective tool as a content recommendation system for new users as their interests converge. 

# Natural Language Processing

please write something here :)






































