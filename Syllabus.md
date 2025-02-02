---
title: Syllabus
layout: home
---


# Principles of Machine Learning

This course provides a comprehensive introduction to the principles and applications of machine learning. Designed for both undergraduate and graduate students from diverse academic backgrounds, the course balances theoretical foundations with practical implementations. Students will learn fundamental machine learning algorithms, their mathematical underpinnings, and how to apply them to real-world problems. Through a combination of lectures and hands-on programming exercises using Python and popular machine learning libraries, students will develop the skills needed to understand, implement, and evaluate machine learning solutions. The course emphasizes both the theoretical concepts necessary for graduate-level research and the practical skills valued in industry applications.

# Syllabus

### Week 1: Introduction to Machine Learning
- What is machine learning?
- Types of machine learning problems
- Python programming basics
- Introduction to scientific computing (NumPy, Pandas)
- Case studies: ML applications in aerospace industry


### Week 1-3: Mathematical Foundations
- Linear algebra review
- Probability and statistics
- Calculus concepts
- Optimization basics


### Week 4-5: Supervised Learning - Regression
- Linear regression
- Polynomial regression
- Regularization techniques
- Gradient descent algorithms
- Applications: System modeling, performance prediction (e.g., Flight path prediction, fuel efficiency modeling)


### Week 5-6: Supervised Learning - Classification
- Logistic regression
- Support Vector Machines
- Decision trees and random forests
- k-Nearest Neighbors
- Applications: Fault detection, flight phase classification, Quality control


### Week 7-8: Unsupervised Learning
- Clustering algorithms (K-means, Hierarchical, DBSCAN)
- Dimensionality reduction (PCA, t-SNE)
- Anomaly detection
- Gaussian Mixture Models
- Applications: Process monitoring, pattern discovery, Flight data clustering, anomaly detection


### Week 9: Neural Networks Fundamentals
- Artificial Neural Networks architecture
- Backpropagation
- Activation functions
- Implementation using TensorFlow/Keras


### Week 10-11: Deep Learning
- Convolutional Neural Networks
- Recurrent Neural Networks
- Deep learning for time series data
- Modern architectures (Transformers basics)(*)
- Transfer learning (*)
- Applications: Signal processing, computer vision in engineering, Object detection in satellite imagery, time-series analysis


### Week 12: Reinforcement Learning
- Markov Decision Processes
- Q-learning
- Policy Gradient methods (*)
- Applications: Control systems, resource optimization


### Week 13: Model Evaluation and Validation
- Cross-validation techniques
- Performance metrics (accuracy, precision, recall, and F1-score)
- Bias-variance tradeoff (*)
- Model selection and hyperparameter tuning


### Week 14: Advanced Topics
- Transfer learning
- Ensemble methods
- Explainable AI
- Few-shot and zero-shot learning


### Week 15: Practical Considerations
- Data cleaning, normalization, and transformation
- Feature selection and extraction techniques
- Industry case studies (Predictive maintenance, Flight data analysis, Aerospace design optimization, Autonomous systems and control)
- Model deployment basics (*)


This is a *bare-minimum* template to create a Jekyll site that uses the [Just the Docs] theme. You can easily set the created site to be published on [GitHub Pages] – the [README] file explains how to do that, along with other details.

If [Jekyll] is installed on your computer, you can also build and preview the created site *locally*. This lets you test changes before committing them, and avoids waiting for GitHub Pages.[^1] And you will be able to deploy your local build to a different platform than GitHub Pages.

More specifically, the created site:

- uses a gem-based approach, i.e. uses a `Gemfile` and loads the `just-the-docs` gem
- uses the [GitHub Pages / Actions workflow] to build and publish the site on GitHub Pages

Other than that, you're free to customize sites that you create with this template, however you like. You can easily change the versions of `just-the-docs` and Jekyll it uses, as well as adding further plugins.

[Browse our documentation][Just the Docs] to learn more about how to use this theme.

To get started with creating a site, simply:

1. click "[use this template]" to create a GitHub repository
2. go to Settings > Pages > Build and deployment > Source, and select GitHub Actions

If you want to maintain your docs in the `docs` directory of an existing project repo, see [Hosting your docs from an existing project repo](https://github.com/just-the-docs/just-the-docs-template/blob/main/README.md#hosting-your-docs-from-an-existing-project-repo) in the template README.

----

[^1]: [It can take up to 10 minutes for changes to your site to publish after you push the changes to GitHub](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/creating-a-github-pages-site-with-jekyll#creating-your-site).

[Just the Docs]: https://just-the-docs.github.io/just-the-docs/
[GitHub Pages]: https://docs.github.com/en/pages
[README]: https://github.com/just-the-docs/just-the-docs-template/blob/main/README.md
[Jekyll]: https://jekyllrb.com
[GitHub Pages / Actions workflow]: https://github.blog/changelog/2022-07-27-github-pages-custom-github-actions-workflows-beta/
[use this template]: https://github.com/just-the-docs/just-the-docs-template/generate
