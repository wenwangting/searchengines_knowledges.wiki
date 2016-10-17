
# Introduction to Information Retrieval
Some useful concepts and terminology
## 1. Inverted index
    For each term t, we must store a list of all documents that contain t.
    Identify each doc by a **docID**, a document serial number.
### 1.1 Postings lists
    [Processing Boolean query](http://nlp.stanford.edu/IR-book/html/htmledition/processing-boolean-queries-1.html#sec:postingsintersection "悬停显示")
Merge methods:
   *  1. Simple merge algorithm, walk through both posting lists.
   *  2. Sort by Intersecting (divide complex expression into substitute pieces), merge from the least term.


