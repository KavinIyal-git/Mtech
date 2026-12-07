# Mtech
Imbalance dataset project 
# Classifying Medium-Level Imbalanced Dataset by Data-Level Modifications and Machine Learning Algorithms

**Author:** Kavin Iyal K

**ID:** 2022MT13059

**Discipline:** Software Systems

**Organization:** BT Groups, Bengaluru

**Institution:** Birla Institute of Technology & Science, Pilani

**Date:** December 2024

------------------------------------------------------------------------

```{=html}
<!-- Original PDF page 1 -->
```
(Specimen of Cover)

(Appendix -A)

A REPORT

ON

CLASSIFYING MEDIUM LEVEL IMBALANCED DATASET BY DATA

LEVEL MODIFICATIONS AND MACHINE LEARNING ALGORITHMS

BY

Name of the KAVIN IYAL K ID.No. : 2022MT13059

Student

AT

BT Groups, Bengaluru

BIRLA INSTITUTE OF TECHNOLOGY & SCIENCE, PILANI

(December 2024)

```{=html}
<!-- Original PDF page 2 -->
```
(Specimen of Title Page) (Appendix-B)

A REPORT

ON

CLASSIFYING MEDIUM LEVEL IMBALANCED DATASET BY DATA

LEVEL MODIFICATIONS AND MACHINE LEARNING ALGORITHMS

BY

Name of the: KAVIN IYAL K ID.No. : 2022MT1305 Discipline: Software
Systems

Student

Prepared in partial fulfilment of the

WILP Dissertation/Project/Project Work Course

AT

BT Groups, Bengaluru

BIRLA INSTITUTE OF TECHNOLOGY & SCIENCE, PILANI

(December 2024)

```{=html}
<!-- Original PDF page 3 -->
```
ACKNOWLEDGMENTS

I would like to express my heartfelt gratitude to the Head of the
Organization for providing the

opportunity to work on this project and for their unwavering support
throughout my academic

journey.

I am immensely grateful to my supervisor, Pritish Porwal, whose
guidance, expertise, and

constructive feedback were invaluable to the successful completion of
this report. His

encouragement and continuous support inspired me to strive for
excellence.

I would like to extend my sincere thanks to the additional examiner,
Prayag Tirtha Roy

Chowdhury, for his valuable insights and contributions that enriched my
work and provided a

broader perspective.

I am indebted to my faculty mentor, Ankur Pachauri, for his constant
support and advice, which

significantly helped me navigate the challenges of this project.

My deepest appreciation goes to my family. To my father,
Kathirvalavakumar T, and my

mother, Meena Rani S M, their encouragement and unconditional love have
been my guiding

light. Lastly, I would like to thank my brother, Yazhisaikumar K, for
his unwavering support

and motivation throughout this journey.

Thank you all for being an integral part of my accomplishments.

```{=html}
<!-- Original PDF page 4 -->
```
(Specimen of Abstract Sheet)

(Appendix-C)

BIRLA INSTITUTE OF TECHNOLOGY AND SCIENCE

PILANI (RAJASTHAN)

WILP Division

Organization: ......BT Groups....... Location:
..............Bangalore.......................

Duration ...............6 months...............

Date of Start...............27-7-2024..................

Date of Submission
........................15-12-2024.................................

Title of the Project: Classifying medium level Imbalanced dataset by
medium level

modifications and Machine Learning Algorithms.

ID No./Name of the student: 2022MT13059 / KAVIN IYAL K

Name (s) and

Designation (s) of

your Supervisor and Additional Examiner: Pritish Porwal P (Design
Engineer Professional)

and Prayag Tirtha Roy Chowdhury (Data Engineering Specialist)

Name of the

Faculty mentor: - ANKUR PACHAURI

Key Words: Modified Leader Algorithm, SMOTE, Modified KNN, Imbalanced

Dataset,Clasification

Project Areas: Machine Learning

```{=html}
<!-- Original PDF page 5 -->
```
Abstract:

Every system is represented by its characteristics. Based on the
characteristics the system is

classified into different categories. There are some systems with
imbalanced datasets. Because

of this imbalanced nature, classification lead to give biased results on
its output category. To

avoid this problem, researchers have proposed different methods and
different algorithms, to

solve this issue. Leader algorithm with its various modifications play
an important role to

decrease number of patterns in the majority class of the dataset.
Similarly, researchers have

proposed SMOTE Algorithms with different versions increase the number of
patterns in the

minority class of the dataset. After the imbalanced dataset becomes
balanced one, efficient

classification needs opt algorithm for doing that. In the classification
field, the K-Nearest

Neighbor Algorithm is very popular in giving accurate classification.
But because of its vast

execution consumption time, it loses its grade. To make use of its
efficiency researchers have

developed different modified KNN Algorithm with better execution time.
In this proposed

work, it has been proposed to introduce new modification on the existing
leader algorithm for

under-sampling the majority class dataset. The popular SMOTE Algorithm
is decided to use

for over-sampling the minority class dataset. After making the dataset
into a balanced one, the

proposed work is going to use new modified KNN Algorithm for doing
classification. It has

been decided to use datasets with the imbalance ratio ranges between 15
-- 130, from the keel

repository (KEEL: A software tool to assess evolutionary algorithms for
Data Mining problems

(regression, classification, clustering, pattern mining and so on)
(ugr.es)

Signature of Student

Signature of your Supervisor

Date:- 15-12-2024

Date:- 15-12-2024

```{=html}
<!-- Original PDF page 6 -->
```
TABLE OF CONTENT

1.  INTRODUCTION
    .........................................................................................................
    1

2.  MODIFIED LEADER ALGORITHM
    .........................................................................
    2

3.  MODIFIED KNN ALGORITHM
    .................................................................................
    3

4.  PROCEDURE
    ................................................................................................................
    4

4.1. METHODS
EXPERIMENTED......................................................4

i.  METHOD
    I.....................................................................4

ii. METHOD
    II....................................................................5

iii. METHOD
     III...................................................................5

iv. METHOD
    IV...................................................................5

4.2. PROPOSED
METHOD...............................................................6

5.  EXPERIMENTS
    ..................................................................................................................
    7

5.1 ABALONE 9_18
...............................................................................................
7

5.2 ABALONE 19
...................................................................................................
8

5.3 GLASS 2
..........................................................................................................
10

5.4 YEAST 4
..........................................................................................................
11

6.  CONCLUTION.............................................................................................................
    13

7.  REFERENCES
    .............................................................................................................
    14

8.  GLOSSARY
    .................................................................................................................
    15

```{=html}
<!-- Original PDF page 7 -->
```
1.  INTRODUCTION

Data plays an important role in solving problems. It must talk about and
specify about full

dimension of the problem in terms of its characteristics and features.
There are some fields

where problems are with insufficient data describing its
characteristics. Because of the

insufficiency, corresponding problems could not be solved accurately
even by machine

learning algorithms. This mostly occurs in classification problems.
Models which are built on

top of this data can be biased models. Biased models don't give proper
classification, and its

efficiency would be so less that it can be of no use. Now-a-days Machine
Learning is dominant

in solving problems of the real world. Even though there are so many
Machine Learning

Algorithms have been evolved to solve the problems precisely, still
there is an area called

imbalanced data, which needs new machine learning algorithms to solve it
precisely and

accurately. Researchers are trying to solve this imbalanced type of
problems.

Classifier improves its performance when the data used for
classification exhibit perfect

characteristics of the whole dataset. Based on the Literature review it
has been understood that

the under-sampling technique helps in getting better accuracy of
classification.

Rani and Rohil have said that a leader algorithm is an incremental
clustering algorithm, in

which each leader represents a cluster which has been formed by a
suitable threshold. The

limitations of K-Means are that it is sensitive to outliers. This has
been overcome by Nayini et

al., (2017) by using incremental clustering algorithm for cluster
formation which makes the

clusters formed by similarity and threshold measure. In Kumar et al.,
(2014) work they have

used Correlation-based Feature Selection to remove the weak and noisy
instances from clusters

formed by the K-Means Algorithm. By doing so, the samples from both the
majority and

minority becomes balanced. The method suggested by Moniruzzaman et al.,
(2020) has two

phases. In the first phase modified global k-means algorithm is used and
in the phase 2 the

algorithm is used to train the classifier iteratively to train the
classifier and to classify the test

data. From this work, it can be observed that this procedure is
sensitive on choosing of initial

clusters. Kathikeyan and Kathirvalavakumar (2023) have proposed an
algorithm which is an

improved version of the (Vijaya et al, 2003). Their proposed method sums
all the features in

each pattern and orders them ascendingly. Clusters are formed based on
the difference between

the sum of the patterns and the decided threshold. If the difference
between them is greater than

the decided threshold then it is the first pattern of the new cluster.
The average of features in

```{=html}
<!-- Original PDF page 8 -->
```
each cluster is taken as new pattern. This newly generated pattern of
each cluster becomes

representative.

Peter Hall et al. (2008) have proposed KNN algorithm by proposing a
method to determine the

value of K from the poison and Binomial stream of data and proved that
this leads to better

efficiency in classification. Jia Pan et al. (2012) have proposed a
modified KNN Algorithm

based on Bi-Level Locality sensitive hashing algorithm. In this work RP
Tree is used to

generate sub clusters in a collected group with a decided aspect ratio.
Single LSH hash tables

are calculated for each sub cluster. From that, KNN algorithm classifies
the dataset.

Mohammad Ali Vahedifar et al. (2023) have proposed a modified KNN based
on the calculated

mutual information for the features of the dataset within a
corresponding class and Shapley's

value. Richa Indu et al. (2023) have proposed a method by calculating
weights for each feature

and δ-neighborhood using the calculated delta.

This work is also trying to solve imbalanced data problems by modifying
the datasets with new

modified leader algorithm, existing smote algorithm and classifying the
problem with the

modified KNN algorithm. In this work we use the Data Modification
Algorithms namely

SMOTE, Modified Leader and uses Classification Algorithms namely
modified KNN on

Imbalanced datasets with a ration range between 15 and 130 are taken
from KEEL repository.

The modified algorithms which we have built are evaluated by the metrics
like Accuracy and

Confusion Matrix.

2.  MODIFIED LEADER ALGORITHM

Instead of considering all feature values for creating leaders of
different clusters, only half of

the features are proposed to consider in processing. Manhattan distance
is used to find the

distance between the patterns. For every pattern, sum of all features
are calculated. Based on

this sum, existing patterns in the datasets are arranged into four
different groups. Within all

group different clusters are framed by considering only first half of
the features in finding the

distance. The resultant leaders of the framed clusters of different
groups are the new patterns

of the majority class.

```{=html}
<!-- Original PDF page 9 -->
```
3.  MODIFIED KNN ALGORITHM

General KNN Algorithm uses distances which involves values of all
features of patterns. The

proposed modified KNN only first half of the features are decided to use
for finding similarity.

In the proposed modified KNN, based on the sum of the features of each
pattern, the balanced

dataset is grouped into four different categories. A pattern which needs
to be predicted, its class

is enough to use KNN in the optimal group based on its feature sum. The
first half of the

features in the samples are considered for finding distances in the KNN
procedure.

Figure 1: design diagram

Imbalanced Data

Training

Major

New Modified

Leader

Algorithm

New dataset

Minor

SMOTE

Testing

Modified KNN Classifier

```{=html}
<!-- Original PDF page 10 -->
```
4.  PROCEDURE

4.1. METHODS EXPERIMENTED

METHOD I:

Divide the majority data and minority data into different groups. Select
80 % of patterns

randomly from each group for training. The remaining 20% of the patterns
in each group is

considered for testing. Apply the following procedure for the training
dataset.

1.  Identify significant features for the dataset.

2.  Find the sum of significant features for each pattern in the
    majority dataset.

3.  Find mean for the sum of majority dataset.

4.  Apply SMOTE Algorithm for the minority dataset to make the dataset
    as a balanced

one.

5.  Find the sum of significant features for each pattern in the
    minority dataset.

6.  Find mean for the sum of minority dataset.

7.  Based on the mean value divide the majority data into two and
    minority data into two.

8.  Repeat the steps 2 and 3 for the majority dataset inside the formed
    groups.

9.  Do the same task for the minority dataset groups.

10. Select a test dataset one by one to predict its class.

11. Find sum of the significant features.

12. Identify a group with mean of the sum matched with the currently
    calculated sum of

the test data.

13. Apply KNN Algorithm on the selected group.

When the experiment is done repeatedly for 3 times with abalone 9_18
dataset, in average

94.5% of majority patterns gets correctly predicted but only 15% of the
minority patterns are

predicted correctly.

```{=html}
<!-- Original PDF page 11 -->
```
METHOD II:

In this method instead of considering only significant features for
finding pattern sum, I have

considered all the features for finding the sum. After doing this
experiment 3 times repeatedly

with abalone 9_18 dataset, in average 96.2% of majority patterns are
predicted correctly but

only 25% of the minority class are predicted correctly.

In this method, the execution time is longer than Method I as we have
considered all features

for processing.

METHOD III:

In this method, instead of using SMOTE Algorithm for generating
synthetic patterns, leader

algorithm is used to minimize the majority patterns. The procedure that
I have used in Method

II is used here. After doing the experiment repeatedly 3 times using the
abalone 9_18 dataset,

in average 93.7% of the majority class patterns are predicted correctly
but only 38% of the

minority patterns are predicted correctly.

METHOD IV:

In this method, instead of using KNN Algorithm for prediction, Neural
Network Tool has been

used. Method I with Neural Network give 67% prediction of majority
class. Method II with

Neural Network give 80.6% prediction of majority class. Method III with
Neural Network give

79% prediction of majority class. 44.3%, 32.9%, 55.5% minority data are
predicted correctly

respective to Method I, Method II, Method III.

```{=html}
<!-- Original PDF page 12 -->
```
4.2. PROPOSED METHOD:

1.  Patterns in the selected dataset is preprocessed to make null free
    feature values.

2.  Find sum of all feature values in each pattern.

3.  Group the patterns into four based on feature sum.

4.  Within each group:

```{=html}
<!-- -->
```
a.  Apply Manhattan distance formula on first half of the total features
    in

each pattern.

b.  Based on the selected distance-threshold, patterns inside the

corresponding group are clustered.

5.  Leaders of all clusters of the four different groups becomes members
    of the majority

class.

6.  SMOTE procedure is used to generate Synthetic patterns for the
    minority class of a

dataset.

7.  The generated Synthetic patterns and the found leaders form a new
    dataset with

balance nature in its number of samples.

8.  Choose a pattern which needs to know its class.

9.  Find sums for all features of the chosen pattern.

10. 

Based on the calculated sum the proper group to be selected, from the
already

generated groups, to apply the KNN procedure.

11. 

To perform distance calculation in the KNN procedure only first half of
the

features are considered.

12. 

The calculated distances are arranged in an ascending order.

13. 

The First K distances are selected.

14. 

Find the class which appears more in the selected K distances.

15. 

The identified class is declared as a class of the pattern which needs
its label

prediction.

```{=html}
<!-- Original PDF page 13 -->
```
5.  EXPERIMENTS

Four Imbalanced datasets with an imbalanced ratio falls between 15 and
130 have been

considered. They are abalone9_18, abalone19, glass2 and yeast4. Let us
see how our modified

algorithms have improved their model efficiencies.

5.1. ABALONE 9_18

Total number of rows present in this dataset are 731 and number of
attributes present are 9.

Before applying our modified Leader algorithm and SMOTE algorithm,
majority class present

in this dataset had 689 rows and minority class had 42 rows. After
applying modified Leader

algorithm and SMOTE algorithm the majority class and minority class both
have 689 rows

making it a balanced dataset. 80 percentage of data are taken as
training dataset and 20

percentage data are taken as testing dataset. Before applying the
proposed model, the dataset

is directly applied to the KNN algorithm. Since the dataset is
imbalanced all 141-majority class

are predicted correctly and out of 6 minority class data only 1 data is
correctly predicted, it

leads to 16 percentage. After building a model based on the balanced
dataset 84 percentage of

the majority data are correctly classified and 88 percentage of the
minority class are correctly

classified. The confusion matrices for this dataset are given below in
the figure.

Figure 2: confusion matrix on raw data for Abalone 9_18

```{=html}
<!-- Original PDF page 14 -->
```
Figure 3: confusion matrix on balanced data for Abalone 9_18

5.2. ABALONE19

Total number of rows present in this dataset are 4174 and number of
attributes present are 9.

Before applying our modified Leader algorithm and SMOTE algorithm,
majority class present

in this dataset had 4142 rows and minority class had 32 rows. After
applying modified Leader

algorithm and SMOTE algorithm the majority class and minority class both
have 8284 rows

making it a balanced dataset. 80 percentage of data are taken as
training dataset and 20

percentage data are taken as testing dataset. Before applying the
proposed model, the dataset

is directly applied to the KNN algorithm. Since the dataset is
imbalanced out of 831-majority

class 830 are predicted correctly and all minority class data are
incorrectly predicted, it leads

to 0 percentage. After building a model based on the balanced dataset 85
percentage of the

majority data are correctly classified and 98 percentage of the minority
class are correctly

classified. The confusion matrices for this dataset are given below in
the figures.

```{=html}
<!-- Original PDF page 15 -->
```
Figure 4: confusion matrix on raw data for Abalone 19

Figure 5: confusion matrix on balanced data for Abalone 19

```{=html}
<!-- Original PDF page 16 -->
```
5.3. GLASS 2

Total number of rows present in this dataset are 214 and number of
attributes present are 10.

Before applying our modified Leader algorithm and SMOTE algorithm,
majority class present

in this dataset had 197 rows and minority class had 17 rows. After
applying modified Leader

algorithm and SMOTE algorithm the majority class and minority class both
have 394 rows

making it a balanced dataset. 80 percentage of data are taken as
training dataset and 20

percentage data are taken as testing dataset. Before applying the
proposed model, the dataset

is directly applied to the KNN algorithm. Since the dataset is
imbalanced out of 40-majority

class 37 are predicted correctly and out of 3 minority class data 2 are
incorrectly predicted, it

leads to 33 percentage. After building a model based on the balanced
dataset 75 percentage of

the majority data are correctly classified and 93 percentage of the
minority class are correctly

classified. The confusion matrices for this dataset are given below in
the figures.

Figure 6: confusion matrix on raw data for glass 2

```{=html}
<!-- Original PDF page 17 -->
```
Figure 7: confusion matrix on balanced data for glass 2

5.4. YEAST 4

Total number of rows present in this dataset are 1484 and number of
attributes present are 9.

Before applying our modified Leader algorithm and SMOTE algorithm,
majority class present

in this dataset had 1433 rows and minority class had 51 rows. After
applying modified Leader

algorithm and SMOTE algorithm the majority class and minority class both
have 1433 rows

making it a balanced dataset. 80 percentage of data are taken as
training dataset and 20

percentage data are taken as testing dataset. Before applying the
proposed model, the dataset

is directly applied to the KNN algorithm. Since the dataset is
imbalanced out of 284-majority

class 3 are predicted correctly and all minority class data are
incorrectly predicted, it leads to 0

percentage. After building a model based on the balanced dataset 88
percentage of the majority

data are correctly classified and 99 percentage of the minority class
are correctly classified.

The confusion matrices for this dataset are given below in the figures.

```{=html}
<!-- Original PDF page 18 -->
```
Figure 8: confusion matrix on raw data for yeast4

Figure 9: confusion matrix on balanced data for yeast4

```{=html}
<!-- Original PDF page 19 -->
```
6.  CONCLUSION

Four different methods have been experimented for prediction a pattern
from the biased dataset.

The experiment results are not convincing to predict a test pattern of a
minority class. So, I

have tried with hybrid method to balance the imbalance dataset and
predict the test dataset with

KNN Algorithm. We have chosen KNN Algorithm for classification as Neural
Network need

proper learning parameter which is difficult to select.

The proposed work uses hybrid method to handle the medium level
imbalanced dataset to do

effective classification. Proposed leader algorithm is used to minimize
the number of majority

class data, and the existing SMOTE algorithm is used to maximize the
number of minority

class data by generating synthetic patterns. Proposed modified KNN is
used to classify the

balanced dataset. The proposed procedure consumes less execution time as
it has used only

half of the features in the modified leader algorithm and in the
modified KNN algorithm. The

classification accuracy of the minority class data is increased. But
still the procedure needs

changes to increase the classification accuracy of the majority class
and the minority class,

without compromising on its execution time. In future, significant
features of the dataset can

be identified and only those can be used in processing to increase the
classification accuracy.

```{=html}
<!-- Original PDF page 20 -->
```
7.  REFERENCES

\[1\] Rani, Y., & Rohil, H. (2013). A study of hierarchical clustering
algorithm. International

Journal of Computer Applications, 2(1), 113-118.

\[2\] Nayini, S. E. Y., Geravand, S., & Maroosi, A. (2017, August). A
novel threshold-based

clustering method to solve K-means weaknesses. In 2017 International
Conference on

Energy, Communication, Data Analytics and Soft Computing (ICECDS)
(pp. 47-52). IEEE.

\[3\] Kumar, N. S., Rao, K. N., Govardhan, A., Reddy, K. S., & Mahmood,
A. M. (2014).

Undersampled K-means approach for handling imbalanced distributed data.
Progress in

Artificial Intelligence, 3(1), 29-38.

\[4\] Moniruzzaman, M., Bagirov, A., & Gondal, I. (2020, February).
Partial undersampling of

imbalanced data for cyber threats detection. In Proceedings of the
Australasian Computer

Science Week Multiconference (pp. 1-4).

\[5\] Vijaya, P. A., Murty, M. N., & Subramanian, D. K. (2003, October).
An efficient

incremental protein sequence clustering algorithm. In TENCON 2003:
Conference on

Convergent Technologies for Asia-Pacific Region (Vol. 1, pp. 409-413).
IEEE.

\[6\] Ramentol, E., Caballero, Y., Bello, R., & Herrera, F. (2012).
SMOTE-RS B\*: A hybrid

preprocessing approach based on oversampling and undersampling for
highly imbalanced

datasets using SMOTE and rough sets theory. Knowledge and Information
Systems, 33, 245-

265. 

\[7\] Mahmudah, K. R., Indriani, F., Takemori-Sakai, Y., Iwata, Y.,
Wada, T., & Satou, K.

(2021). Classification of imbalanced data represented as binary
features. Applied Sciences,

11(17), 7825.

\[8\] Luengo, J., Fernández, A., García, S., & Herrera, F. (2011).
Addressing data complexity

for imbalanced data sets: Analysis of SMOTE-based oversampling and
evolutionary

undersampling. Soft Computing, 15, 1909-1936.

\[9\] Karia, V., Zhang, W., Naeim, A., & Ramezani, R. (2019). Gensample:
A genetic

algorithm for oversampling in imbalanced datasets. arXiv preprint
arXiv:1910.10806.

```{=html}
<!-- Original PDF page 21 -->
```
\[10\] Leevy, J. L., Khoshgoftaar, T. M., Bauder, R. A., & Seliya, N.
(2018). A survey on

addressing high-class imbalance in big data. Journal of Big Data, 5(1),
42

8.  GLOSSARY

Algorithm

A systematic procedure or formula used for calculations and
problem-solving, particularly in

computer science and data analysis.

Biased

A tendency or inclination that leads to unfair or inaccurate results,
often arising from flawed

sampling methods or data collection processes.

Class

A distinct category within a dataset, representing a specific group of
data points in classification

tasks.

Classification

The process of categorizing data into predefined classes based on their
features, commonly

used in machine learning tasks.

Data

Information represented in a form suitable for processing, which can
include numbers, text,

images, and more.

Dataset

A collection of related data points organized in a structured format,
often used for analysis or

training machine learning models.

Imbalance Ratio

```{=html}
<!-- Original PDF page 22 -->
```
A measure that indicates the extent of class imbalance in a dataset,
calculated by comparing

the sizes of the majority and minority classes.

Imbalanced Dataset

A dataset characterized by unequal representation of classes, where one
class significantly

outnumbers others, potentially leading to biased model performance.

KNN (K-Nearest Neighbours)

An algorithm that classifies data points based on the majority class of
their nearest neighbours

in the feature space.

Leader Algorithm

A clustering technique that designates a representative point for each
cluster, facilitating data

organization and analysis.

Patterns

Recognizable trends or regularities within data that can provide
insights or inform predictions.

Repository

A centralized storage location for data, code, or other resources,
commonly used in software

development and data science.

SMOTE (Synthetic Minority Over-sampling Technique)

A method for addressing class imbalance by creating synthetic examples
of the minority class,

enhancing the dataset's balance.

```{=html}
<!-- Original PDF page 23 -->
```
Checklist of Items for the Final Dissertation / Project / Project Work
Report

1.  

Is the final report neatly formatted with all the elements required for
a

technical Report?

Yes

2.  

Is the Cover page in proper format as given in Annexure A?

Yes

3.  

Is the Title page (Inner cover page) in proper format?

Yes

4.  

```{=html}
<!-- -->
```
(a) Is the Certificate from the Supervisor in proper format?

(b) Has it been signed by the Supervisor?

Yes

Yes

5.  

Is the Abstract included in the report properly written within one page?
Have

the technical keywords been specified properly?

Yes

Yes

6.  

Is the title of your report appropriate? The title should be adequately

descriptive, precise and must reflect scope of the actual work done.

Uncommon abbreviations / Acronyms should not be used in the title

Yes

7.  

Have you included the List of abbreviations / Acronyms?

Yes

8.  

Does the Report contain a summary of the literature survey?

Yes

9.  

Does the Table of Contents include page numbers?

(i).

Are the Pages numbered properly? (Ch. 1 should start on Page \# 1)

(ii).

Are the Figures numbered properly? (Figure Numbers and Figure Titles

should be at the bottom of the figures)

(iii).

Are the Tables numbered properly? (Table Numbers and Table Titles

should be at the top of the tables)

(iv).

Are the Captions for the Figures and Tables proper?

(v).

Are the Appendices numbered properly? Are their titles appropriate

Yes

Yes

Yes

Yes

Yes

Yes

10. 

Is the conclusion of the Report based on discussion of the work?

Yes

11. 

Are References or Bibliography given at the end of the Report?

Have the References been cited properly inside the text of the Report?

Are all the references cited in the body of the report

Yes

Yes

Yes

12. 

Is the report format and content according to the guidelines? The report
should

not be a mere printout of a PowerPoint Presentation, or a user manual.
Source

code of software need not be included in the report.

Yes

```{=html}
<!-- Original PDF page 24 -->
```
Declaration by Student:

I certify that I have properly verified all the items in this checklist
and ensure that the report is in proper

format as specified in the course handout.

Place: Bangalore Signature of the Student

Date: \_\_\_\_15-12-2024\_\_\_\_\_\_\_\_\_\_\_ Name: \_\_\_\_\_KAVIN
IYAL K\_\_\_\_\_\_\_\_

ID No.: ***2022MT13059***\_\_\_\_\_\_\_\_
