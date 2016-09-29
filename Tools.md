The LibOPF package contains a directory **LibOPF/tools**, in which you
can find some useful tools. At this moment, we have available: 

* **runOPF.sh:** a script that executes the supervised OPF several times
(defined by the user) and outputs the mean accuracy and the mean
training and test execution times (seconds), with their respectively
standard deviations.

* **runLearning.sh:** a script that executes the supervised OPF with and without learning several times (defined by the user) and outputs the mean accuracy and the mean training and test execution times (seconds), with their respectively standard deviations. This script allow you to compare the OPF performance with and without learning algorithm.

* **txt2opf:** a program to convert OPF files written in ASCII format to binary format.

* **opf2txt:** a program to convert OPF files written in binary format to ASCII format.

* **opf_check:** a program to check whether a file is in the OPF required format.

* **statistics:** a program that computes basic information such as mean average and standard deviation. The user can output the accuracies in a TEXT file and then use 'statistics' to compute the mean accuracy and standard deviation of the results.

* **opf2svm:** a program to convert binary OPF files to LibSVM format.

* **svm2opf:** a program to convert LibSVM files to binary OPF format.

* **kmeans:** a program to find cluster centroids by kmeans clustering.

---

##### runOPF.sh Usage

Usage: <code>run_sh \<P1\> \<P2\> \<P3\> \<P4\> \<P5\></code>

P1: dataset file name<br>
P2: percentage for the training set size [0,1]<br>
P3: percentage for the test set size [0,1]<br>
P4: normalize features? 1 - Yes  0 - No<br>
P5: running times<br>

##### runLearning.sh Usage

Usage: <code>run_sh \<P1\> \<P2\> \<P3\> \<P4\> \<P5\> \<P6\></code>

P1: dataset file name<br>
P2: percentage for the training set size [0,1]<br>
P3: percentage for the evaluating set size [0,1]<br>
P4: percentage for the test set size [0,1]<br>
P5: normalize features? 1 - Yes  0 - No<br>
P6: running times<br>

##### txt2opf Usage 

Usage: <code>txt2opf \<P1\> \<P2\></code>

P1: input OPF file name in the ASCII format<br>
P2: output OPF file name in the binary format<br>

##### opf2txt Usage 

Usage: <code>opf2txt \<P1\> \<P2\></code>

P1: input OPF file name in the binary format<br>
P2: output OPF file name in the ASCII format<br>


##### opf_check Usage 

Usage: <code>opf_check \<P1\></code>

P1: input OPF file name in the ASCII format<br>

Notice the input to opf_check is a txt file.

##### statistics Usage 

Usage: <code>statistics \<P1\> \<P2\> \<P3\></code>

P1: file name<br>
P2: running times<br>
P3: message (the user may need to output some message in the screen)<br>

Therefore, a recommended pipeline to create and to check the correctness of your OPF file can performed as follows:

(1) create your txt file in the LibOPF required format;<br>
(2) use <code>tools/opf_check</code> to check if it is in the proper format; and<br>
(3) if your file format has passed through <code>opf_check</code> requirements, use <code>tools/txt2opf</code> to convert your txt file to a binary version to be used in LibOPF.

##### opf2svm Usage

Usage: <code>opf2svm \<P1\> \<P2\></code>

P1: input binary OPF file name<br>
P2: output LibSVM file name<br>

##### svm2opf Usage 

Usage: <code>svm2opf \<P1\> \<P2\></code>

P1: input LibSVM file name<br>
P2: output binary OPF file name<br>

##### kmeans Usage 

Usage: <code>kmeans \<P1\> \<P2\> \<P3\></code>

P1: input LibOPF file name<br>
P2: number of clusters (k)<br>
P3: output file name that will contain clusters centroids values<br>