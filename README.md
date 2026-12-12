# RamyaKeerthiPathakamuri_AI_For_Business_Portfolio<br>
Applied AI for Business Learning Portfolio – Hands-On Projects<br>
Reflection
What I Learned Across All Modules

This course took me through the whole machine learning workflow, from basic ideas to modern deep learning. In Project 1 (Machine Learning Review) I worked through a full project: framing the problem, exploring the data, building a preprocessing pipeline, and testing models with cross-validation. Every later project followed that same structure. Project 2 (Classification) taught me that accuracy can be misleading, especially when the classes are imbalanced. I learned to use confusion matrices, precision, recall, F1 score, and ROC curves, and to pick a decision threshold based on what the problem actually needs.

Project 3 (Support Vector Machines) introduced margin-based classification. I learned how the kernel trick lets a linear method learn nonlinear boundaries, and how C and gamma trade off underfitting against overfitting. Project 4 (Decision Trees) showed me a model that's easy to read but can be unstable. Limiting depth and setting minimum samples per leaf made a big difference in how well it worked on new data. Project 5 (Dimensionality Reduction) showed that more features don't always help. I used PCA to compress data while keeping most of its variance, and saw how that sped up training and made high-dimensional data possible to visualize.

The last two projects moved into deep learning. In Project 6 (Artificial Neural Networks) I built and trained multilayer perceptrons with Keras. I learned how activation functions, loss functions, optimizers, and callbacks like early stopping affect training. Project 7 (Natural Language Processing) put it all together on text. I tokenized and vectorized language data and built sequence models for [your task, e.g. sentiment classification or text generation]. Text turned out to need very different preprocessing than tabular or image data.

The biggest lesson from all seven projects is that no single algorithm is best. Each model makes its own assumptions, and good machine learning means matching the model to the data and the problem, then checking it honestly.

Skills I Developed
Data preprocessing: handling missing values, scaling features, encoding categorical variables, and building reusable Scikit-Learn pipelines so preprocessing is applied the same way every time
Model evaluation: using train/validation/test splits and cross-validation, and choosing metrics (precision, recall, F1, ROC AUC, RMSE) that fit the problem
Model tuning: using grid search and randomized search, and adjusting regularization, tree depth, kernel parameters, learning rates, and network structure
Diagnosing problems: spotting overfitting and underfitting with learning curves and validation scores, and fixing them
Dimensionality reduction: using PCA to compress data, speed up training, and visualize high-dimensional data
Deep learning: building, training, and debugging neural networks in TensorFlow/Keras
NLP: text preprocessing, tokenization, embeddings, and sequence models
Visualization and communication: plotting data distributions, decision boundaries, confusion matrices, and training curves, and explaining results clearly in notebooks
How These Projects Prepare Me for Real-World ML Tasks

Real-world machine learning is rarely just calling .fit(). Most of the work is cleaning messy data, choosing the right metric, and making sure a model will hold up on data it hasn't seen. Because every project followed a full workflow, I now have a repeatable process I can use on a new problem: understand the business goal, explore the data, build a pipeline, start with a simple baseline, try stronger models, tune them, and evaluate on a held-out test set.

The projects also gave me practice making real trade-offs. One example is choosing a simple, explainable model like a decision tree over a more accurate but harder-to-explain one when stakeholders need to understand the predictions. Another is trading some precision for higher recall when missing a positive case is costly. Working with tabular, image, and text data means I can adjust my approach to whatever kind of data a job involves. I also have a portfolio of seven working projects that show these skills to employers.

AI Statement

I used generative AI, mainly Claude, as a learning and productivity aid throughout this course. I used it to explain concepts I found confusing, such as kernel functions, how PCA works, and backpropagation. I also used it to help debug errors in my Python and TensorFlow code, suggest ways to structure preprocessing pipelines and tuning experiments, and review my written explanations for clarity. I didn't just copy what it gave me. I read and ran every code suggestion, tested it against my own data, and changed or rejected suggestions that didn't fit my project or that I didn't understand. All final modeling decisions, analysis, and conclusions are my own. Using AI this way helped me work faster and understand the material more deeply, and it showed me the value of checking AI output critically instead of trusting it blindly. That is a habit I plan to keep as a machine learning practitioner.
Projects completed in this course:<br>
Project 1 Chapter 1: Machine Learning Review<br>
Project 2 Chapter 3: Classification<br>
Project 3 Chapter 5: Support Vector Machines<br>
Project 4 Chapter 6: Decision Trees<br>
Project 5 Chapter 8: Dimensionality Reduction<br>
Project 6 Chapter 10: Artificial Neural Networks<br>
Project 7 Chapter 16: Natural Language Processing<br>

Link to my Projects
1.https://colab.research.google.com/github/ageron/handson-ml3/blob/main/ 
2.https://colab.research.google.com/drive/18oeW7FBfkqMR06P3EOh0JycccxBYeLsh?usp=sharing
3.https://colab.research.google.com/drive/1xGqEhoxEaaGeT-4lzXY4-A23qQzoxHWQ#scrollTo=KFuJdAaIqlta
4.https://colab.research.google.com/drive/1-ZPvMdvB1-vqfCRYzjsK21noJ_oI65iL?usp=sharing
5.https://colab.research.google.com/drive/1CFxKZ1Hthz82ewibivt7KHort626DWrj?usp=sharing
6.https://colab.research.google.com/drive/1XmrQOYG2xzHqgqxbzlM3xmtEV3upfDKj?usp=sharing
7.https://colab.research.google.com/drive/1iBIRUTJq5Slds7lpzJSIwl4CfBcIEGLC?usp=sharing


Link to the Project Notebooks:<br> 
[Link to Project on Google](https://drive.google.com/drive/folders/1lLx9G3RElDy7clnYPdxUKStwShfYGdQi?usp=drive_link)

