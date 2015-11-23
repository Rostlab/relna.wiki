Evaluation of Relation Extraction method
========================================

We performed extensive evaluation of relation extraction on the relna corpus. The evaluation strategy used is a 5-fold cross validation (currently, with no feature selection - so as to prevent any biasing of training data). The results are presented below. We report precision, recall and f-measure for each fold, followed by the average of all folds. We also check for both the edge level statistics and document level statistics. The edge level statistics are directly the output of the SVM. Document level statistics are more refined. At the document level, we only report the accuracy of the unique relations.

***

The baseline method used simply predicts any two entities that occur in the same sentence as a relation. Our machine learning methods attempt to improve on this naive implementation and hope to achieve more accuracy.

![Baseline Evaluation - Document Level Statistics](https://github.com/ashishbaghudana/thesis-ashish/blob/master/results/images/baseline_document.png)

***

We ran a naive SVM method without any undersampling or hyperparameter tuning as the first step in our evaluation. This SVM  method also use the default linear kernel. At the document level, we reach an average F-measure of about 59.8%.

![Baseline Evaluation - Document Level Statistics](https://github.com/ashishbaghudana/thesis-ashish/blob/master/results/images/naivesvm_edge.png)

![Baseline Evaluation - Document Level Statistics](https://github.com/ashishbaghudana/thesis-ashish/blob/master/results/images/naivesvm_document.png)

***

In this evaluation we used the SVM with Tree Kernels, which worked well for LocText corpus. For relna corpus however, tree kernels perform poorly as compared to the Naive SVM method, reaching an average F-measure of only 34.0%.

![Baseline Evaluation - Document Level Statistics](https://github.com/ashishbaghudana/thesis-ashish/blob/master/results/images/svmtree_edge.png)

![Baseline Evaluation - Document Level Statistics](https://github.com/ashishbaghudana/thesis-ashish/blob/master/results/images/svmtree_document.png)

***

One of the major drawbacks of the corpus is the inherent class imbalance. Relna corpus has a minority class to majority class ratio of about 0.28. We attempted corrections of the class imbalance via several methods including oversampling, undersampling and SMOTE. The lease computationally intensive and most efficient method was simple undersampling with a threshold of 0.4. This means that only 40% of the majority class members are included in the training data eventually. This 40% is selected using a pseudo-random number generator. This increased the average F-measure to 68.3%.

![Baseline Evaluation - Document Level Statistics](https://github.com/ashishbaghudana/thesis-ashish/blob/master/results/images/svmundersampling_edge.png)

![Baseline Evaluation - Document Level Statistics](https://github.com/ashishbaghudana/thesis-ashish/blob/master/results/images/svmundersampling_document.png)

***

We finally addressed the hyperparameter value (also called the c-value) for the SVM. This determines the trade-off between misclassification error and the hyperplane margin. For the relna corpus, we achieved our best performance by using a hyperparameter value of 0.5. The final average F-measure thus was at 69.3%.

![Baseline Evaluation - Document Level Statistics](https://github.com/ashishbaghudana/thesis-ashish/blob/master/results/images/svmundersamplehyperparameter_edge.png)

![Baseline Evaluation - Document Level Statistics](https://github.com/ashishbaghudana/thesis-ashish/blob/master/results/images/svmundersamplehyperparameter_document.png)

***