In this section we will explain how to save your custom datasets in elasticsearch databases and access through the elastic search browser interface.
## Previous knowledge about Elasticsearch
Elasticsearch is a distributed, RESTful search and analytics engine capable of solving a growing number of use cases. As the heart of the Elastic Stack, it centrally stores your data so you can discover the expected and uncover the unexpected. 
Before import your own data, there are certain elements inside elasticsearch architecture that you should know:
* What is an index in Elasticsearch?. Well, an index is some type of data organization mechanism, allowing the user to partition data a certain way. If we 
* What is a type in Elasticsearch?. A type in Elasticsearch represents a class of similar documents.

So if we exemplify all these concepts, imagine that your have a football tweet analysis scenario, _**MyFootballTweet**_ will be your index. Within this index, you have three diferent types, **_sentiments_** ,**_emotions_** and _**fake**_ analysis.

## Analyse and import your dataset to ElasticSearch
In this section we will explain how should be your dataset structure, how Luigi pipelines works and the workflow implemented depending on your data, how Senpy handle our data and returns the sentiment/emotion analysis, and finally how this data is saved in Elasticsearch and how to visualize it.

We mainly can distinguish two kinds of datasets, Tweets and other opinion resources like reviews, comments, news articles ...

### Tweet datasets
These datasets must have the following JSON structure. The **text**, **id** and **@timestamp** fields are mandatory, **user_location** is optional parameter:<br>
>     [
>        {"user_location":["Spain"],
>         "text":["Hello! This is the tweet that will be analyzed!"],
>         "id":1234567890,
>         "@timestamp":["2016-04-05T16:02:58.000Z"]
>        }
>     ]

