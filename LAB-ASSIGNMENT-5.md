# **CS5560 Knowledge Discovery Management**

### **Name: Sreelakshmi Nandanamudi**

### **Classid: 17**

### **1._In Class Question_**

**Write a simple spark program to conduct clustering and classification techniques with the datasets (questions and answers) as part of your question answering system.**

### **a.Dataset:Your own dataset**

I have used the dataset from the domain

### **b.Conduct  and compare K-Means vs LDA**

1. Both K-means and Latent Dirichlet Allocation (LDA) are unsupervised learning algorithms
2. The user needs to decide a priori the parameter K, respectively the number of clusters and the number of topics.
3. If both are applied to assign K topics to a set of N documents, the most evident difference is that K-means is going to partition the N documents in K disjoint clusters.
4. On the other hand, LDA assigns a document to a mixture of topics. Therefore each document is characterized by one or more topics. 
5. Hence, LDA can give more realistic results than k-means for topic assignment.

### **c.Conduct and compare Different Feature Vectors**
  
  **_1)FV1: Data => NLP => TF==> Feature Vector_**
  
  **_2)FV2: Data => NLP => TFIDF => Feature Vector_**
  
  **_3)FV3: Data => TFIDF  => Feature Vector_**

### **d.Conduct and compare the following Classification Algorithms using different feature vectors (FV1, FV2, FV3)**
  
  **_1)Random Forest_**
  
  **_2)Naïve Bayes_**
  
  **_3)Decision Tree_**

### **_2.Take home Question_**

**Enhance your question answering system (from lab 4) using the classification/clustering techniques with your datasets (questions and answers) by following steps in task(1).**

**a.Using two datasets**

**1)Your own data**

**2)Yahoo! Answer data**