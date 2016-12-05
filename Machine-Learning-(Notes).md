# Clustering 
What is clustering? 
unsupervised learning  do not have the label information or don't have ‘y’. 

what can this algorithm do?
It can help us group observations that are “similar” based on predefined criteria (e.g. similarity). 
(Tip: if you want to cluster the data w.r.t the columns in R, you should transpose the dataset first) 

## Hierarchical clustering (bottom-up clustering)
### Step 1: 
Determine the distance metrics 
(Single/ complete/ distance between centroids/ average linkage) 
```
haha
```
### Step 2: 
Determine the formula for distance measurement("euclidean", "maximum", "manhattan", "canberra", "binary" or "minkowski".)

Tips: We should normalize the data before implementing clustering. Otherwise, some large valued units will dominate the computed dissimilarity. [Reason]( http://stats.stackexchange.com/questions/30317/reason-to-normalize-in-euclidean-distance-measures-in-hierarchical-clustering)

### Step3: 
Implement the hierarchical clustering in R 

