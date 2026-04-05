📘 Transformer-Based NER Evaluation on WikiANN
--
Overview
--
This project presents a comparative study of transformer-based models for Named Entity Recognition (NER) using the WikiANN dataset. The focus goes beyond standard performance metrics by incorporating robustness evaluation, statistical significance testing, interpretability, and failure case analysis.

The goal is to assess not only how well models perform, but also how reliable and stable they are under real-world conditions such as noisy inputs.
-- 
Models Evaluated: 
- BERT (baseline transformer)
- DistilBERT (lightweight distilled variant)
- ModernBERT (modern lightweight architecture)

Dataset:
- WikiANN (English subset)
- Token-level NER annotations
- Entity types include:
- PER (Person)
- ORG (Organization)
- LOC (Location)


Methodology:

The evaluation pipeline includes:

1. Data Preprocessing
Tokenization using transformer tokenizers
Alignment of token-level labels with subword tokens
Handling of special tokens and ignored labels (-100)
2. Model Training
Fine-tuning each model on WikiANN training data
Token classification head added on top of transformer encoders
Standard training configuration with evaluation per epoch
3. Evaluation Metrics
- Precision
- Recall
- F1 Score (primary metric)


Experimental Design
1. Statistical Testing
Paired t-tests conducted between model predictions
Used to determine whether performance differences are statistically significant
2. Bootstrap Confidence Intervals
Resampling-based estimation of metric variability
95% confidence intervals computed for F1 scores
3. Stress Testing
Noise injection into input text
Token perturbation experiments
Evaluation of model robustness under corrupted inputs
4. Failure Case Analysis
Manual inspection of incorrect predictions
Identification of common error patterns (e.g., boundary errors, label drift)
5. Interpretability
Token-level importance estimation using gradient-based saliency
Visualization of which tokens influence predictions the most

--

Results:
| Model      | Precision | Recall | F1 Score |
| ---------- | --------- | ------ | -------- |
| BERT       | ~0.896    | ~0.895 | ~0.896   |
| DistilBERT | ~0.888    | ~0.887 | ~0.888   |
| ModernBERT | ~0.683    | ~0.662 | ~0.671   |


Key Findings:
- BERT achieved the highest overall performance.
- DistilBERT performed competitively with a smaller model footprint.
- ModernBERT underperformed in this setup and showed instability under noisy inputs.

Statistical Validation:
 -All pairwise comparisons between models were statistically significant (p < 0.001).
- Bootstrap confidence intervals confirmed the reliability of observed performance differences.R
- Results indicate that performance gaps are not due to random variation.

Robustness Insights
- BERT maintained stable predictions under noise perturbations.
- DistilBERT showed moderate degradation under stress.
- ModernBERT exhibited significant performance drops when inputs were corrupted.

Interpretability Insights
- Token-level saliency revealed that models focus heavily on entity tokens.
- Entity words (e.g., names, locations) consistently had higher importance scores.
- Non-entity tokens contributed less to prediction decisions.
