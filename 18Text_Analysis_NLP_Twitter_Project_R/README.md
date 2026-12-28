# Identifying Negative Consumer Sentiment Toward Apple in Social Media Text

### Text Representation, Predictive Classification, and Decision-Oriented Feedback Screening

**Author:** Keman Xiang  
**Research area:** Marketing Analytics · Business Analytics · Data Science  
**Tools:** R, RStudio, R Markdown, statistical learning, natural language processing

## 1. Project Overview

Social media provides a timely source of consumer feedback about brands, products, pricing, and service experiences. This project examines how supervised text classification can identify negative Apple-related Twitter posts and help prioritize messages for human review.

The analysis integrates data auditing, exploratory text analysis, preprocessing, sparse feature engineering, model selection, held-out evaluation, model interpretation, and decision-oriented marketing analysis. It compares eight text representations and three classification algorithms using grouped cross-validation, evaluates the selected workflow on a reserved test set, and quantifies the trade-off between complaint detection and review workload.

**Full research report:** [0_Text_Analysis_Apple_Twitter_Sentiment_Research_Portfolio_Report.pdf](0_Text_Analysis_Apple_Twitter_Sentiment_Research_Portfolio_Report.pdf)

### Research Questions

1. How do stemming, unigram/bigram features, and count versus TF-IDF weighting affect negative-sentiment classification?
2. Which supervised learning model provides the strongest cross-validated performance, and how well does it generalize to held-out tweets?
3. How do classification thresholds influence negative-feedback detection, human review workload, and decision costs?

## 2. Data and Research Design

The empirical dataset is `tweets.csv`, containing 1,181 Apple-related tweets with the average sentiment ratings of five human annotators. The ratings range from -2 (strongly negative) to +2 (strongly positive).

The binary outcome identifies tweets with an average rating of -1 or below as negative. The comparison class includes all tweets with ratings above -1, encompassing mildly negative, neutral, and positive messages. Text-group identifiers preserve repeated or normalized-equivalent posts within the same partition and cross-validation fold.

|Partition|Tweets|Text groups|Negative|Comparison|Negative share|
|---|---|---|---|---|---|
|Full dataset|1,181|1,130|182|999|15.41%|
|Training|826|802|127|699|15.38%|
|Reserved test set|355|328|55|300|15.49%|

The project uses a group-aware 70/30 split and five grouped training folds. Vocabulary construction, feature weights, hyperparameter selection, and decision thresholds are learned from training evidence. The reserved test set provides the final assessment.

**Data provenance:** Supplied Twitter sentiment dataset associated with MIT OpenCourseWare's [The Analytics Edge, Unit 5.2: Turning Tweets into Knowledge](https://ocw.mit.edu/courses/15-071-the-analytics-edge-spring-2017/pages/text-analytics/turning-tweets-into-knowledge-an-introduction-to-text-analytics/). The supplied `Unit5_Twitter.pdf` documents the human annotation procedure. The source CSV has MD5 checksum `15d60df8e1e31cd062da4535a753eaf9`.

## 3. Analytical Workflow

The seven R Markdown notebooks form a sequential, reproducible analysis. Each stage contains statistical explanations, executable R code, output interpretation, and validation checks. The corresponding HTML files contain the completed results.

|Stage|R Markdown and completed HTML|Main input|Main output|
|---|---|---|---|
|01. Data audit|[01_data_audit.Rmd](01_data_audit.Rmd) · [HTML](https://kemanxiang.github.io/0_Portfolio_Projects/18Text_Analysis_NLP_Twitter_Project_R/outputs/html/01_data_audit.html)|`tweets.csv`|`audited_tweets.csv`, `split_manifest.csv`|
|02. Exploratory data analysis|[02_eda.Rmd](02_eda.Rmd) · [HTML](https://kemanxiang.github.io/0_Portfolio_Projects/18Text_Analysis_NLP_Twitter_Project_R/outputs/html/02_eda.html)|Audited data, split manifest|EDA tables and figures|
|03. Text preprocessing|[03_preprocessing.Rmd](03_preprocessing.Rmd) · [HTML](https://kemanxiang.github.io/0_Portfolio_Projects/18Text_Analysis_NLP_Twitter_Project_R/outputs/html/03_preprocessing.html)|Audited data, split manifest|`cleaned_tweets.csv`|
|04. Feature engineering|[04_feature_engineering.Rmd](04_feature_engineering.Rmd) · [HTML](https://kemanxiang.github.io/0_Portfolio_Projects/18Text_Analysis_NLP_Twitter_Project_R/outputs/html/04_feature_engineering.html)|Cleaned text|`feature_bundle.rds`|
|05. Modeling|[05_modeling.Rmd](05_modeling.Rmd) · [HTML](https://kemanxiang.github.io/0_Portfolio_Projects/18Text_Analysis_NLP_Twitter_Project_R/outputs/html/05_modeling.html)|Training data and feature pipeline|`model_bundle.rds`|
|06. Evaluation|[06_evaluation.Rmd](06_evaluation.Rmd) · [HTML](https://kemanxiang.github.io/0_Portfolio_Projects/18Text_Analysis_NLP_Twitter_Project_R/outputs/html/06_evaluation.html)|Fitted workflows and reserved data|`evaluation_bundle.rds`|
|07. Interpretation|[07_interpretation.Rmd](07_interpretation.Rmd) · [HTML](https://kemanxiang.github.io/0_Portfolio_Projects/18Text_Analysis_NLP_Twitter_Project_R/outputs/html/07_interpretation.html)|Evaluation evidence and fitted models|Model interpretation and marketing analysis|

### Stage-Level Findings

|Stage|Methods and analysis|Principal findings|
|---|---|---|
|01|Data integrity, label construction, duplicate-text grouping, grouped partitioning|1,181 valid observations; 182 negative tweets; 1,130 text groups; 14 repeated-text groups.|
|02|Word frequency, document prevalence, corrected log-odds, n-gram sparsity, exploratory marketing themes|Emotional words such as `freak` and `hate` are strongly associated with negative sentiment. Product-functionality references occur in 16.54% of negative posts versus 5.29% of comparison posts; price/value references occur in 7.09% versus 3.00%.|
|03|Unicode normalization, lowercase conversion, masking, negation preservation, stopword filtering, Snowball stemming|6,274 of 10,167 candidate training-token occurrences are retained; stemming reduces distinct lexical forms from 2,556 to 2,212 (13.46%).|
|04|Sparse document-term matrices, fold-specific vocabularies, unigram/bigram features, TF-IDF|Stemming increases unigram assessment coverage from 43.75% to 50.70% and reduces all-zero assessment rows from 93 to 76 across the five folds.|
|05|Five-fold grouped cross-validation, hyperparameter tuning, model and representation comparison|184 candidate workflows and 920 fold evaluations; random forest achieves the highest mean Average Precision (0.6164).|
|06|Reserved test evaluation, precision-recall and ROC analysis, calibration summaries, group bootstrap, fixed thresholds|Random forest achieves AP 0.5490 and ROC-AUC 0.7471. The recall-oriented threshold identifies 30 of 55 negative tweets.|
|07|Permutation importance, feature-removal sensitivity, error analysis, review-cost scenarios|Emotional vocabulary strongly influences predictions. Sparse feature coverage and ambiguous expressions contribute to errors; threshold choice determines review demand and missed-feedback risk.|

## 4. Methodology

### Text Representations

The project constructs eight feature specifications from three controlled design choices:

|Feature dimension|Alternatives|
|---|---|
|Lexical form|Surface words or Snowball-stemmed words|
|N-gram structure|Unigrams or unigrams plus adjacent bigrams|
|Feature weighting|Raw term counts or L2-normalized TF-IDF|

The minimum document frequency is 0.5% of the fold-specific analysis sample, rounded up. Deterministic preprocessing preserves negation and alphanumeric product identifiers, while boundary markers maintain valid word adjacency for bigrams. The fold-specific dictionaries and IDF weights are applied unchanged to the assessment observations.

### Supervised Learning

|Model|R package|Candidate workflows|
|---|---|---|
|Penalized logistic regression (elastic net)|`glmnet`|120|
|Classification and regression tree (CART)|`rpart`|32|
|Probability random forest|`ranger`|32|
|Total||184|

Average Precision (AP) is the primary selection metric given the low prevalence of negative sentiment. ROC-AUC, Brier score, precision, recall, F2, and grouped bootstrap intervals provide complementary evidence about ranking, probability quality, threshold-dependent decisions, and test-sample uncertainty.

## 5. Empirical Results

### Feature Representation and Model Selection

The matched cross-validation comparisons show a mean AP gain of **0.0298 from stemming** and **0.0046 from adding bigrams**. TF-IDF changes mean AP by -0.0162 relative to counts. Stemming improves AP in all 12 matched comparisons.

All three model-family winners use stemmed unigram-plus-bigram count features. The selected random forest has 300 trees, an mtry multiplier of 1, and minimum node size of 5. Its final training dictionary contains 295 features (272 unigrams and 23 bigrams).

### Held-Out Predictive Performance

|Model|Mean CV AP|Test AP|Test ROC-AUC|Test Brier score|
|---|---|---|---|---|
|**Random forest**|**0.6164**|**0.5490**|**0.7471**|**0.0990**|
|Penalized logistic regression|0.5922|0.5451|0.7362|0.1015|
|CART|0.4203|0.4180|0.6693|0.1063|
|Prevalence reference|0.1537|0.1549|0.5000|0.1309|

The selected random forest improves held-out AP by 0.3941 over the prevalence reference. Its 95% group-bootstrap AP interval is **0.4061–0.6809**, based on 1,000 resamples of holdout text groups. The paired AP difference against logistic regression is 0.0040 (95% interval: -0.0601 to 0.0671), supporting consideration of both models.

### Threshold Selection and Review Workload

The recall-oriented policy maximizes F2 using training out-of-fold predictions. Its selected threshold of 0.1697 is locked before testing.

|Random forest metric|Threshold 0.50|F2 threshold 0.1697|
|---|---|---|
|True positives|21|30|
|False negatives|34|25|
|False positives|7|50|
|True negatives|293|250|
|Precision|75.0%|37.5%|
|Recall|38.2%|54.5%|
|F2 score|0.423|0.500|
|Review flags|28|80|
|Review rate|7.9%|22.5%|

The recall-oriented policy captures nine additional negative tweets and requires 52 additional reviews. The conventional threshold provides higher precision and a smaller review queue. The choice depends on how a marketing team values feedback detection relative to review capacity.

## 6. Model Interpretation and Business Implications

Global random-forest permutation importance and feature-removal sensitivity identify `freak`, `hate`, and `stuff` as influential terms. Removing individual lexical features from training messages containing them reveals average signed probability responses of +52.4 percentage points for `freak` and +47.7 points for `hate` when comparing the original to the perturbed representation.

Error analysis shows that missed negative tweets tend to have weaker annotated negativity and fewer represented features. Context-dependent language also matters: an enthusiastic expression such as “freaking sick” can trigger a high negative score, while a technical complaint about phone signal may contain few strongly predictive terms.

The classifier supports three marketing applications:

- **Brand monitoring:** Prioritize posts for human review according to predicted negative-sentiment risk.
- **Consumer insight:** Examine product-functionality, pricing, and service-related themes to identify issues for investigation.
- **Operational decision support:** Set review thresholds according to team capacity and the cost of overlooking negative feedback.

A simple decision-loss function combines the cost per flagged review with the cost of a missed negative post:

```text
Loss = review cost × (TP + FP) + missed-feedback cost × FN
```

Based on the observed test confusion counts, the break-even missed-feedback-to-review-cost ratio is **52/9 = 5.78**. Under this illustrative cost model, the recall-oriented policy has lower loss when overlooking one negative tweet costs more than 5.78 times a review. This connects predictive performance with an explicit business decision.

## 7. Limitations and Future Research

- The historical, single-brand sample contains 1,181 posts; external validation on newer messages, other brands, and different platforms would clarify generalizability.
- Averaged human ratings and the -1 label threshold define the measured outcome. Alternative thresholds, ordinal sentiment models, and individual annotation data offer useful extensions.
- Sparse lexical features capture short-range context. Contextual embeddings, character n-grams, and probability calibration could improve performance on ambiguous or rare expressions.
- Group bootstrap intervals describe test-group sampling variation conditional on the fitted workflows. Additional development resampling could characterize model-selection uncertainty.
- The cost analysis assumes uniform review and missed-feedback costs. Actual reviewer time, complaint urgency, resolution, and consumer outcomes would support a richer economic evaluation.

## 8. Reproducibility

### Repository Layout

```text
project/
├── README.md
├── 0_Text_Analysis_Apple_Twitter_Sentiment_Research_Portfolio_Report.pdf
├── data/
│   └── tweets.csv
├── 01_data_audit.Rmd
├── 02_eda.Rmd
├── 03_preprocessing.Rmd
├── 04_feature_engineering.Rmd
├── 05_modeling.Rmd
├── 06_evaluation.Rmd
├── 07_interpretation.Rmd
└── outputs/
    ├── data/
    ├── tables/
    └── figures/
    └── pdf/
    └── html/
```

The `outputs/` directories are generated by the notebooks as needed. Use the current Stage 01 notebook that exports audited data and split IDs as CSV.

### Running the Analysis

1. Open the project directory in RStudio with R and Pandoc available.
2. Place the supplied `tweets.csv` in `data/` or the project root. For public repositories, confirm the dataset's redistribution permissions and protect identifiable content; local access to the source CSV is required to rerun the project.
3. Install the required packages in the R console:

```r
install.packages(c(
  "rmarkdown", "knitr", "ggplot2", "stringi", "tm", "SnowballC",
  "Matrix", "glmnet", "rpart", "ranger"
))
```

4. Knit the seven notebooks to HTML in numerical order, or run the following from the project root:

```r
notebooks <- c(
  "01_data_audit.Rmd",
  "02_eda.Rmd",
  "03_preprocessing.Rmd",
  "04_feature_engineering.Rmd",
  "05_modeling.Rmd",
  "06_evaluation.Rmd",
  "07_interpretation.Rmd"
)

for (file in notebooks) {
  rmarkdown::render(
    file, output_format = "html_document",
    envir = new.env(parent = globalenv())
  )
}
```

5. Open the generated HTML files in a browser. Each records the detailed methods, diagnostics, figures, and empirical results. The notebooks preserve observation IDs, split assignments, checksums, fixed random seeds, package information, and fitted feature pipelines to support reproducible analysis.

## 9. Selected References

- Agarwal, A., Xie, B., Vovsha, I., Rambow, O., & Passonneau, R. (2011). [Sentiment Analysis of Twitter Data](https://aclanthology.org/W11-0705/).
- Gentzkow, M., Kelly, B., & Taddy, M. (2019). [Text as Data](https://doi.org/10.1257/jel.20181020). *Journal of Economic Literature*, 57(3), 535–574.
- Tirunillai, S., & Tellis, G. J. (2014). [Mining Marketing Meaning from Online Chatter](https://doi.org/10.1509/jmr.12.0106). *Journal of Marketing Research*, 51(4), 463–479.
- Saito, T., & Rehmsmeier, M. (2015). [The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets](https://doi.org/10.1371/journal.pone.0118432). *PLOS ONE*, 10(3).
- Zou, H., & Hastie, T. (2005). [Regularization and Variable Selection via the Elastic Net](https://doi.org/10.1111/j.1467-9868.2005.00503.x). *Journal of the Royal Statistical Society: Series B*, 67(2), 301–320.
- Breiman, L. (2001). [Random Forests](https://doi.org/10.1023/A:1010933404324). *Machine Learning*, 45, 5–32.

## 10. Research Contribution

This project demonstrates an end-to-end application of text analytics, statistical learning, reproducible validation, and decision analysis to consumer-generated data. It provides empirical evidence on lexical representation choices, evaluates negative-sentiment detection under class imbalance, and translates classification errors into a measurable marketing review policy. The integrated workflow provides a foundation for research in computational marketing, consumer behavior, and data-driven business decision-making.
