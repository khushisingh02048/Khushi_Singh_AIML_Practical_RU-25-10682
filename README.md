# Introduction to Artificial Intelligence & Machine Learning: Practical File

**Name:** Khushi Singh  
**ERP:** RU-25-10682  
**Subject:** AIML Practical

## How to run
- Prolog (`.pl`): install SWI-Prolog, then `swipl filename.pl`. Exit with `halt.`
- Python (`.py`): `python filename.py`. Exp 28 needs `pip install matplotlib`.

## Unit 1: Introduction to AI and Intelligent Agents (CO1)

| Exp | Practical | File |
|---|---|---|
| 1 | Simple Knowledge Base (Student-Course Database) | `Unit1_Intro_AI_Agents/Exp01_knowledge_base.pl` |
| 2 | Arithmetic, Factorial and Fibonacci using Recursion | `Unit1_Intro_AI_Agents/Exp02_arithmetic_recursion.pl` |
| 3 | List Operations: append, reverse, member, length | `Unit1_Intro_AI_Agents/Exp03_list_operations.pl` |
| 4 | College Timetable Knowledge Base | `Unit1_Intro_AI_Agents/Exp04_college_timetable.pl` |
| 5 | Student Performance Analysis using Rules | `Unit1_Intro_AI_Agents/Exp05_student_performance.pl` |
| 6 | Travel Route Recommendation System | `Unit1_Intro_AI_Agents/Exp06_route_recommendation.pl` |

## Unit 2: Problem Solving and Searching (CO2)

| Exp | Practical | File |
|---|---|---|
| 7 | Breadth First Search (Shortest Path) | `Unit2_Problem_Solving_Searching/Exp07_bfs.pl` |
| 8 | Depth First Search on a State-Space Tree | `Unit2_Problem_Solving_Searching/Exp08_dfs.pl` |
| 9 | Hill Climbing for Numerical Optimization | `Unit2_Problem_Solving_Searching/Exp09_hill_climbing.pl` |
| 10 | Blocks World: validate stacking using predicates | `Unit2_Problem_Solving_Searching/Exp10_blocks_world.pl` |
| 11 | Water Jug Problem using State-Space Search | `Unit2_Problem_Solving_Searching/Exp11_water_jug.pl` |
| 12 | Game Playing Agent (Minimax, Adversarial Search) | `Unit2_Problem_Solving_Searching/Exp12_tic_tac_toe.pl` |

## Unit 3: Knowledge Representation and Reasoning (CO3)

| Exp | Practical | File |
|---|---|---|
| 13 | Rule-based Expert System (Disease and Car Fault Diagnosis) | `Unit3_Knowledge_Representation/Exp13_expert_system.pl` |
| 14 | University Course Advisory Expert System | `Unit3_Knowledge_Representation/Exp14_course_advisor.pl` |
| 15 | Resolution Principle and Unification in FOL | `Unit3_Knowledge_Representation/Exp15_resolution.pl` |
| 16 | Semantic Network with Forward and Backward Chaining | `Unit3_Knowledge_Representation/Exp16_chaining_semantic_net.pl` |
| 17 | Legal Eligibility Checker and Prior/Conditional/Posterior Probability | `Unit3_Knowledge_Representation/Exp17_eligibility_probability.py` |
| 18 | Bayes Theorem for Medical Diagnosis | `Unit3_Knowledge_Representation/Exp18_bayes_diagnosis.py` |

## Unit 4: Fundamentals of Machine Learning (CO4)

| Exp | Practical | File |
|---|---|---|
| 19 | Burglary-Alarm Bayesian Network | `Unit4_Fundamentals_ML/Exp19_burglary_alarm.py` |
| 20 | Uncertain Reasoning using Certainty Factors | `Unit4_Fundamentals_ML/Exp20_certainty_factors.py` |
| 21 | Naive Bayes Classifier for a Small Dataset | `Unit4_Fundamentals_ML/Exp21_naive_bayes.py` |
| 22 | Weather Prediction using Probabilistic Reasoning | `Unit4_Fundamentals_ML/Exp22_weather_prediction.py` |
| 23 | Student Exam Performance Prediction (Bayesian) | `Unit4_Fundamentals_ML/Exp23_exam_prediction.py` |
| 24 | Data Labeling and Categorization on an Iris Sample | `Unit4_Fundamentals_ML/Exp24_iris_labeling.py` |

## Unit 5: Advanced ML Concepts, Applications and Ethics (CO5)

| Exp | Practical | File |
|---|---|---|
| 25 | Distance-based (KNN) Loan Approval Classifier | `Unit5_Advanced_ML_Ethics/Exp25_loan_approval.py` |
| 26 | Bias-Variance Tradeoff by varying Model Complexity | `Unit5_Advanced_ML_Ethics/Exp26_bias_variance.py` |
| 27 | Min-Max Scaling and Standardization | `Unit5_Advanced_ML_Ethics/Exp27_scaling.py` |
| 28 | Bar Chart, Pie Chart and Histogram | `Unit5_Advanced_ML_Ethics/Exp28_charts.py` |
| 29 | Viral Infection Prediction from Symptoms | `Unit5_Advanced_ML_Ethics/Exp29_viral_diagnosis.py` |
| 30 | Accuracy, Precision, Recall, F1 and Confusion Matrix | `Unit5_Advanced_ML_Ethics/Exp30_metrics.py` |

## Output

### Exp 1: Simple Knowledge Base (Student-Course Database)
Expected result: ?- enrolled(khushi, X).  gives X = aiml ; X = python

### Exp 2: Arithmetic, Factorial and Fibonacci using Recursion
Expected result: Factorial of 5 = 120; Fibonacci: [0,1,1,2,3,5,8,13,21,34]

### Exp 3: List Operations: append, reverse, member, length
Expected result: Append [1,2,3,4,5]; Reverse [5,4,3,2,1]; Length 5

### Exp 4: College Timetable Knowledge Base
Expected result: AIML rooms: [r101,lab2]

### Exp 5: Student Performance Analysis using Rules
Expected result: khushi topper, neha topper, riya average, aman fail

### Exp 6: Travel Route Recommendation System
Expected result: [rewa,jabalpur,bhopal] (540 km)

### Exp 7: Breadth First Search (Shortest Path)
Expected result: [a,b,e,g]

### Exp 8: Depth First Search on a State-Space Tree
Expected result: [a,b,e,g] and [a,c,f,g]

### Exp 9: Hill Climbing for Numerical Optimization
Expected result: Optimum x=3.0 value=9.0

### Exp 10: Blocks World: validate stacking using predicates
Expected result: first valid, next two invalid; Clear blocks [a,c]

### Exp 11: Water Jug Problem using State-Space Search
Expected result: 6 moves from s(0,0) to a state with 2 L in the 4 L jug

### Exp 12: Game Playing Agent (Minimax, Adversarial Search)
Expected result: Computer blocks position 8

### Exp 13: Rule-based Expert System (Disease and Car Fault Diagnosis)
Expected result: flu; dead_battery

### Exp 14: University Course Advisory Expert System
Expected result: khushi: machine_learning highly_recommended

### Exp 15: Resolution Principle and Unification in FOL
Expected result: X=john, Y=mary; theorem proved

### Exp 16: Semantic Network with Forward and Backward Chaining
Expected result: tweety can breathe; new isa/has/can facts are derived

### Exp 17: Legal Eligibility Checker and Prior/Conditional/Posterior Probability
```
Khushi {'Voting': 'Eligible', 'Driving': 'Eligible', 'Employment': 'Eligible'}
Ravi {'Voting': 'Not eligible', 'Driving': 'Not eligible', 'Employment': 'Not eligible'}
Prior P(Studied) = 0.60
Conditional P(Pass|Studied) = 0.80
Posterior P(Studied|Pass) = 0.75
```

### Exp 18: Bayes Theorem for Medical Diagnosis
```
P(Positive)          = 0.0590
P(Disease|Positive)  = 0.1610
P(Disease|Negative)  = 0.00053
```

### Exp 19: Burglary-Alarm Bayesian Network
```
P(J, M, A, not B, not E) = 0.000628
P(Burglary | John and Mary call) = 0.2842
```

### Exp 20: Uncertain Reasoning using Certainty Factors
```
flu: confidence = 0.692
cold: confidence = 0.210
```

### Exp 21: Naive Bayes Classifier for a Small Dataset
```
('sunny', 'yes') {'yes': 0.226, 'no': 0.774} -> Play = no
('overcast', 'no') {'yes': 0.84, 'no': 0.16} -> Play = yes
```

### Exp 22: Weather Prediction using Probabilistic Reasoning
```
Humidity=85%, Temp=24C -> {'Rainy': 0.678, 'Sunny': 0.083, 'Cloudy': 0.239} -> Rainy
Humidity=40%, Temp=36C -> {'Rainy': 0.026, 'Sunny': 0.88, 'Cloudy': 0.094} -> Sunny
```

### Exp 23: Student Exam Performance Prediction (Bayesian)
```
Khushi: attendance=90%, internal=82 -> P(Pass)=0.959 -> Pass
Student B: attendance=60%, internal=35 -> P(Pass)=0.172 -> Fail
Student C: attendance=80%, internal=40 -> P(Pass)=0.660 -> Pass
```

### Exp 24: Data Labeling and Categorization on an Iris Sample
```
(5.1, 3.5, 1.4, 0.2) -> setosa | small
(4.9, 3.0, 1.4, 0.2) -> setosa | small
(4.7, 3.2, 1.3, 0.2) -> setosa | small
(7.0, 3.2, 4.7, 1.4) -> versicolor | large
(6.4, 3.2, 4.5, 1.5) -> versicolor | medium
(6.9, 3.1, 4.9, 1.5) -> versicolor | large
(6.3, 3.3, 6.0, 2.5) -> virginica | medium
(5.8, 2.7, 5.1, 1.9) -> virginica | medium
(7.1, 3.0, 5.9, 2.1) -> virginica | large
Count per class: {'setosa': 3, 'versicolor': 3, 'virginica': 3}
```

### Exp 25: Distance-based (KNN) Loan Approval Classifier
```
Income=55k, Credit score=710 -> Loan Approved
Income=22k, Credit score=560 -> Loan Rejected
```

### Exp 26: Bias-Variance Tradeoff by varying Model Complexity
```
 k | train error | test error
 1 |        0.00 |       0.34
 3 |        0.20 |       0.30
 7 |        0.21 |       0.19
15 |        0.21 |       0.17
31 |        0.21 |       0.18
61 |        0.21 |       0.18
99 |        0.47 |       0.47
Small k: low bias, high variance (overfitting).
Very large k: high bias, low variance (underfitting).
```

### Exp 27: Min-Max Scaling and Standardization
```
Original     : [20, 25, 30, 45, 60, 80]
Min-Max      : [0.0, 0.083, 0.167, 0.417, 0.667, 1.0]
Standardized : [-1.103, -0.867, -0.63, 0.079, 0.788, 1.734]
```

### Exp 28: Bar Chart, Pie Chart and Histogram
```
Chart saved: Exp28_charts_output.png
Interpretation:
- Bar/Pie: setosa is largest (40%); classes are moderately imbalanced.
- Histogram: most scores lie in the middle range.
```

### Exp 29: Viral Infection Prediction from Symptoms
```
COVID Test: Not Available (unknown, not used)
Blood Report: Pending (unknown, not used)
P(Viral infection | symptoms) = 0.923
Result: Viral infection likely
Confirm with test reports and a doctor.
```

### Exp 30: Accuracy, Precision, Recall, F1 and Confusion Matrix
```
Confusion Matrix:
            Pred 1  Pred 0
 Actual 1     6       2
 Actual 0     1       6
Accuracy  = 80.00%
Precision = 0.857
Recall    = 0.750
F1-Score  = 0.800
```

