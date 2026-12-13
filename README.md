Applied AI Solutions for Business and Technology<br>
Vinay veeramallu<br>

## Start here

This portfolio contains seven machine learning projects from my PhD coursework. Two show different sides of how I work: evaluating mistakes in a classifier and building a repeatable workflow for comparing models.

- **SMS Spam Classification · Python, TensorFlow/Keras:** Trained a classifier using word counts built from training messages only. It reached 98.33% accuracy on held-out messages versus 87.65% for a baseline that marked every message as legitimate. It still missed 16 spam texts and wrongly flagged one legitimate message, a tradeoff that matters more than the headline score alone.
- **California Housing Price Prediction · Python, scikit-learn:** Built a preprocessing pipeline for district-level housing data, compared linear, tree, and random forest models, and tuned the random forest using cross-validation.

[Open the project notebooks](https://drive.google.com/drive/folders/1_XPbGBj8vt2T7NuYd-rgQSafGblFjqwa?usp=sharing)

Reflection section<br>
1. What I learned across all modules<br>
A. Across these seven projects, I learned how to take a machine learning problem from raw data to a result I could explain. The California housing notebook taught me how to frame a regression problem and compare models using prediction error. The classification and decision tree notebooks taught me to look beyond accuracy: a model can score well overall and still miss the cases that matter. In the wine classification project, I saw how scaling the inputs improved a linear SVM. In the dimensionality reduction project, PCA sped up one model but slowed down another. Those results taught me to measure the impact of a change rather than assume it will help. The Keras and SMS spam projects brought those lessons together through neural network training, validation, and testing.
2. Skills I developed<br>
A. I practiced cleaning data, handling missing values, encoding categories, scaling numeric features, and turning text into inputs a model could use. I used scikit-learn pipelines to apply preprocessing consistently, cross-validation to compare models, and grid or randomized search to tune settings such as tree depth and SVM parameters. In TensorFlow and Keras, I worked with learning rates, early stopping, and model checkpoints. I also learned to use visualizations to answer specific questions: a learning curve can show when validation performance stops improving, while a confusion matrix shows which mistakes the model actually makes.
3. How these projects prepare me for real-world ML tasks<br>
A. The SMS spam project gave me a concrete example of why model evaluation has to match the problem. On the held-out test set, the Keras classifier reached 98.33% accuracy, compared with 87.65% for a baseline that labeled every message as legitimate. But the more useful detail was that it missed 16 spam messages and wrongly flagged one legitimate message. Those mistakes have different consequences, so I’d weigh both before choosing a threshold for a real spam filter.

My DevOps experience gives me a practical way to build on this coursework. I’m used to making deployments repeatable and checking how systems behave after a release. I’d bring the same habits to ML: keep preprocessing consistent, make training reproducible, and monitor whether the model still performs as expected when new data comes in.

AI Statement<br>
I used ChatGPT to help me understand machine learning concepts, troubleshoot Python code, and explain my results in plain language. I asked it questions like why scaling matters for an SVM and what a confusion matrix tells me beyond accuracy. I also used it to draft and revise parts of the notebook code and written explanations, including the SMS spam project and this portfolio reflection. The performance numbers I report come from the saved notebook outputs. For example, I used the spam classifier’s confusion matrix to explain how many spam messages it missed and how many legitimate messages it flagged.<br>
Projects completed in this course:<br>
Project 1 Chapter 1: Machine Learning Review<br>
Project 2 Chapter 3: Classification<br>
Project 3 Chapter 5: Support Vector Machines<br>
Project 4 Chapter 6: Decision Trees<br>
Project 5 Chapter 8: Dimensionality Reduction<br>
Project 6 Chapter 10: Artificial Neural Networks<br>
Project 7 Chapter 16: Natural Language Processing<br>
Link to the Project Notebooks:<br> 
[Link to Project on Google](https://drive.google.com/drive/folders/1_XPbGBj8vt2T7NuYd-rgQSafGblFjqwa?usp=sharing )
