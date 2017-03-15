The LibOPF package contains a directory **LibOPF/examples**, in which
you can find some scripts. To run a simple example, type:

* This command will split the cone-torus dataset into a training set with 40% of the samples (training.dat) and a test set (testing.dat) with 60% of the samples:

   * <code>bin/opf_split data/cone-torus.dat 0.4 0 0.6 0</code>

* This command will execute the training phase and generates an output file named classifier.opf, which represents the OPF classifier:

    * <code>bin/opf_train training.dat</code>

* This command will execute the test phase using classifier.opf:

    * <code>bin/opf_classify testing.dat</code>

* This command will compute the accuracy over the test set:

    * <code>bin/opf_accuracy testing.dat testing.dat.out</code>

You can also execute the following scripts inside the directory
LibOPF/examples:

**example1.sh:**
	
	A script to train and test the classifier without the learning
	procedure.

**example2.sh:**

	A script to learn and test the classifier.

**example3.sh:**

	A script to train and test the classifier without the learning
	procedure and with precomputed distances.

**example4.sh:**

	A script to learn and test the classifier with precomputed distances.

**example5.sh:**

	A script to run the unsupervised OPF.