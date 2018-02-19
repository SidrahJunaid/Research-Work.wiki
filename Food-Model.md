The tweets are collected by using Twitter Streaming API. The tweets are collected for 5 days duration.
The tweets are collected by providing Food keywords.

 

Tweets then pushed into food model where we identified the inclination of tweets toward healthy or unhealthy and mixed food by finding out score and by calculating compound 

In food model, we assigned 1 to healthy food and 0 to unhealthy food.(Food Lexicon) .Food Lexicon is based on the findings of USDA Food API

Here if Healthy keyword appears so count it as 1 and if unhealthy word appears to count as -1 

The compound is calculated by 
∑(No of Healthy keywords in Tweet)+∑(No of Healthy keywords in Tweet)/∑(No of Healthy keywords in Tweet)−∑(No of Healthy keywords in Tweet)


Then for sentiment analysis of tweets VADER is used (Valence Aware Dictionary and sEntiment Reasoner) is a lexicon and rule-based sentiment analysis tool that is specifically attuned to sentiments expressed in social media. It is fully open-sourced under the [MIT License]  

The VADER sentiment lexicon is sensitive both the polarity and the intensity of sentiments expressed in social media contexts and is also generally applicable to sentiment analysis in other domains 

sentiment expression in microblogs, including: 

a full list of Western-style emoticons, for example, :-) denotes a smiley face and generally indicates positive sentiment 

sentiment-related acronyms and initialisms (e.g., LOL and WTF are both examples of sentiment-laden initialisms) 

commonly used slang with sentiment value (e.g., Nah, meh and giggly). 

For the food tweet dataset, we are taking compound value less than 0 to negative sentiment and 0 and greater than 0 as positive sentiment 

# Word2Vec:
Word2vec is a particularly computationally-efficient predictive model for learning word embeddings from raw text. It is applied in order to find more food words in order to increase the lexicon.

# LDA:
Lda is also applied to find out the topics

![](https://github.com/SidrahJunaid/Research-Work/blob/master/LDAVis.PNG)

Reference:
Hutto, C.J. & Gilbert, E.E. (2014). VADER: A Parsimonious Rule-based Model for Sentiment Analysis of Social Media Text. Eighth International Conference on Weblogs and Social Media (ICWSM-14). Ann Arbor, MI, June 2014.

https://github.com/bmabey/pyLDAvis