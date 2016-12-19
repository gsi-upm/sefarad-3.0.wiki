In this section we will explain how to save your custom datasets in elasticsearch databases and access through the elastic search browser interface.
## Previous knowledge about Elasticsearch
Elasticsearch is a distributed, RESTful search and analytics engine capable of solving a growing number of use cases. As the heart of the Elastic Stack, it centrally stores your data so you can discover the expected and uncover the unexpected. 
Before import your own data, there are certain elements inside elasticsearch architecture that you should know:
* What is an index in Elasticsearch?. Well, an index is some type of data organization mechanism, allowing the user to partition data a certain way. If we 
* What is a type in Elasticsearch?. A type in Elasticsearch represents a class of similar documents.

So if we examplify these concepts, imagine that your have a football tweet analysis scenario, _**MyFootballTweet**_ will be your index. Within this index, you have three diferent types, **_sentiments_** ,**_emotions_** and _**fake**_ analysis.

 
