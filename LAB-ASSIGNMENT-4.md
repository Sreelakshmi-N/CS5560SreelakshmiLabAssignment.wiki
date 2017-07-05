# **CS5560 Knowledge Discovery Management**

### Name: Sreelakshmi Nandanamudi

### Classid: 17


**Triplet  Extraction**
  
   *  **OpenieCoreNLP :** It refers to the extraction  of structured  relation triples  from plain  text.

      **Sentence:**

        Barack Obama was born in Hawaii

      **Triple:**

       (Barack Obama; was born in; Hawaii) corresponding to the open domain relation "was born in".
   
   *  **ConceptNet:**  Concept Extraction using ConceptNet5. REST API used  to retrieve the concepts or relationships. 
 Online  service  provides  list of possible  relations.

 **WordNet:**  WordNet  is a large lexical database  of English.  Nouns, verbs, adjectives  and adverbs are grouped  into sets of cognitive synonyms (synsets),  each expressing  a distinct  concept.

**LDA :**  Latent Dirichlet allocation (LDA) is a generative  statistical  model that allows sets  of observations to be explained  by unobserved  groups  that explain  why some parts of the data are similar. 

   * MLLibImplementation of LDA


### 1. In Class Question

### Write a simple spark program to read a dataset and do the following tasks

**a.Extract Triplets using OpenIE**

**b.Extract Semantic Meaning using ConceptNet**

**c.Extract Synonyms using WordNet**

**d.Group the Data into LDA in below given pipeline and compare results**

**i.Data=>LDA**

**ii.Data=> NLP =>LDA**

**iii.Data=>NLP=>StopWord=>LDA**

**iv.Data=>NLP=>StopWord=>TFIDF=>LDA**

### 2.Take home Question

**Create a simple question answering system as an extension of the dataset and tasks done in (1).**

**Continuation from Tutorial 3.**

      a.Use OpenIE for triplet extraction
 
      b.Use ConceptNet to enhance the semantic meaning of entities
      
      c.Use WordNet and LDA to enhance the answers and reformulate or group questions

**Question Answering system should be able to enrich the questions and answers based OpenIE, WordNet and LDA approaches. Use the diagram to guide you.**

### **d.Use the Question Type**

(https://en.wikipedia.org/wiki/Interrogative_word).Suggestions are When, Who, What. Also try your questions with Google Search engine (https://google.com) or the Yahoo AnswerDemo (https://answers.yahoo.com/). See additional details based Tutorial 4PPT

### **e.Q&A System**