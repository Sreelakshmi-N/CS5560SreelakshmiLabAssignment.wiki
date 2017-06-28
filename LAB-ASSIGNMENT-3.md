# CS5560 Knowledge Discovery Management

### Name: Sreelakshmi Nandanamudi
### Classid: 17

### In Class Question

Generate theoutput (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.

### Input: 

Doc#1: The dog saw John in the park

Doc#2: The little bear saw the fine fat trout in the rocky brook.

Doc#3: The dog started chasing John.

Doc#4: The little bear caught a fish in the rocky brook.

### Tasks:

**a.Find out the top TF-IDF words for the above input.**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/img9.jpg)

**b.Find out the top TF-IDF words for the lemmatized input**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/img13.jpg)

**c.Find out the top TF-IDF words for the n-gram based input.**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/img16.jpg)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/img19.jpg)

### Draw Map-Reduce Diagram for the TF-IDF and W2V (similar to Lab2)

### 2.In Class Question

### Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words

**a.Try without NLP**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/tf-idf1.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/tfidf5.png)

**b.Try with Lemmatization**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/tf-idf2.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/tf-idf5.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/tf-idf3.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/tfidf5.png)


**c.Try with NGrams**

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/ngram1.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/ngram3.png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/ngram4.png)

**Compare the results from (a) , (b) and (c)**

# Take home Question

### Create a simple question answering system as an extension of the dataset and tasks done in (2).Continuation from Tutorial 2.

### Question Answering system should be able to enrich the questions and answers based TF-IDF, W2V and N-Gram approaches. Use the diagram to guide you.

**a.Use the Question Type**

**b.Q&A System**


I have taken the output of the text after performing the NLP operations and used that for the question and answering part.

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/Screenshot%20(359).png)

![](https://github.com/Sreelakshmi-N/CS5560SreelakshmiLabAssignment/blob/master/Lab3/Documentation/Screenshot%20(360).png)