# **CS5560 Knowledge Discovery Management**

### **Name: Sreelakshmi Nandanamudi**

### **Classid: 17**

### **1._In Class Question_**

**Write a simple spark program to conduct clustering and classification techniques with the datasets (questions and answers) as part of your question answering system.**

### **a.Dataset:Your own dataset**

I have used the dataset from the News domain

### **b.Conduct  and compare K-Means vs LDA**

1. Both K-means and Latent Dirichlet Allocation (LDA) are unsupervised learning algorithms
2. The user needs to decide a priori the parameter K, respectively the number of clusters and the number of topics.
3. If both are applied to assign K topics to a set of N documents, the most evident difference is that K-means is going to partition the N documents in K disjoint clusters.
4. On the other hand, LDA assigns a document to a mixture of topics. Therefore each document is characterized by one or more topics. 
5. Hence, LDA can give more realistic results than k-means for topic assignment.
6. The training time for the kmeans algorithm is pretty less than lda while as the processing time is more when compared to lda.

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/kmean1.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/kmean2.png)

Given news dataset as the input and passed it to LDA algorithm

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/ldatut5.png)

### **c.Conduct and compare Different Feature Vectors**
  
  **_1)FV1: Data => NLP => TF==> Feature Vector_**
  
Given news dataset as the input and performed NLP operations on the dataset and after that calculating TF values and next passed it to Naive bayes algorithm. 



  **_2)FV2: Data => NLP => TFIDF => Feature Vector_**

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TFIDF values and next passed it to Naive bayes algorithm. 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/nlptfidf.png)

  **_3)FV3: Data => TFIDF  => Feature Vector_**

Given news dataset as the input and after that calculating TFIDF values and next passed it to Naive bayes algorithm. 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/nonlp.png)

### **d.Conduct and compare the following Classification Algorithms using different feature vectors (FV1, FV2, FV3)**
  
  **_1)Random Forest_**

**_1)FV1: Data => NLP => TF==> Feature Vector_**

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TF values and next passed it to Random Forest algorithm. 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/randomf21.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/randomf22.png)

**_2)FV2: Data => NLP => TFIDF => Feature Vector_** 

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TFIDF values and next passed it to Random Forest algorithm. 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/randomf1.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/randomf12.png)

**_3)FV3: Data => TFIDF  => Feature Vector_**

Given news dataset as the input and after that calculating TFIDF values and next passed it to Random Forest algorithm. 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/randomnlp.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/randomnlp1.png)

  **_2)Naïve Bayes_**

1)FV1: Data => NLP => TF==> Feature Vector

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TF values and next passed it to Random Forest algorithm. 



2)FV2: Data => NLP => TFIDF => Feature Vector 

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TFIDF values and next passed it to Random Forest algorithm. 

3)FV3: Data => TFIDF  => Feature Vector  

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TFIDF values and next passed it to Random Forest algorithm. 

  **_3)Decision Tree_**

1)FV1: Data => NLP => TF==> Feature Vector 



2)FV2: Data => NLP => TFIDF => Feature Vector



3)FV3: Data => TFIDF  => Feature Vector

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/decisionnlp.png)

### **_2.Take home Question_**

**Enhance your question answering system (from lab 4) using the classification/clustering techniques with your datasets (questions and answers) by following steps in task(1).**

**a.Using two datasets**

**1)Your own data**

**2)Yahoo! Answer data**