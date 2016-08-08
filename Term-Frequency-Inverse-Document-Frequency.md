Tf-idf or Term Frequency - Inverse Document Frequency is a technique used for data mining of text in a collection of documents. The technique can be used to assign a score to each document in the collection that you're sorting. A higher score means the document is more relevant to the given query. Think searching for a document using Spotlight Search in MacOS. 

### How Is It Calculated?

Tf-idf can be broken down into two parts: term frequency and inverse document frequency.  

* Term frequency counts how many times your specified query appears in the document.  
`TF = (number of times your query appears in a document) / (number of words in the document)`

* Inverse document frequency takes into account how rare the given query is. Another way to think of it is how common is the word in your given collection.  
`IDF = log[(Number of Documents)/(Number of Documents Containing Your Desired Word)]`
For example, the word "a" or "of" will have a very low idf; whereas, the words "octopus" of "encyclopedia" will have a high idf. 

To calculate the tf-idf for each document, you merely multiply the tf and idf.  
`tf-idf = (tf)(idf)`



