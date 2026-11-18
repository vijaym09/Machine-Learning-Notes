# Machine Learning 
## What is ML ?
ML is a field of Computer Science that uses Statistical techniques to give computer systems the abillity to "learn" with data, without being explicitly programmed(For every scenerios you just write a code) but ML is not do that 

### Machine Learning is used in-
1. Email Spam classifier(Create patterns based on prev. data) 
2. Identified a Dog(With the using native development we cannot recognize dog, bcz we have muultiple breed of dog ) 
3. Data Minining(ML is most important for Data Mining)

## AI vs ML vs DL  
The big thing is AI then, Ml is a subset of AI, & DL is a subset of ML 

```mermaid
graph TD
    A[Artificial Intelligence] --> B[Machine Learning]
    B --> C[Deep Learning]
```

### AI 
 In starting phase it works on pattern recognition(Symbolic AI), like it grab all the knowledge of chess by the experts and then make a bot for the chess board 

### DL 
 DL is same as ML nothing changed but the algorithm that we used in DL is kind of different, basically this algo. is inspired by the Biology(Neurons(Perceptron)) 

### Why is so hype of Deep Learning ? 
BCZ some task that cannot perform effeciently, DL can do 

**Types of Machine Learning**
1. Supervised Learning
- Regression
Before regression let's talk about Data -> Two types of data 
  - Numerical : Age, Weight, cgpa, iq
  - Categorical : Nationality, gender
  So if your o/p is Numerical then called Regression & If your o/p is categorical then it's called classification
- Classfication : Output is categorical then it is called classificaton

2. Unsupervised Learning: It doesn't gives o/p.  It only takes input and based on input it perform 4 tasks 
- Clustering: It divides the data into small small groups, infact it can also divides a highly amount of data into labeled data or clusters  

- Dimensnality Reduction: It works on PCA algorithm and basically it extracts features 
eg- You are creating an algorithm for house price prediction based on no. of rooms and no. of washrooms so "Dimensnality" extracts its's features and convert it into only squarefeet 
Dimensnality Reduction is also works on "Visualization" let's suppose we have data in 100 dimensions but we only have 3 dimensions for plot so in this  condition, dimensnality reduction can reduce the dimensions and make it into 2 or 3 dimensions  

eg- The MNIST database (Modified National Institute of Standards and Technology database) is a classic benchmark dataset of 70,000 grayscale handwritten digit images (0 through 9).
- Anomly Detection : Detects Outliers and remove it from system 
- AssociationRule Based Learning
eg- Beer and Diapers: The Impossible Correlation

3. Semisupervised Learning
eg-  Let's take an example of google photos in the google photos, It automatically identify that one image is related to different-different images then it will be created a kind of groups 

4. Reinforcement Learning : In this we don't have i/p and o/p it learns from scracth just like human 
It works on reward based just like a dog, if the dog is barking then we were punishing & if the dog is not barking we were giving choclates and gives reward


# Batch Machine Learning 

## Batch/Offline ML 
You take up your entire data and trained on your ML Model on offline system and once your model is trained then you deployed on server 

## The Problem with Batch Learning 
You have to retrain your model again and again and put it on server as well 

### Disadvantages of Machine Learning
1. Lots of data
2. Hardware Limitation
3. Availability 

# Online Machine Learning
In this concept once a model is deployed to the server after the deployment we can also train it dynamically by new data 

## When to use Online Machine Learning 
1. Where is a concept drift
2. Cost Effective 
3. Faster Solution 