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

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/tf.png)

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

**_1)FV1: Data => NLP => TF==> Feature Vector_**

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TF values and next passed it to Random Forest algorithm. 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/naiveb21.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/naiveb22.png)

**_2)FV2: Data => NLP => TFIDF => Feature Vector_** 

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TFIDF values and next passed it to Random Forest algorithm. 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/naiveb11.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/naiveb12.png)

**_3)FV3: Data => TFIDF  => Feature Vector_** 

Given news dataset as the input and after that calculating TFIDF values and next passed it to Random Forest algorithm. 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/naivenlp1.png)

  **_3)Decision Tree_**

**_1)FV1: Data => NLP => TF==> Feature Vector_**

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TF values and next passed it to Decision Tree algorithm.

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/decisiont22.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/decisiont23.png)

**_2)FV2: Data => NLP => TFIDF => Feature Vector_**

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TFIDF values and next passed it to Decision Tree algorithm.

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/decisiont21.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/decisiont2.png)

**_3)FV3: Data => TFIDF  => Feature Vector_**

Given news dataset as the input and after that calculating TFIDF values and next passed it to Decision Tree algorithm.

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/decisionnlp.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/decisionnlp1.png)

**Report your insights on each of the task**

From the above screenshots, we can say that the accuracy is high when we perform NLP opeartions and TF calculations for the dataset for classification algorithm,but in the case of TFIDF the accuracy is low.

### **_2.Take home Question_**

**Enhance your question answering system (from lab 4) using the classification/clustering techniques with your datasets (questions and answers) by following steps in task(1).**

**a.Using two datasets**

**1)Your own data**

**2)Yahoo! Answer data**(The training datacontains 2,698 questions, already labeled with one of the following 7 categories. The test datacontains 1,874 questions that are unlabeled). Questions into one of the following 7 categories:**

**1)Business&Finance**

**2)Computers&Internet**

**3)Entertainment&Music**

**4)Family&Relationships**

**5)Education&Reference**

**6)Health**

**7)Science&Mathematics**

I have taken my dataset regarding the science in one folder and the yahoo data set for the science in another folder and performed the clustering and clasification algorithms.

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/lda.png)

**b.Report on the results on clustering your questions/answers datasets:  K-Means vs LDA**

**KMean output:**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/kmean.png)

**LDA output:**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/lda.png)

**c.Report on the results on the different Feature Vectors used in classification on your questions/answers datasets**

**_1)FV1: Data => NLP => TF==> Feature Vector_**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/nlp123.png)

**_2)FV2: Data => NLP => TFIDF => Feature Vector_** 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/tf.png)

**_3)FV3: Data => TFIDF  => Feature Vector_**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/yahoonnlp.png)

**d.Report on the results and comparative evaluation on the following Classification algorithms using different feature vectors (FV1, FV2, FV3)**

### Using Yahoo dataset

**1)Random Forest**

**_1)FV1: Data => NLP => TF==> Feature Vector_** 

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TF values and next passed it to Random Forest algorithm. 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/randomtf.png)

**_2)FV2: Data => NLP => TFIDF => Feature Vector_** 

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TFIDF values and next passed it to Random Forest algorithm.

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/randomforest.png)

**_3)FV3: Data => TFIDF  => Feature Vector_**

Given news dataset as the input and after that calculating TFIDF values and next passed it to Random Forest algorithm.

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/randomforest.png)

**2)Naïve Bayes** 

**_1)FV1: Data => NLP => TF==> Feature Vector_** 

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TF values and next passed it to Naive bayes algorithm. 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/yahoonaivetf.png)

**_2)FV2: Data => NLP => TFIDF => Feature Vector_** 

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TFIDF values and next passed it to Naive bayes algorithm.

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/yahoonaive.png)

**_3)FV3: Data => TFIDF  => Feature Vector_**

Given news dataset as the input and after that calculating TFIDF values and next passed it to Naive bayes algorithm.

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/yahoonaive.png)

**3)Decision Tree**

**_1)FV1: Data => NLP => TF==> Feature Vector_** 

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TF values and next passed it to Decision Tree algorithm. 

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/decisiontt2.png)

2)**_FV2: Data => NLP => TFIDF => Feature Vector_** 

Given news dataset as the input and performed NLP operations on the dataset and after that calculating TFIDF values and next passed it to Decision Tree algorithm.

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/decisiont3.png)

**_3)FV3: Data => TFIDF  => Feature Vector_**

Given news dataset as the input and after that calculating TFIDF values and next passed it to Decision Tree algorithm.

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/decisiont3.png)

### **Question and Answering**

**Question1**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/qa1.png)

**Answer1**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/qa12.png)

**Question2**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/qa21.png)

**Answer2**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/qa22.png)

**Question3**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/qa31.png)

**Answer3:**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab5/documentation/qa31.png)