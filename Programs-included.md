In this package, we have the following programs:

##### SUPERVISED OPF

* opf_split: This is a program to randomly split the dataset into training,
evaluation and test sets.

* opf_train: This is a program to execute the training phase considering the OPF proposed by [PapaIJIST09,PapaPR12].

* opf_learn: This is a program to execute the learning phase from classification errors in the evaluation set considering the OPF proposed by [PapaIJIST09,PapaPR12]. It substitutes <code>opf_train</code>.

* opf_classify: This is a program to execute the test phase by classifying the test set considering the OPF proposed by [PapaIJIST09,PapaPR12]. 

* opf_train: This is a program to execute the training phase considering the OPF proposed by [PapaISVC08].
	
* opf_knnclassify: This is a program to execute the test phase by classifying the test set considering the OPF proposed by [PapaISVC08]. 

* opf_accuracy: This is a program to compute the accuracy over training and/or test set.

##### UNSUPERVISED OPF

* opf_cluster: This is a program to compute clusters by OPF. It assigns a consecutive number starting from 1 to N for N clusters, when the training set is unlabeled. Otherwise, it propagates the true labels of the roots to the labels of the nodes in their respective trees in order to evaluate the quality of the clustering. The resulting classifier is written in classifier.opf.

##### COMMON (Auxiliary functions)

* opf_distance: This is a program to compute distance functions and store them into a precomputed distance file.

* opf_normalize: This is a program to normalise datasets.

* opf_info: This is a program that retrieves basic information about OPF files, such as the dataset size, number of labels and features.

* opf_fold: This program partitions the datasets in k folds.

* opf_merge: This program merges the folds, and it can be used together with <code>opf_fold</code> program.

---

##### opf_split Usage

Usage: <code>opf_split \<P1\> \<P2\> \<P3\> \<P4\> \<P5\></code>

P1: dataset in the OPF file format<br>
P2: percentage of the training set size [0,1]<br>
P3: percentage of the evaluation set size [0,1] \(leave 0 in the case of no learning\)<br>
P4: percentage of the test set size [0,1]<br>
P5: normalize features? 1 - Yes  0 - No<br>

The sum P2 + P3 + P4 must be 1.

The features are normalized with the following equation: 

N_i = (F_i - M_i)/S_i, 

where F_i, M_i and S_i are, respectively, the feature i, the average
of F_i and the standard deviation of F_i in the dataset.

The program splits the dataset into two new files, training.opf and
testing.opf, when P3 = 0, and it splits the dataset into three files,
training.opf, evaluating.opf and testing.opf, otherwise.