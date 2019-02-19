# **ICP - 4**

## **Team Members :**

### Member 1 :  Naga Bindu Madamanchi (21)
### Member 2 :  Rishitha Chowdary Bobba (3)

## **Instructor :**  Saria Goudarzvand 

## **Task-1** : To Implement Naïve Bayes method using scikit-learn library. Use iris dataset available in https://umkc.box.com/s/pm3cebmhxpnczi6h87k2lwwiwdvtxyk8. Use cross validation to create training and testing partEvaluate the model on testing part

### **Approach Followed:**
As Given, first we have loaded the iris data set from given path, https://umkc.box.com/s/pm3cebmhxpnczi6h87k2lwwiwdvtxyk8. (iris.csv)
After Loading the data set, we are extracting the samples and feactures of the dataset.
Then, we have divided the total datasets into training dataset and test dataset(40% of data set astest data) . 
We will be fitting the training data on a model, crossvalidating the same on testdata set, calculating the accuracy and performance of a model. Based on accuracy, will improve the model.
Later, we are defining the model(Gaussian Naive Bayes)
Lastly, we are fitting this modelto the testdata inorder to know the accuracy of the model.

### **Source Code:**

![](https://github.com/BinduMadamanchi/Python/blob/master/ICP%204/ICP4/Documentation/Q1%20Code.JPG?raw=true)

### **Output :**

![](https://github.com/BinduMadamanchi/Python/blob/master/ICP%204/ICP4/Documentation/Q1%20Output.JPG?raw=true)

## **Task-2** : To Implement  linear SVM method using scikit library. Use the same dataset above Which algorithm you got better accuracy? Can you justify why?

### **Approach Followed:**
As Given, first we have loaded the iris data set from given path, https://umkc.box.com/s/pm3cebmhxpnczi6h87k2lwwiwdvtxyk8. (iris.csv)
After Loading the data set, we are extracting the samples and feactures of the dataset.
Then, we have divided the total datasets into training dataset and test dataset(40% of data set as test data) . 
We will be fitting the training data on a model, crossvalidating the same on testdata set, calculating the accuracy and performance of a model. Based on accuracy, will improve the model.
Later, we are defining the model(Linear SVM)
Lastly, we are fitting this model to the testdata in order to know the accuracy of the model.

### Note: By looking after the results of NaiveBayes and Linear SVM, the accuracy of both the models are almost same.

### **Source Code:**

![](https://github.com/BinduMadamanchi/Python/blob/master/ICP%204/ICP4/Documentation/q2%20code.PNG?raw=true)

### **Output :**

![](https://github.com/BinduMadamanchi/Python/blob/master/ICP%204/ICP4/Documentation/q2%20output.PNG?raw=true)

## **Task-3** : To use the SVM with RBF kernel on the same dataset. How the result changed?

### **Approach Followed:**
As Given, first we have loaded the iris data set from given path, https://umkc.box.com/s/pm3cebmhxpnczi6h87k2lwwiwdvtxyk8. (iris.csv)
After Loading the data set, we are extracting the samples and feactures of the dataset.
Then, we have divided the total datasets into training dataset and test dataset(40% of data set as test data) . 
We will be fitting the training data on a model, crossvalidating the same on testdata set, calculating the accuracy and performance of a model. Based on accuracy, will improve the model.
Later, we are defining the model(RBF Kernel)
Lastly, we are fitting this model to the testdata in order to know the accuracy of the model.

### Note: From our observation, we can see that the accuracy of Linear SVM is more than RBF Kernel.

### **Source Code:**

![](https://github.com/BinduMadamanchi/Python/blob/master/ICP%204/ICP4/Documentation/q3%20code.PNG?raw=true)

### **Output :**

![](https://github.com/BinduMadamanchi/Python/blob/master/ICP%204/ICP4/Documentation/q3%20output.PNG?raw=true)



