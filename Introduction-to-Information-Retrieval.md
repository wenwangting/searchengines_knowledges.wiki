
# Introduction to Information Retrieval
Some useful concepts and terminology
## 1. Inverted index
    For each term t, we must store a list of all documents that contain t.
    Identify each doc by a **docID**, a document serial number.
### 1.1 Postings lists
* [Processing Boolean query](http://nlp.stanford.edu/IR-book/html/htmledition/processing-boolean-queries-1.html#sec:postingsintersection "悬停显示")

Merge methods:
   *  Simple merge algorithm, walk through both posting lists.
   *  Sort by Intersecting (divide complex expression into substitute pieces), merge from the least term.

### 1.2 Faster postings list intersection via skip pointers

* [Faster postings list intersection via skip pointers](http://nlp.stanford.edu/IR-book/html/htmledition/faster-postings-list-intersection-via-skip-pointers-1.html)

Skip pointers are effectively shortcuts that allow us to avoid processing parts of the postings list that will not figure in the search results. There are 2 crucial problems:
   *  where to place skip pointers.
   *  how to do efficient merging using skip pointers. 
Solution:
   *  For when to skip: the postings intersection can use a skip pointer when the end point is still less than the item on the other list; note that the presence of skip pointers only helps for AND queries, not for OR queries.
   *  For where to place the skip pointer: this is a tradeoff, more comparison and skips or less comparison cost with less skips.

A simple heuristic for placing skips, is that for a postings list of length P, using squareRoot(P) evenly-spaced skip pointers.
