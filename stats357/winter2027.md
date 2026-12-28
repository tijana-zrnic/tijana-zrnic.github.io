---
layout: course
title: STATS 357 / MS&E 330 — Reliability and Validity in Artificial Intelligence
permalink: /stats357/winter2027/
---

# STATS 357 / MS&E 330: Reliability and Validity in Artificial Intelligence

Tijana Zrnic, Stanford University, Winter 2027

---

## Announcements

- Welcome to STATS 357 / MS&E 330!

---

## Lectures

Mon/Wed 9:30am-10:50am, [McCullough 115](https://campus-map.stanford.edu/?id=04-490)

---

## Staff

Instructor: Tijana Zrnic

- Office hours: Mon 11am-12pm, [CoDa E248](https://campus-map.stanford.edu/?id=07-430)

Teaching assistant: Sarah Zhao

---

## Course description

This course examines the principles and methods required to make artificial intelligence (AI) systems reliable and scientifically sound. Topics include evaluation and benchmarking, notions of validity, distribution shift, predictive inference, AI-assisted statistical inference, data attribution, and beyond. Problem sets will involve both mathematical components and coding projects.

Prerequisites include mathematical maturity in probability, statistics, and optimization, and proficiency in Python.

---

## Syllabus

| Lecture | Date   | Topics                                                              | Reading            |
| ------- | ------ | ------------------------------------------------------------------- | ------------------ |
| 1       | Jan 4  | Benchmarks; Holdout method                                          | [1, Ch. 3 & 4]     |
| 2       | Jan 6  | Cross-validation; Bootstrap                                         | [1, Ch. 4; 2; 3]   |
| 3       | Jan 11 | Model selection & selection bias; Overfitting pt. 1: reward hacking | [1, Ch. 4 & 5; 4]  |
| 4       | Jan 13 | Overfitting pt. 2: benchmark contamination                          | [5]                |
|         | Jan 18 | MLK Day (no class)                                                  |                    |
| 5       | Jan 20 | Internal, external, & construct validity                            | [6; 7; 8]          |
| 6       | Jan 25 | _Frontier lecture_                                                  | TBD                |
| 7       | Jan 27 | Distribution shift                                                  | [9, Ch. 1 & 6; 10] |
| 8       | Feb 1  | Predictive inference; Conformal prediction                          | [11]               |
| 9       | Feb 3  | Predictive inference under distribution shift                       | [12; 13; 14]       |
| 10      | Feb 8  | Calibration                                                         | [15; 16; 17]       |
| 11      | Feb 10 | Multicalibration; Multiaccuracy                                     | [18; 19; 20]       |
|         | Feb 15 | Presidents' Day (no class)                                          |                    |
| 12      | Feb 17 | _Frontier lecture_                                                  | TBD                |
| 13      | Feb 22 | AI for science; Prediction-powered inference (PPI)                  | [21]               |
| 14      | Feb 24 | PPI pt. 2                                                           | [22; 23]           |
| 15      | Mar 1  | AI-assisted annotation and decision-making                          | [24; 25]           |
| 16      | Mar 3  | AI-assisted annotation and decision-making pt. 2                    | [26; 27]           |
| 17      | Mar 8  | Data attribution                                                    | [28; 29]           |
| 18      | Mar 10 | _Frontier lecture_                                                  | TBD                |

"Frontier lectures" will consist of student presentations of frontier papers related to the class topics.

[1] M. Hardt. [The Emerging Science of Machine Learning Benchmarks](https://mlbenchmarks.org). _Princeton University Press_, 2026.  
[2] S. Bates, T. Hasie, R. Tibshirani. [Cross-Validation: What Does It Estimate and How Well Does It Do It?](https://arxiv.org/abs/2104.00673) _Journal of the American Statistical Association (JASA)_, 2024.  
[3] S. Wager. [Cross-Validation, Risk Estimation, and Model Selection: Comment on a Paper by Rosset and Tibshirani](https://arxiv.org/abs/1909.11696). _Journal of the American Statistical Association (JASA)_, 2020.  
[4] L. Gao, J. Schulman, J. Hilton. [Scaling Laws for Reward Model Overoptimization](https://proceedings.mlr.press/v202/gao23h). _International Conference on Machine Learning (ICML)_, 2023.  
[5] Y. Oren, N. Meister, N. Chatterji, F. Ladhak, T. B. Hashimoto. [Proving Test Set Contamination in Black Box Language Models](https://arxiv.org/abs/2310.17623). _International Conference on Learning Representations (ICLR)_, 2024.  
[6] O. Salaudeen, A. Reuel, A. Ahmed, S. Bedi, Z. Robertson, S. Sundar, B. Domingue, A. Wang, S. Koyejo. [Measurement to Meaning: A Validity-Centered Framework for AI Evaluation](https://arxiv.org/abs/2505.10573). 2025.  
[7] M. Mancoridis, K. Vafa, B. Weeks, S. Mullainathan. [Potemkin Understanding in Large Language Models](https://arxiv.org/abs/2506.21521). _International Conference on Machine Learning (ICML)_, 2025.  
[8] J. D. Gaebler, C. Isley, C. Avery, S. Goel. [Reassessing the Role of Standardized Tests in University Admissions](https://5harad.com/papers/testing-debate.pdf). 2026.  
[9]  J. Quiñonero-Candela, M. Sugiyama, A. Schwaighofer, N. D. Lawrence. [Dataset Shift in Machine Learning](https://mitpress.mit.edu/9780262545877/dataset-shift-in-machine-learning/). _MIT Press_, 2008.  
[10] Z. Lipton, Y.-X. Wang, A. Smola. [Detecting and Correcting for Label Shift with Black Box Predictors](https://proceedings.mlr.press/v80/lipton18a.html). _International Conference on Machine Learning (ICML)_, 2018.  
[11] A. N. Angelopoulos, S. Bates. [A Gentle Introduction to Conformal Prediction and Distribution-Free Uncertainty Quantification](https://arxiv.org/abs/2107.07511). _Foundations and Trends in Machine Learning_, 2023.  
[12] I. Gibbs, E. J. Candès. [Adaptive Conformal Inference Under Distribution Shift](https://arxiv.org/pdf/2106.00170). _Advances in Neural Information Processing Systems (NeurIPS)_, 2021.  
[13] A. N. Angelopoulos, E. J. Candès, R. J. Tibshirani. [Conformal PID Control for Time Series Prediction](https://arxiv.org/abs/2307.16895). _Advances in Neural Information Processing Systems (NeurIPS)_, 2023.  
[14] R. F. Barber, E. J. Candès, A. Ramdas, R. J. Tibshirani. [Conformal Prediction Beyond Exchangeability](https://arxiv.org/abs/2202.13415). _Annals of Statistics (AoS)_, 2023.  
[15] C. Guo, G. Pleiss, Y. Sun, K. Q. Weinberger. [On Calibration of Modern Neural Networks](https://proceedings.mlr.press/v70/guo17a/guo17a.pdf). _International Conference on Machine Learning (ICML)_, 2017.  
[16] A. Kumar, P. Liang, T. Ma. [Verified Uncertainty Calibration](https://proceedings.neurips.cc/paper/2019/hash/f8c0c968632845cd133308b1a494967f-Abstract.html). _Advances in Neural Information Processing Systems (NeurIPS)_, 2019.  
[17] K. Tian, E. Mitchell, A. Zhou, A. Sharma, R. Rafailov, H. Yao, C. Finn, C. Manning. [Just Ask for Calibration: Strategies for Eliciting Calibrated Confidence Scores from Language Models Fine-Tuned with Human Feedback](https://aclanthology.org/2023.emnlp-main.330/). _Conference on Empirical Methods in Natural Language Processing (EMNLP)_, 2023.  
[18] U. Hebert-Johnson, M. Kim, O. Reingold, G. Rothblum. [Multicalibration: Calibration for the (Computationally-Identifiable) Masses](https://proceedings.mlr.press/v80/hebert-johnson18a.html?ref=https://githubhelp.com). _International Conference on Machine Learning (ICML)_, 2018.  
[19] M. Kim, A. Ghorbani, J. Zou. [Multiaccuracy: Black-Box Post-Processing for Fairness in Classification](https://dl.acm.org/doi/abs/10.1145/3306618.3314287). _AAAI/ACM Conference on AI, Ethics, and Society (AIES)_, 2019.  
[20] I. Gibbs, J. J. Cherian, E. J. Candès. [Conformal Prediction with Conditional Guarantees](https://academic.oup.com/jrsssb/article/87/4/1100/8058684?guestAccessKey=). _Journal of the Royal Statistical Society: Series B (JRSSB)_, 2025.  
[21] A. N. Angelopoulos, S. Bates, C. Fannjiang, M. I. Jordan, T. Zrnic. [Prediction-Powered Inference](https://www.science.org/doi/full/10.1126/science.adi6000). _Science_, 2023.  
[22] A. N. Angelopoulos, J. C. Duchi, T. Zrnic. [PPI++: Efficient Prediction-Powered Inference](https://arxiv.org/abs/2311.01453). _Annals of Applied Statistics (AoAS)_, 2026.  
[23] T. Zrnic, E. J. Candès. [Cross-Prediction-Powered Inference](https://www.pnas.org/doi/abs/10.1073/pnas.2322083121). _Proceedings of the National Academy of Sciences (PNAS)_, 2024.  
[24] A. P. Dawid, A. M. Skene. [Maximum Likelihood Estimation of Observer Error‐Rates Using the EM Algorithm](https://rss.onlinelibrary.wiley.com/doi/abs/10.2307/2346806). _Journal of the Royal Statistical Society: Series C (JRSSC)_, 1979.  
[25] E. J. Candès, A. Ilyas, T. Zrnic. [Probably Approximately Correct Labels](https://arxiv.org/abs/2506.10908). _International Conference on Machine Learning (ICML)_, 2026.  
[26] I. Gibbs, E. L. Han, R. J. Tibshirani, T. Zrnic. [Reliable AI-Assisted Decisions via Selective Auditing](https://arxiv.org/abs/2610.31662). 2026.  
[27] H. Mozannar, D. Sontag. [Consistent Estimators for Learning to Defer to an Expert](https://proceedings.mlr.press/v119/mozannar20b.html). _International Conference on Machine Learning (ICML)_, 2020.  
[28] P. W. Koh, P. Liang. [Understanding Black-box Predictions via Influence Functions](https://proceedings.mlr.press/v70/koh17a?ref=https://githubhelp.com). _International Conference on Machine Learning (ICML)_, 2017.  
[29] A. Ilyas, S. M. Park, L. Engstrom, G. Leclerc, A. Madry. [Datamodels: Predicting Predictions from Training Data](https://arxiv.org/abs/2202.00622). _International Conference on Machine Learning (ICML)_, 2022.

---

## Grading

If you are taking the class for a letter grade:  
Homework (40%): four biweekly problem sets with math and coding problems graded in an in-person grading session with the TA
Frontier lecture presentation (10%): one ~10 minute group presentation of a paper you will choose  
Final project (50%): group final project on a topic broadly related to the class

If you are taking the class for CR/NC, you don't have to do a frontier lecture presentation. Only homework and final project.

---

## Logistics

Homework and lecture slides will be distributed on Canvas. For homework submissions, we will use Gradescope. For Q&A and class-related discussions, we will use Ed.
