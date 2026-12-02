# PLSC 502 Week 13 Notes Packet: Predictions, Forecasting, and Clustering

Dec 2, 2026 · @Pamela

This packet covers Dr. Edgerton's Week 13 lecture ("lecture 13 01"): the shift from explaining relationships (causal inference) to predicting outcomes and finding structure in data. Every concept and every example from the video is included, with extra background and the equations written out step by step.

> **How to use this packet.** For each concept: read the *In plain words* box, study the picture, then answer the *Check yourself* question before you read the answer. Trying to recall first is what makes it stick.

> **By the end you should be able to:**
>
> - Explain why forecasting and causal inference need different standards.
> - Split data into training, validation and testing sets, and say what each is for.
> - Compute and interpret R-squared, MSE, accuracy, precision, recall and F1.
> - Describe what ridge, lasso and elastic net do, and what alpha and lambda control.
> - Explain how random forests and SVMs make predictions.
> - Explain k-means and hierarchical clustering, and how to validate clusters.

## Lecture roadmap

The lecture has four goals, in this order:

1. Separate **forecasting** (predict accurately) from **causal inference** (explain why).
2. Learn how to **train and evaluate** predictive models: training, validation and testing sets, cross-validation, and metrics.
3. Meet three popular prediction algorithms: **elastic net**, **random forests**, **support vector machines (SVMs)**.
4. Introduce **unsupervised learning** through **clustering**.

The thread connecting all four: a model that fits the data you already have is not necessarily a model that predicts well on data you have not seen. Almost everything in this lecture is a tool for managing that gap.

&#91;embedded content: concept map of the lecture · goal, 3 steps, 2 model families\]

Read the map top to bottom: the goal drives three steps, and the models you fit split into supervised and unsupervised families.

**Vocabulary to keep handy**

| Term | Plain meaning |
| --- | --- |
| [Outcome (Y)](#mb2x3qhfd18.1693) | The thing you are predicting or explaining |
| [Predictors / features (X)](#mb2x3qhfd18.9556) | The variables used to predict Y |
| [Supervised learning](#mb2x3qhfd18.16985) | Learning when you have an outcome Y to predict ([OLS](#mb2x3qhfd18.37931), [elastic net](#mb2x3qhfd18.38711), [random forest](#mb2x3qhfd18.39613), [SVM](#mb2x3qhfd18.40226)) |
| [Unsupervised learning](#mb2x3qhfd18.16985) | Learning when there is no outcome; you look for structure (clustering) |
| [Hyperparameter](#mb2x3qhfd18.11623) | A setting you choose before fitting (penalty strength, number of trees); not estimated from the data directly |
| [Overfitting](#mb2x3qhfd18.10343) | Fitting noise in the training data so well that new-data performance suffers |
| [Generalization](#mb2x3qhfd18.3494) | How well the model performs on data it has not seen |

## 1. Forecasting vs. causal inference

Forecasting and causal inference answer different questions, so they are judged by different standards.&#32;

**Key Trade-Off: **

- Forecasting optimizes **fit**
- Causal inference optimizes **identification**
- You usually cannot have both perfectly at once.

|  | **Forecasting (prediction)** | **Causal inference** |
| --- | --- | --- |
| **Question** | What will happen? | Why does it happen, and how much does X change Y? |
| **Success Means** | Accurate predictions on unseen data | An unbiased estimate of a causal parameter |
| **Relationships** | Can be purely correlational | Must reflect the treatment, not confounders |
| **Priority** | Predictive accuracy | Identification (ruling out confounding) |
| **Typical tools this week** | Elastic net, random forest, SVM | Randomization, potential outcomes (see Section 9) |

### **Examples from the lecture**

Sort each example by the question it asks: *What will happen?* or *Why does it happen?*

| Example | Goal | The question | Success means |
| --- | --- | --- | --- |
| **Weather forecast** | Forecasting | Will it rain tomorrow? | A correct prediction. Correlations among pressure, humidity and temperature are enough; no causal mechanism needed. |
| **Political science forecasting** | Forecasting | Which country enters a conflict next year? Who wins the election? | Predicting correctly, not understanding the underlying process. |
| **Sanctions and regime change** | Causal inference | *Why* does a regime fall, and how much do sanctions contribute? | Identification: the estimated effect reflects the sanctions, not confounding variables. |

> **Check yourself.** A study asks whether UN peacekeeping missions lower the chance that a civil war restarts. Forecasting or causal inference? Decide before reading on.
>
> *Answer: causal inference. It asks how much the missions change the outcome, so confounders must be ruled out.*

**Why this matters.** A model can predict extremely well and still tell you nothing about what would happen if you intervened. Practice question 10 in your course materials tests exactly this: a 95%-accurate turnout model does not reveal the effect of sending mailers.

## 2. Training, validation, and testing data

Once you move into prediction, the single biggest challenge is **generalization**. You do not care how well the model fits data it has already seen; you care how it performs on data it has not seen. To measure that, you split the data into distinct parts.

| Set | Role | Analogy |
| --- | --- | --- |
| Training | Estimate model parameters; what the algorithm learns from | Teaches the model |
| Validation | Tune hyperparameters (penalty strength, learning rate, number of trees) | Refines the model |
| Testing | Held out completely; used only at the end to evaluate performance on truly unseen data | Judges the model |

**Typical split.** The slides give 70-80% training, 10-15% validation, 10-15% testing. In the video the instructor says 70% training, 15% validation and then "50%" testing; that is a slip of the tongue, since the three must sum to 100% (70/15/15).

&#91;embedded content: typical train / validation / test split · 70-15-15\]

Training teaches the model, validation refines it, and testing judges it.

**Why the test set must stay untouched.** The test set provides the only honest estimate of out-of-sample performance. If you peek at test performance to choose among models, the test set has become part of your tuning and the estimate is too optimistic (practice question 8).

**Cross-validation (when data are limited)**

1. Divide the data into K folds.
2. Train on K - 1 folds.

   ***K - 1 folds*** *= every fold except the one held out. With K = 5, you train on 4 folds (80% of the data) and validate on the 5th (20%).*
3. Validate on the one remaining fold.
4. Repeat so each fold takes a turn as the validation set.
5. Average the K performance scores.

This gives every observation a chance to be in a validation set and yields a more stable estimate of model performance than a single split.

&#91;embedded content: 5-fold cross-validation · 5 rounds\]

Each row is one round: the highlighted fold is held out for validation while the other four train the model.

**How the pieces fit together (the lecture's framework)**

- On the **training set**: fit the model by minimizing a loss (such as MSE) or maximizing fit (such as R-squared).
- On the **validation set**: tune hyperparameters to find the sweet spot that avoids overfitting.
- On the **testing set**: evaluate with your preferred metric (R-squared, MSE, accuracy, F1) to see how well the model generalizes.

This structure underlies everything from simple regression to deep learning networks.

> **In plain words.** Training is practice, validation is a dress rehearsal where you adjust, and testing is the real exam you take once. Grading yourself on the practice questions would flatter you.

> **Watch out.** If you use test-set performance to choose between models, the test set has quietly become part of your tuning, and your final score will be too rosy.
>
> - *Too rosy" = overly optimistic. If you pick the model that scores best on the test set, that score is biased upward, so it overstates how well the model will do on truly new data. *

> **Check yourself.** Your dataset is small and you cannot spare a large validation set. What can you do instead?
>
> *Answer: use k-fold cross-validation. Train on K - 1 folds, validate on the remaining fold, repeat so every fold is held out once, and average the scores.*

## 3. Evaluation metrics

Metrics are quantitative ways to assess how close predictions are to observed outcomes. Use regression metrics for continuous outcomes and classification metrics for categorical ones. The best metric depends on the task.

### R-squared (regression)

R-squared is the share of variation in the outcome that the model explains. Step by step: (1) the denominator, the total sum of squares, is the total variation of Y around its mean; (2) the numerator, the sum of squared residuals, is the variation the model fails to explain; (3) one minus their ratio is the explained share.

```latex
R^2 = 1 - \frac{\text{SSR}}{\text{TSS}} = 1 - \frac{\sum_{i=1}^{n}(y_i - \hat{y}_i)^2}{\sum_{i=1}^{n}(y_i - \bar{y})^2}
```

The closer R-squared is to 1, the more variance is explained. **The catch:** R-squared always increases as you add predictors, even irrelevant ones. That is why analysts use adjusted R-squared or regularization (such as elastic net) to penalize needless complexity.

**Lecture example (GDP growth).** A model predicts GDP growth from trade, democracy and regime type and has R-squared = 0.82. It explains 82% of the variation in GDP growth across your sample. That does not mean it will predict *future* GDP growth well: R-squared tells you **fit**, not **forecast accuracy**.

### Mean squared error (regression)

MSE is the average squared gap between observed and predicted values. It is the pure measure of prediction accuracy.

```latex
\text{MSE} = \frac{1}{n}\sum_{i=1}^{n}(y_i - \hat{y}_i)^2
```

- Lower is better. Because errors are squared, large misses are penalized heavily and a few big errors can dominate the score.
- **RMSE** (root MSE) takes the square root, which puts the error back on the original scale of Y.
- MSE is the quantity most commonly *minimized* when training regression-based models (OLS, ridge, elastic net).
- When comparing two models, the one with lower MSE is usually better for forecasting, but check that the difference holds across repeated samples.

### Accuracy (classification)

```latex
\text{Accuracy} = \frac{\text{Number of correct predictions}}{\text{Total predictions}}
```

It is simple, intuitive and widely reported, but it can be deceptive.

**Lecture example (rare wars).** Suppose 95% of country-years are peace years and only 5% are war years. A model that predicts "peace" every single time scores 95% accuracy yet identifies zero wars. (The transcript reads "90% ... only 5%", which does not add up; the 95/5 split is what makes the 95% figure work.) For rare events such as coups, terrorist attacks and civil wars, use precision, recall and F1.

### Precision, recall, and F1 (classification)

- **Precision:** of all the cases the model *predicted* positive, how many were actually positive?
- **Recall:** of all the *actual* positive cases, how many did the model catch?
- **F1:** the harmonic mean of the two; one number that balances false negatives (missed events) against false positives (false alarms).

```latex
\text{Precision} = \frac{TP}{TP + FP}, \qquad \text{Recall} = \frac{TP}{TP + FN}
```

```latex
F_1 = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}
```

**Lecture example (civil conflict).** Recall captures whether you *miss* real wars; precision captures how many of your *predicted* wars actually occur. High accuracy with a low F1 usually means the model is missing rare positive cases. A high F1 means it balances sensitivity and specificity well, which is ideal for rare-event forecasting.

**Extra worked example (mine, not from the lecture).** In 100 country-years, 5 wars occur. A model flags 4 wars, 3 correctly (TP = 3, FP = 1, FN = 2). Precision = 3/4 = 0.75; recall = 3/5 = 0.60; F1 = 2(0.75)(0.60)/(0.75 + 0.60) = 0.90/1.35 ≈ 0.667. Accuracy = (3 + 94)/100 = 97%, which looks great but hides that two of five wars were missed.

&#91;embedded content: confusion matrix · TP 3, FN 2, FP 1, TN 94\]

The extra example as a picture. Accuracy counts the green and grey cells (97 of 100), but the red cell, two missed wars, is the failure that recall and F1 expose.

| Metric | Outcome type | Better when | Watch out for |
| --- | --- | --- | --- |
| R-squared | Continuous | Higher | Always rises with more predictors; measures fit, not forecast |
| MSE / RMSE | Continuous | Lower | Large errors dominate |
| Accuracy | Categorical | Higher | Misleading with imbalanced classes |
| F1 | Categorical | Higher | Balances precision and recall; best for rare events |

> **In plain words.** R-squared and MSE grade number-guessing; accuracy, precision, recall and F1 grade category-guessing. When the event you care about is rare, accuracy is the weakest of the four.

> **Watch out.** R-squared always rises when you add predictors, even useless ones, and it describes fit on the data you have, not forecasting accuracy.

> **Check yourself.** A civil-war model labels every country-year "peace" and scores 95% accuracy when wars are 5% of cases. What are its recall and its F1?
>
> *Answer: recall is 0 because it catches none of the real wars, and F1 is 0 too (by convention, since nothing is predicted positive). Accuracy hid the failure.*

## 4. Elastic net (regularized regression)

Elastic net combines two regularization ideas, **ridge** and **lasso**, to balance shrinking coefficients against selecting features. It is not about maximizing fit; it is about controlling model complexity to improve generalization.

### The equation

```latex
\min_{\beta}\;\underbrace{\sum_{i=1}^{n}(y_i-\hat{y}_i)^2}_{\text{OLS loss}} \;+\; \lambda\Big[\underbrace{\alpha\,\lVert\beta\rVert_1}_{\text{lasso (L1)}} + \underbrace{(1-\alpha)\,\lVert\beta\rVert_2^2}_{\text{ridge (L2)}}\Big]
```

Read it in two pieces. The **first term** is the model's fit to the data. The **second term** is a penalty that charges a cost for large coefficients. (The slide writes this as "Elastic Net = beta(OLS loss) + ..."; the standard form above is the same idea: minimize loss plus penalty.)

### Piece 1: the OLS loss

The standard residual sum of squares, the foundation of regression. OLS tries to fit every wiggle in the data. With many correlated predictors this leads to **overfitting**: great fit on training data, poor performance on new data. Regularization adds a small penalty to discourage overly large or unnecessary coefficients.

### Piece 2a: ridge penalty (L2)

```latex
\lVert\beta\rVert_2^2 = \beta_1^2 + \beta_2^2 + \cdots + \beta_p^2
```

- Shrinks coefficients toward zero but **never exactly to zero**.
- Reduces variance but keeps all predictors in the model.
- Works best when predictors are correlated, because it spreads the penalty evenly across them.
- **Lecture example:** if two predictors are nearly identical, OLS gives unstable estimates, while ridge smooths them out by averaging their effect.

### Piece 2b: lasso penalty (L1)

```latex
\lVert\beta\rVert_1 = |\beta_1| + |\beta_2| + \cdots + |\beta_p|
```

- Uses absolute values instead of squares, so some coefficients shrink **exactly to zero**.
- That makes lasso perform **automatic variable selection**: it keeps the strongest predictors and drops weak ones.
- Weakness: with highly correlated predictors it is unstable and tends to pick one variable and ignore the others.

Elastic net fixes this by combining lasso's sparsity with ridge's stability.

### The two hyperparameters

| Hyperparameter | What it controls | Effect |
| --- | --- | --- |
| lambda | Overall penalty strength | Larger lambda: coefficients shrink more, **bias rises, variance falls**. Smaller lambda: the model approaches OLS (higher variance, lower bias). |
| alpha | The mix of lasso and ridge | alpha = 1: pure lasso. alpha = 0: pure ridge. 0 < alpha < 1: elastic net (hybrid). |

&#91;embedded content: alpha spectrum · ridge, elastic net, lasso\]

Alpha chooses the kind of penalty; lambda chooses how heavy it is.

In practice both are tuned by **cross-validation**: pick the combination that minimizes validation error (for example, validation MSE).

&#91;embedded content: bias-variance schematic · where to tune lambda\]

Why lambda is tuned on validation data: training error always prefers the most flexible model, but validation error shows where flexibility starts to hurt.

### Elastic net vs. OLS (the lecture's comparison)

| Aspect | OLS | Elastic net |
| --- | --- | --- |
| Penalty | None | Ridge (L2) + lasso (L1) |
| Feature selection | No | Yes, via the lasso component |
| Coefficient stability | Lower (overfitting risk higher) | Higher; reduces overfitting |
| Handles multicollinearity | Poorly | Improved |

**High-dimensional data.** When the number of predictors p exceeds the number of observations n, OLS cannot even be estimated properly, but elastic net still works. That is why it is a go-to tool for text features, network metrics, or dozens of socioeconomic indicators.

**Use elastic net when:** you have many predictors (more than observations), your predictors are correlated (overlapping demographic or institutional variables), you want automatic feature selection without stepwise regression, and you need to balance complexity against predictive accuracy.

**Benefits recap:** regularization penalizes complexity and prevents overfitting; it is flexible; it suits political and social science settings with multicollinearity and small samples. **But** the coefficients are not to be read as causal effects. The aim is predictive power with parsimonious models.

> **In plain words.** OLS chases every wiggle in the training data. Elastic net adds a price tag on big coefficients so the model stays simple enough to work on new data. Lambda sets the price; alpha sets which kind of price: ridge, lasso or a blend.

> **Watch out.** Elastic net coefficients are built for prediction. Do not read them as causal effects.

> **Check yourself.** Two predictors are nearly identical and you want the model to keep one and drop the other automatically. Which penalty do you reach for, and what is the catch?
>
> *Answer: lasso (L1) can set a coefficient exactly to zero, but with highly correlated predictors it picks one somewhat arbitrarily and is unstable. Elastic net blends in ridge to stabilize it.*

> **Check yourself.** As lambda increases, what happens to bias and variance?
>
> *Answer: coefficients shrink more, so bias rises and variance falls. As lambda approaches 0 the model approaches OLS: lower bias, higher variance.*

## 5. Random forests

A random forest is an **ensemble** of many decision trees. Think of it as averaging the opinions of many slightly different, imperfect experts.

**How it is built, step by step**

1. **Bootstrap (bagging):** each tree is trained on a bootstrap sample, a random draw of the data with replacement.
2. **Random predictors at each split:** at every split, the tree considers only a random subset of the predictors. This decorrelates the trees and reduces variance.
3. **Aggregate:** for regression, average the trees' predictions; for classification, take a majority vote.

&#91;embedded content: random forest flow · bootstrap, trees, combine\]

The three steps as a picture. Three trees are drawn here; a real forest grows hundreds.

**What a single tree does (lecture diagram).** Each node is a split on a predictor, for example "is x2 < 0.82?" If no, go one way; otherwise go the other. The data are partitioned recursively into increasingly homogeneous subsets. Some trees overestimate and others underestimate, but collectively they balance out. The power of the forest comes from **diversity**: each tree learns slightly different patterns, so the ensemble is far more stable than any one tree.

**Advantages**

- Handles nonlinear relationships and interactions automatically.
- Reduces variance and overfitting relative to a single tree.
- Provides **variable importance** measures showing which features contribute most.

**Interpreting a forest.** Use variable importance plots, or **partial dependence plots**, which show how a predictor affects the outcome while averaging over the other predictors.

**Use in political science.** The approach underlies many top-performing forecasting systems, from election prediction to conflict onset modeling.

**Trade-off.** Flexible and powerful, excellent for exploratory analysis, but less interpretable than regularized regression.

> **In plain words.** One decision tree is jumpy and easily misled by the quirks of its sample. A forest of many different trees averages those quirks away.

> **Check yourself.** Why does letting each split see only a random subset of predictors help the forest?
>
> *Answer: it makes the trees less alike (decorrelated), so their errors cancel more when averaged. That lowers variance.*

## 6. Support vector machines (SVMs)

SVMs are primarily **classification** algorithms, and they extend to regression (support vector regression).

**Core idea.** Imagine two classes of points, blue and red. An SVM finds the line (in higher dimensions, a **hyperplane**) that separates the classes with the **largest possible margin**, meaning the biggest distance to the nearest points of each class. Those nearest points are the **support vectors**.

**Why maximize the margin?** It yields a more robust classifier that generalizes better to unseen data. The logic parallels regularization in regression: avoid overfitting the boundary to the training data.

**Only the support vectors matter.** In the lecture's visualization, the black boundary separating predicted classes A and B is determined solely by the handful of observations close to it. Move any other point and the boundary does not change.

&#91;embedded content: SVM margin and support vectors · two classes\]

A schematic with a straight boundary. Move any point that is not ringed and the boundary stays put.

**Kernels.** A kernel lets the algorithm behave as if the data were mapped into a higher-dimensional space where a linear separation is easier to find. It is a mathematical shortcut: you fit nonlinear boundaries without explicitly transforming the features.

| Kernel | Use for |
| --- | --- |
| Linear | Linearly separable data |
| Polynomial | Curved boundaries |
| Radial basis function (RBF) | Complex nonlinear decision surfaces |

In the lecture's example the boundary curves around the data because an RBF kernel was used, something ordinary least squares or logistic regression could not capture.

**Advantages:** effective in high-dimensional spaces (hundreds or thousands of predictors); extremely flexible via kernels.

**Drawbacks**

- Computationally intensive on large datasets, since every additional observation adds potential support vectors.
- Less interpretable: you can visualize the boundary, but the meaning of individual coefficients is hard to explain.
- Not inherently probabilistic: SVMs classify observations directly and do not give probabilities by default (you can add them through calibration).

SVMs are most useful when **prediction accuracy** is the goal, not causal interpretation.

> **In plain words.** Draw the widest possible street between the two classes. Only the houses touching the curb, the support vectors, decide where the street runs.

> **Check yourself.** What does a kernel let an SVM do?
>
> *Answer: fit a nonlinear boundary. It acts as if the data were mapped into a higher-dimensional space where a straight boundary works, without computing that transformation explicitly.*

## 7. Unsupervised learning: clustering

Every model so far (OLS, elastic net, random forest, SVM) is **supervised**: there is an outcome Y. In clustering there is **no outcome**. The goal is to uncover natural groupings, or latent structure, by finding which observations are similar on their features.

### Two families of methods

**K-means clustering**

- Assigns each observation to one of K clusters.
- Minimizes the within-cluster variance: the distance between points and their cluster centroid (center).
- You must choose K ahead of time. This is a major limitation, since the number of clusters is user-defined.

```latex
\min_{C_1,\dots,C_K}\; \sum_{k=1}^{K}\sum_{i \in C_k}\lVert x_i - \mu_k \rVert^2, \qquad \mu_k = \text{centroid of cluster } k
```

**Hierarchical clustering**

- *Agglomerative* (bottom-up): every point starts as its own cluster and clusters merge progressively.
- *Divisive* (top-down): all points start together and are split recursively.
- Produces a tree called a **dendrogram** showing how clusters form at different similarity levels.

Unlike supervised learning, there is no clearly correct answer. The clusters are interpretive: you must decide whether they make substantive sense.

### Cluster validation

After clustering, check whether the clusters are meaningful or just artifacts of the algorithm. The lecture names three approaches:

| Approach | Uses | Measures | How to read it |
| --- | --- | --- | --- |
| Internal | Only the clustering results | **Silhouette width**: how similar an observation is to its own cluster vs. others. **Dunn index**: distance between clusters relative to cluster size | Silhouette near 1 means well-separated clusters; higher Dunn is better |
| External | Known reference labels (if you have them) | **Adjusted Rand Index (ARI)** | Quantifies agreement between your clusters and the known labels |
| Stability | Resampling (bootstrap) | Whether clusters persist across random samples | Stable clusters are reproducible |

In applied research, do not stop at "the algorithm found three clusters." Check that they are **distinct, reproducible, and substantively interpretable**.

### The lecture's k-means coding example (and its warning)

The R code: set a seed for reproducibility; generate 300 observations; draw two independent variables X1 and X2 from a standard normal distribution (a round blob centered at zero); put them in a data frame; run kmeans() with 3 centers; append the cluster labels to the data; plot with ggplot2.

```r
set.seed(123)
n <- 300
X1 <- rnorm(n)
X2 <- rnorm(n)
cluster_data <- data.frame(X1, X2)

kmeans_model <- kmeans(cluster_data, centers = 3)
cluster_data$cluster <- factor(kmeans_model$cluster)

ggplot(cluster_data, aes(x = X1, y = X2, color = cluster)) +
  geom_point(size = 3, alpha = 0.6) +
  labs(title = "K-means Clustering", x = "X1", y = "X2") +
  theme_minimal()
```

The plot shows three clusters (green, pink, blue). **But they are not meaningful.** The data are two random draws centered at zero, so the truth is a single cluster. The lesson: k-means will always find clusters, even in pure noise, so you must validate them and ask whether they make substantive sense.

&#91;embedded content: k-means on pure noise · 3 clusters from 1 blob\]

The lecture's demo as a picture: the colored regions are the algorithm's clusters, but the data have no real groups.

> **In plain words.** Clustering sorts observations into piles by similarity, with no right answer to check against, so you must judge whether the piles mean anything.

> **Check yourself.** Your k-means run returns three tidy clusters. Name two checks before you report them.
>
> *Answer: any two of internal validation (silhouette width near 1, Dunn index), stability across bootstrap resamples, external agreement via ARI if labels exist. Always ask too whether the clusters are substantively interpretable.*

## 8. Choosing a model: the lecture's comparison

The key takeaway: **choose the model that fits your goal, not just your data.**

| Method | Best for | Strengths | Limitations |
| --- | --- | --- | --- |
| Elastic net | Linear relationships needing regularization and feature selection | Interpretable; works well with many correlated predictors | Assumes a linear form |
| Random forest | Nonlinear relationships and complex interactions | Flexible, powerful; excellent for exploratory analysis | Less interpretable |
| SVM | High-dimensional data and complex classification boundaries | Strong performance | Computationally heavier; less transparent |
| Clustering (unsupervised) | Discovering groups when there is no outcome | Reveals hidden typologies | No single correct answer; K must be chosen (k-means); needs validation |

&#91;embedded content: which method fits my goal · decision flow\]

The table above as a decision path: the first question separates supervised from unsupervised, the second separates interpretation from raw prediction.

- If you care about **inference or interpretability**, use regularized regression.
- If you care about **pure predictive power**, random forests or SVMs will generally outperform it, as would neural networks (not covered in this lecture; they belong in a machine learning course).
- Always evaluate properly: train/test splits, cross-validation, and out-of-sample metrics.

> **Check yourself.** You must explain to a policy audience which factors matter, using many correlated indicators. Which method fits best?
>
> *Answer: elastic net. It handles many correlated predictors, selects features, and stays interpretable. A random forest or SVM would likely predict well but explain less.*

## 9. Course materials: code tutorials and practice problems

These come from your Week 13 folder, not the video. They tie the lecture's prediction ideas to causal inference.

### Code tutorial 13.1: potential outcomes and selection bias

Every unit has two potential outcomes, Y(1) if treated and Y(0) if untreated, but we only ever observe one. This is the fundamental problem of causal inference: the individual effect is unobservable.

```latex
\tau_i = Y_i(1) - Y_i(0), \qquad \text{SATE} = \frac{1}{n}\sum_{i=1}^{n}\tau_i, \qquad \text{PATE} = \mu_1 - \mu_0
```

- **SATE** (sample average treatment effect): the true average effect in *this* sample.
- **PATE** (population average treatment effect): the true average effect in the population.
- **Randomization** makes the difference in means an unbiased estimator: across 5,000 simulated random assignments the estimation error is centered on zero.
- **Selection bias** (Section 4 of the tutorial): if units with high Y(1) select *into* treatment, the naive treated-vs-control difference overstates the true effect. The gap between the naive difference and the truth is selection bias.

The fundamental problem as a table: for every unit, one of the two potential outcomes is always missing, so the individual effect can never be computed.

| Unit | Treated? | Y(0) | Y(1) | Effect = Y(1) - Y(0) |
| --- | --- | --- | --- | --- |
| A | Yes | ? (missing) | observed | ? |
| B | No | observed | ? (missing) | ? |
| C | Yes | ? (missing) | observed | ? |
| D | No | observed | ? (missing) | ? |

> **Check yourself.** Why does random assignment let the difference in means recover the average effect even though every individual effect is unobservable?
>
> *Answer: randomization makes the treated and control groups equal on average in everything else, observed or not, so the control group stands in for what the treated would have looked like untreated.*

### Code tutorial 13.2: prediction with train/test splits

1. **Hit classifier (IMDB movies).** Define hit = revenue at least twice the budget. Split 70% train / 30% test, fit a logistic regression of hit on budget, runtime and vote average, predict on the test set (cutoff 0.5), and build a confusion matrix.
2. **Accuracy vs. baseline.** Compare accuracy with the share of the most common class. A model that barely beats "always predict the majority class" is not adding much (the same trap as the 95%-peace example).
3. **Regression (Gapminder, 2007).** Predict life expectancy from log GDP per capita with three models: m1 (log GDP), m2 (adds continent), m3 (a degree-5 polynomial interacted with continent, built as overfitting bait). A stratified split by continent keeps small groups (Oceania has only 2 countries) in both sets.
4. **The punchline.** In-sample RMSE always falls as the model grows, but out-of-sample RMSE shows the truth: m3 memorizes the training data (low bias, high variance) and pays for it on the test set.

```latex
\text{RMSE} = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(y_i - \hat{y}_i)^2}
```

### Practice problems: worked examples

**Problem 1 (metrics).** Held-out data: y = {2, 6, 7, 5}, predictions = {3, 5, 6, 6}, mean of y = 5.

- Errors (y - prediction): -1, 1, 1, -1. Squared: 1, 1, 1, 1. So SSR = 4 and MSE = 4/4 = 1.
- TSS = (2-5)^2 + (6-5)^2 + (7-5)^2 + (5-5)^2 = 9 + 1 + 4 + 0 = 14.

```latex
R^2 = 1 - \frac{4}{14} = \frac{10}{14} \approx 0.714
```

- Interpretation: the model explains about 71% of the variation in the held-out outcomes.

**Problem 2 (selection bias).** Naive difference = 80 - 60 = 20. The true effect is 8, so the gap is 20 - 8 = 12. That gap is **selection bias**: adopters differ from non-adopters in ways (high expected benefit) that affect Y even without the program.

**Where the other problems are covered in this packet**

| Problem | Topic | See |
| --- | --- | --- |
| 3 | Ridge vs. lasso penalties; alpha and lambda | Section 4 |
| 4 | RMSE vs. MSE; test error vs. training error | Sections 3 and 9 |
| 5, 7 | Under/overfitting, bias-variance; lambda going to 0 or infinity | Section 4 |
| 6, 9 | Randomization, potential outcomes | Section 9 (tutorial 13.1) |
| 8 | Roles of training, validation, testing sets | Section 2 |
| 10 | Prediction vs. causal inference | Section 1 |

**Quick answers for problems 5 and 7.** Underfitting: the model is too simple (high bias, low variance). Overfitting: too flexible, fits noise (low bias, high variance). As lambda goes to 0 the fit approaches OLS; as lambda goes to infinity all penalized coefficients shrink toward zero (an intercept-only model). Lambda is tuned on validation data because training error always favors less penalty.

### Formula cheat sheet

One place to review every quantity from this week.

| Idea | In short | Better when |
| --- | --- | --- |
| [R-squared](#mb2x3qhfd18.5716) | 1 - SSR / TSS | Higher, but it measures fit, not forecasting |
| [MSE](#mb2x3qhfd18.6743) | average of (y - prediction)^2 | Lower |
| [RMSE](#mb2x3qhfd18.6743) | square root of MSE | Lower; same units as y |
| [Accuracy](#mb2x3qhfd18.7428) | correct / total | Higher; weak for rare events |
| [Precision](#mb2x3qhfd18.8017) | TP / (TP + FP) | Higher: fewer false alarms |
| [Recall](#mb2x3qhfd18.8017) | TP / (TP + FN) | Higher: fewer misses |
| [F1](#mb2x3qhfd18.8017) | 2 × precision × recall / (precision + recall) | Higher: balances both |
| [Ridge penalty](#mb2x3qhfd18.10685) | sum of squared coefficients | Shrinks, never zeroes |
| [Lasso penalty](#mb2x3qhfd18.11139) | sum of absolute coefficients | Can zero out coefficients |
| [Elastic net](#mb2x3qhfd18.9822) | OLS loss + lambda \[alpha × L1 + (1 - alpha) × L2\] | Many or correlated predictors |

## Sources

- Lecture video: "lecture 13 01" (methods\_lectures, [YouTube](https://www.youtube.com/watch?v=R1tJj9HPi8A)), transcript read in the built-in browser.
- Your course files: week\_13.pdf, code\_tutorial\_13\_1.R, code\_tutorial\_13\_2.R, practice\_quiz\_13.pdf (Week 13 folder).

**Transcript caveats.** The YouTube transcript is auto-generated and contains errors; I corrected the testing share (70/15/15), the 95%/5% peace-war split, and the equation wording against your slides. Worth double-checking anything you plan to cite verbatim against the video.

## Glossary of methods and techniques

Plain-language definitions of every method and procedure named in the lecture. Each method name links back to the section that explains it in full.

| Method | What it is | Use it when |
| --- | --- | --- |
| [Training / validation / testing split](#mb2x3qhfd18.3494) | Randomly dividing the data into a set to fit the model, a set to tune its settings, and a held-out set for the final score. | Building any predictive model, so scores stay honest |
| [K-fold cross-validation](#mb2x3qhfd18.3494) | Splitting the data into K folds, training on K - 1 of them, validating on the remaining fold, repeating until every fold has been held out, then averaging the scores. | Data are limited, or you are tuning hyperparameters |
| [Hyperparameter tuning](#mb2x3qhfd18.11623) | Trying different settings (such as lambda, alpha or the number of trees) and keeping the combination with the best validation score. | Before the final test-set evaluation |
| [OLS (ordinary least squares)](#mb2x3qhfd18.10343) | Regression that picks coefficients to minimize the sum of squared residuals. | You want a simple baseline; it struggles with many correlated predictors |
| [Regularization](#mb2x3qhfd18.9556) | Adding a penalty for large coefficients to the loss, so the model stays simpler and overfits less. | You have many predictors, correlated predictors or a small sample |
| [Ridge penalty (L2)](#mb2x3qhfd18.10685) | A penalty equal to the sum of the squared coefficients. It shrinks every coefficient toward zero but never exactly to zero. | Predictors are correlated and you want to keep them all |
| [Lasso penalty (L1)](#mb2x3qhfd18.11139) | A penalty equal to the sum of the absolute values of the coefficients. It can shrink some coefficients exactly to zero, which drops those variables. | You want automatic variable selection |
| [Elastic net](#mb2x3qhfd18.9822) | Regression that applies a mix of the ridge and lasso penalties: alpha sets the mix and lambda sets the overall strength. | Data are high-dimensional or correlated and you care about prediction |
| [Adjusted R-squared](#mb2x3qhfd18.5716) | R-squared reduced for each added predictor, so useless predictors no longer raise it automatically. | Comparing models with different numbers of predictors |
| [Confusion matrix](#mb2x3qhfd18.8017) | A 2 × 2 table of actual vs. predicted classes (true and false positives and negatives) from which accuracy, precision and recall are computed. | Judging a classifier, especially for rare events |
| [Decision tree](#mb2x3qhfd18.13273) | A model that repeatedly splits the data with yes/no questions about a predictor until each group is fairly uniform. | It is the building block of a random forest |
| [Bootstrap sample (bagging)](#mb2x3qhfd18.13273) | A random draw from the data, with replacement, used to train one tree. | Building a random forest |
| [Random forest](#mb2x3qhfd18.13273) | An ensemble of many trees, each trained on its own bootstrap sample and using random predictors at each split; predictions are averaged (regression) or voted (classification). | Relationships are nonlinear or involve interactions |
| [Variable importance plot](#mb2x3qhfd18.13273) | A chart ranking predictors by how much they contribute to a forest's predictions. | You want to know which features matter most for prediction |
| [Partial dependence plot](#mb2x3qhfd18.13273) | A chart showing how the predicted outcome changes with one predictor while averaging over the others. | You want to see the shape of one predictor's effect on predictions |
| [Support vector machine (SVM)](#mb2x3qhfd18.14946) | A classifier that finds the hyperplane separating the classes with the widest possible margin; the closest points are the support vectors. | Many predictors or complex class boundaries |
| [Kernel](#mb2x3qhfd18.14946) | A shortcut that lets an SVM fit curved boundaries without explicitly transforming the features. Common kernels: linear, polynomial, radial basis function (RBF). | A straight boundary cannot separate the classes |
| [K-means clustering](#mb2x3qhfd18.17277) | Sorts observations into K clusters by minimizing the distance between points and their cluster center. You must choose K first. | You want groups and have no outcome variable |
| [Hierarchical clustering](#mb2x3qhfd18.17277) | Builds clusters step by step, either merging points bottom-up or splitting top-down, and draws the result as a tree called a dendrogram. | You do not want to fix the number of clusters in advance |
| [Silhouette width](#mb2x3qhfd18.18152) | Compares how close an observation is to its own cluster with how close it is to other clusters. Near 1 means well separated. | Checking clusters using only the clustering results |
| [Dunn index](#mb2x3qhfd18.18152) | The distance between clusters relative to the size of the clusters. Higher is better. | Checking clusters using only the clustering results |
| [Adjusted Rand Index (ARI)](#mb2x3qhfd18.18152) | A score for how well your clusters agree with known labels, corrected for chance agreement. | You have reference labels to compare against |
| [Stability validation](#mb2x3qhfd18.18152) | Re-running the clustering on resampled data and checking whether the same clusters appear. | Testing whether clusters are reproducible |
| [Randomization (random assignment)](#mb2x3qhfd18.21342) | Assigning units to treatment by chance, so the groups are alike on average and the difference in means estimates the causal effect without bias. | You can run an experiment and want a causal estimate |
| [Stratified split](#mb2x3qhfd18.22267) | Sampling within groups (such as continent) so every group appears in both the training and test sets. | A small group could vanish from the training data by chance |

## Quick reference quiz cheat sheet

Cover the answer column, say each answer out loud, then check. Anything you miss goes back in the pile for tomorrow.

| Topic | Quick question | Answer |
| --- | --- | --- |
| [Forecasting vs. causal](#mb2x3qhfd18.1693) | What does forecasting optimize? | Predictive accuracy (fit) on unseen data |
| [Forecasting vs. causal](#mb2x3qhfd18.1693) | What does causal inference optimize? | Identification: an unbiased estimate of a causal effect |
| [Forecasting vs. causal](#mb2x3qhfd18.1693) | Does a 95%-accurate turnout model reveal a mailer's effect? | No. Prediction is not causation |
| [Data splits](#mb2x3qhfd18.3494) | Roles of [training, validation, testing](#mb2x3qhfd18.37269) | Fit the model, tune hyperparameters, give the final honest score |
| [Data splits](#mb2x3qhfd18.3494) | Typical [split](#mb2x3qhfd18.37269)? | 70-80% training, 10-15% validation, 10-15% testing |
| [Data splits](#mb2x3qhfd18.3494) | When use [k-fold cross-validation](#mb2x3qhfd18.37488)? | Limited data: train on K - 1 folds, validate on 1, repeat, average |
| [Data splits](#mb2x3qhfd18.3494) | Why never tune on the test set? | It becomes part of tuning, so the final score is too optimistic |
| [Metrics](#mb2x3qhfd18.5716) | R-squared formula and its catch | 1 - SSR / TSS; always rises with more predictors; measures fit, not forecasting |
| [Metrics](#mb2x3qhfd18.6743) | MSE vs. RMSE | MSE = average squared error; RMSE = its square root, in the units of y |
| [Metrics](#mb2x3qhfd18.7428) | When is accuracy misleading? | Rare events: always predicting "peace" scores 95% and finds no wars |
| [Metrics](#mb2x3qhfd18.8017) | Precision | TP / (TP + FP): of predicted positives, how many were right |
| [Metrics](#mb2x3qhfd18.8017) | Recall | TP / (TP + FN): of actual positives, how many were caught |
| [Metrics](#mb2x3qhfd18.8017) | F1 | Harmonic mean of precision and recall: 2PR / (P + R) |
| [Elastic net](#mb2x3qhfd18.10685) | Ridge vs. lasso | [Ridge (L2)](#mb2x3qhfd18.38298) shrinks but never zeroes; [lasso (L1)](#mb2x3qhfd18.38501) can zero out coefficients |
| [Elastic net](#mb2x3qhfd18.11623) | What does alpha control? | The ridge-lasso mix: 0 = ridge, 1 = lasso, between = [elastic net](#mb2x3qhfd18.38711) |
| [Elastic net](#mb2x3qhfd18.11623) | What happens as lambda rises? | More shrinkage: bias up, variance down |
| [Elastic net](#mb2x3qhfd18.9556) | When use it? | Many or correlated predictors, p larger than n, want feature selection |
| [Elastic net](#mb2x3qhfd18.11623) | How are alpha and lambda chosen? | [Cross-validation](#mb2x3qhfd18.37488): pick the pair with the lowest validation error |
| [Random forest](#mb2x3qhfd18.13273) | Three ingredients | [Bootstrap samples](#mb2x3qhfd18.39486), random predictor subset at each split, average or vote |
| [Random forest](#mb2x3qhfd18.13273) | How do you interpret one? | [Variable importance plots](#mb2x3qhfd18.39859) and [partial dependence plots](#mb2x3qhfd18.40029) |
| [SVM](#mb2x3qhfd18.14946) | Core idea | The [hyperplane](#mb2x3qhfd18.40226) with the widest margin; support vectors set its position |
| [SVM](#mb2x3qhfd18.14946) | What is a [kernel](#mb2x3qhfd18.40442)? | A shortcut for nonlinear boundaries: linear, polynomial or RBF |
| [SVM](#mb2x3qhfd18.14946) | Drawbacks | Heavy on large data, hard to interpret, no probabilities by default |
| [Clustering](#mb2x3qhfd18.17277) | What must you choose for [k-means](#mb2x3qhfd18.40662)? | K, ahead of time; it minimizes within-cluster variance |
| [Clustering](#mb2x3qhfd18.17277) | [Hierarchical clustering](#mb2x3qhfd18.40858) | Agglomerative (bottom-up) or divisive (top-down); shown as a dendrogram |
| [Clustering](#mb2x3qhfd18.18152) | How do you validate clusters? | [Silhouette](#mb2x3qhfd18.41080) (near 1 is good), [Dunn index](#mb2x3qhfd18.41278), [ARI](#mb2x3qhfd18.41431) (if labels), [stability](#mb2x3qhfd18.41598) by resampling |
| [Clustering](#mb2x3qhfd18.19017) | The lecture's warning | K-means finds clusters even in pure noise |
| [Causal inference](#mb2x3qhfd18.21342) | Fundamental problem | Only one potential outcome per unit is ever observed |
| [Causal inference](#mb2x3qhfd18.21342) | Why [randomize](#mb2x3qhfd18.41756)? | Groups are equal on average, so difference in means is unbiased |
| [Causal inference](#mb2x3qhfd18.23342) | Selection bias in practice problem 2 | Naive 80 - 60 = 20 vs. true 8: bias = 12 |

### Numbers worth remembering

| Example | Result |
| --- | --- |
| Practice problem 1: MSE | 4 / 4 = 1 |
| Practice problem 1: R-squared | 1 - 4 / 14 = 10 / 14 ≈ 0.714 |
| Extra example: precision, recall, F1 | 0.75, 0.60, ≈ 0.667 |
| Extra example: accuracy | 97%, even though 2 of 5 wars were missed |
| Lecture: GDP growth model R-squared | 0.82 means fit, not forecast accuracy |

## Answer key: Week 13 practice problems

Worked solutions to the ten problems in the Week 13 practice quiz (Causal Inference and Prediction). This key was worked out from the lecture and course materials, not copied from the instructor's posted key, so check it against the posted key. Attempt each problem first, then compare.

| # | Topic | Answer at a glance |
| --- | --- | --- |
| 1 | MSE, SSR, TSS, R-squared | MSE = 1, SSR = 4, TSS = 14, R-squared = 5/7 ≈ 0.714 |
| 2 | Naive difference, selection bias | Naive difference = 20; selection bias = 20 − 8 = 12 |
| 3 | Ridge, lasso, elastic net | Lasso zeroes coefficients (variable selection); alpha = mix, lambda = strength |
| 4 | RMSE, in- vs. out-of-sample | RMSE = √MSE; test error is larger; a huge gap means overfitting |
| 5 | Underfitting vs. overfitting | Underfit = high bias; overfit = high variance |
| 6 | Why randomization works | Treatment is independent of potential outcomes, so groups are equal in expectation |
| 7 | Role of lambda | λ → 0 gives OLS; λ → ∞ gives the intercept-only model; tune on validation data |
| 8 | Train / validation / test | Test set used to choose a model is no longer an honest estimate |
| 9 | Fundamental problem of causal inference | Only one potential outcome is ever observed |
| 10 | Prediction vs. causation | Accuracy says nothing about what would happen under a different mailer decision |

### Problem 1: MSE, SSR, TSS, and R-squared

**Setup.** Residual = actual minus predicted. Build one table, then everything follows.

| i | y | ŷ | y − ŷ | (y − ŷ)² | y − ȳ | (y − ȳ)² |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 2 | 3 | −1 | 1 | −3 | 9 |
| 2 | 6 | 5 | 1 | 1 | 1 | 1 |
| 3 | 7 | 6 | 1 | 1 | 2 | 4 |
| 4 | 5 | 6 | −1 | 1 | 0 | 0 |
| Sum |  |  |  | 4 |  | 14 |

**(a)** The average squared miss:

```latex
\text{MSE} = \frac{1}{n}\sum_{i=1}^{n}(y_i - \hat{y}_i)^2 = \frac{4}{4} = 1
```

**(b)** SSR is the model's total squared error; TSS is the total squared error of always guessing the mean:

```latex
\text{SSR} = 4, \qquad \text{TSS} = 14, \qquad R^2 = 1 - \frac{\text{SSR}}{\text{TSS}} = 1 - \frac{4}{14} = \frac{5}{7} \approx 0.714
```

**(c)** The model explains about 71% of the variation in y across these 4 held-out observations.

> **Watch out:** Squaring comes before summing. The raw residuals add to 0 (−1 + 1 + 1 − 1), which would give a meaningless MSE of 0. Also, MSE = SSR / n, so they are related but not the same number.

### Problem 2: Naive difference and selection bias

**(a)** Naive difference = 80 − 60 = **20**.

**(b)** The gap between the naive difference and the true effect is **selection bias**. Adopters differ from non-adopters in ways that affect Y even without the program, because municipalities with high expected benefit chose to adopt. The naive difference mixes the true effect with that pre-existing gap:

```latex
\underbrace{20}_{\text{naive difference}} = \underbrace{8}_{\text{true ATE}} + \underbrace{12}_{\text{selection bias}}
```

In potential-outcomes terms, selection bias is the difference in the groups' untreated outcomes:

```latex
\text{Selection bias} = E[Y_i(0) \mid D_i = 1] - E[Y_i(0) \mid D_i = 0]
```

The naive estimate of 20 overstates the true effect of 8 by 12.

### Problem 3: Ridge, lasso, and elastic net

Penalty terms (each is added to the squared-error loss and multiplied by lambda):

```latex
\text{Ridge (L2): } \lVert\beta\rVert_2^2 = \sum_{j=1}^{p}\beta_j^2 \qquad\qquad \text{Lasso (L1): } \lVert\beta\rVert_1 = \sum_{j=1}^{p}|\beta_j|
```

**(a)** **Lasso** can set coefficients exactly to zero. The L1 penalty has a corner at zero, so the best fit can land exactly on it. Practical task: **automatic variable selection**, keeping the strongest predictors and dropping weak ones. Ridge only shrinks coefficients toward zero without reaching it.

**(b)** Elastic net combines both penalties:

```latex
\text{OLS loss} + \lambda\left[\alpha\,\lVert\beta\rVert_1 + (1-\alpha)\,\lVert\beta\rVert_2^2\right]
```

- **alpha** controls the mix: alpha = 1 is lasso, alpha = 0 is ridge, values between are elastic net.
- **lambda** controls the overall penalty strength: lambda = 0 is plain OLS, and a large lambda shrinks coefficients hard.

### Problem 4: RMSE and in-sample vs. out-of-sample error

**(a)** RMSE is the square root of MSE:

```latex
\text{RMSE} = \sqrt{\text{MSE}}
```

Analysts prefer it because it is in the **same units as y** (MSE is in squared units), so it reads as a typical prediction miss.

**(b)** The model is fit to the training data, so it fits the real pattern (signal) **and** some of that sample's random quirks (noise). The noise it fit lowers training error but does not carry over to new data, so training error is optimistically low and test error is typically larger. An **enormous gap signals overfitting**: the model memorized the training set instead of learning patterns that generalize.

### Problem 5: Underfitting and overfitting

- **Underfitting:** the model is too simple to capture the real pattern. It has **high bias** (systematically off) and low variance, and error is high on both training and test data.
- **Overfitting:** the model is too flexible and fits noise along with signal. It has **low bias** but **high variance** (predictions change a lot with a different sample), with low training error and high test error.

### Problem 6: Why randomization makes difference-in-means unbiased

Random assignment makes treatment independent of the potential outcomes, so the treated and control groups are **equal in expectation on everything**, both observed and unobserved characteristics. That means the control group's average outcome is a valid stand-in for what the treated group would have had without treatment:

```latex
E[Y_i(0) \mid D_i = 1] = E[Y_i(0) \mid D_i = 0] \quad\Rightarrow\quad E[\bar Y_{\text{treated}} - \bar Y_{\text{control}}] = \text{ATE}
```

Selection bias is zero, so the difference in means is unbiased for the average treatment effect. What randomization equalizes: **all pre-treatment characteristics and the untreated potential outcomes** across the two groups.

### Problem 7: The role of lambda

**(a)** As lambda → 0 the penalty vanishes, so the fit approaches **ordinary least squares (OLS)**: unrestricted coefficients, best training fit, risk of overfitting.

**(b)** As lambda → ∞ the penalty dominates and the coefficients are shrunk to zero (toward zero for ridge, exactly zero for lasso). The model approaches the **intercept-only model**, which predicts the mean of y for everyone and underfits.

**(c)** Training error can only go down as lambda shrinks (the penalty just adds a constraint), so minimizing it would always choose lambda = 0, the most overfit model. A **validation set** (or cross-validation) measures performance on data the model was not fit to, so it picks the lambda that balances bias and variance.

### Problem 8: Training, validation, and testing sets

- **Training set:** used to **fit** the model's parameters.
- **Validation set:** used to **tune** hyperparameters (like lambda or alpha) and **choose among models**.
- **Test set:** used **once, at the end**, to report an honest estimate of out-of-sample performance.

**The error:** using test-set performance to choose among models leaks information from the test set into the modeling decisions (**data leakage**). The test set is then no longer untouched, so its performance estimate is **optimistically biased**, because you picked the model that happened to do best on those particular observations.

### Problem 9: The fundamental problem of causal inference

- **Y\_i(1)** is unit i's outcome **if treated**.
- **Y\_i(0)** is unit i's outcome **if not treated**.
- The individual treatment effect is the difference:

```latex
\tau_i = Y_i(1) - Y_i(0)
```

For any unit we observe only one of the two, because it is either treated or not: the observed outcome is Y\_i = D\_i·Y\_i(1) + (1 − D\_i)·Y\_i(0). The other is a **counterfactual** that never happens, so **tau\_i can never be observed**. This is why we estimate averages (ATE) and rely on assumptions or randomization.

### Problem 10: Prediction vs. causal inference

A model that predicts turnout with 95% accuracy shows that features **correlate** with turnout in the data it saw. It does not show what would happen to turnout **if the campaign changed who gets a mailer**, which is a counterfactual question. The conclusion ignores that:

- Mailers may have been **targeted** at likely voters, so the model can predict turnout well from selection (for example, past voting history) without the mailer doing anything.
- Prediction needs only a stable pattern; causal inference needs a **comparison between treated and untreated outcomes for the same kind of unit**, which requires randomization or a credible identification strategy.
- High accuracy can also come largely from base rates, with no link to the mailer's effect.

Prediction answers "what will happen?" and causal inference answers "what would happen if we intervened?"
