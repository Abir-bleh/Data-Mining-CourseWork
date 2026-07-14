This is an end-to-end data-mining study carried out across two datasets. The
Predict Students’ Dropout and Academic Success dataset (4,424 student records described
by 36 demographic, socio-economic and academic-performance features, labelled with
one of three outcomes: Dropout, Enrolled, or Graduate) is used for supervised classification and
unsupervised clustering. The Mushroom dataset (8,124 mushroom specimens described by 22
categorical morphological attributes plus an edibility label) is used for association rule mining.
After preprocessing (confirming zero missing values and zero duplicate rows, encoding the threeclass
target, and standardizing the 36 numeric features), four classifiers — Decision Tree, Random
Forest, Naive Bayes and Logistic Regression — were trained both before and after Principal
Component Analysis. On the full 36-feature space, Random Forest and Logistic Regression
tied for the lead at 76.84% accuracy (macro-F1 of 0.686 and 0.683 respectively). PCA needed
26 components to reach 95% of the variance — far more than the four components a purely
geometric dataset like Dry Bean would need, since the Student Dropout features span heterogeneous
demographic, economic and academic groups with weaker mutual correlation. After PCA,
the best model (Logistic Regression) reached only 74.12% accuracy, a noticeably larger drop
than a well-correlated feature set would show.
K-Means and Hierarchical (Agglomerative) clustering were applied with k = 3 to match the true
number of outcome classes. The results were modest: K-Means achieved a silhouette score of
0.223 and an Adjusted Rand Index (ARI) of only 0.152, while Hierarchical clustering achieved a
slightly better silhouette of 0.246 but an ARI of −0.008 — statistically no better than a random
partition. This is an important, honest finding: unlike datasets where clusters visibly mirror the
true classes, the Student Dropout outcome classes do not form geometrically separable groups
in standardized feature space, so unsupervised methods essentially fail to recover them even
though supervised classifiers (which exploit the labels directly) reach ∼77% accuracy.
On the Mushroom data, Apriori and FP-Growth each discovered 594 identical frequent itemsets
at a 35% minimum support, from which 1,169 association rules (confidence ≥ 0.95, lift
> 1) were extracted. Apriori completed in 0.31 s versus FP-Growth’s 13.84 s — Apriori was
over 40× faster on this small, dense transaction space. The strongest patterns (by lift, up to
2.41) center on nearly-universal morphological co-occurrences — bruises, gill-attachment,
ring-number/ring-type, gill-spacing and veil-color — rather than on odor, since no single
odor category individually reaches the 35% support threshold used here; a lower support
threshold would be needed to surface the odor-driven edibility rules that are often quoted for
this dataset.
