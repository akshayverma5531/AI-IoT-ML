## Content
1. Introduction to ML (AI Vs ML Vs DL Vs DS)
2. Supervised ML and Un-Supervised ML
4. $$R^2$$ and Adjusted $$R^2$$

## AI (Artificial Intelligence) Definition:- 
Artificial Intelligence (AI) is the **field of computer science** that **builds machines and software** capable of performing tasks that normally **require human intelligence**—such as **learning from data**, **understanding language**, **recognizing image**s, **solving problems**, and **making decisions**. 
1. AI application is able to do its own task without any human intervention.
2. Eg:  a. **Netflix** -> your Action of watching videos-> Auto Recommendation by its inbulit AI-module
   
        b. Amazon -> I-phone -> recommendation
   
        c. Self driving car

## ML (MAchine Learning):- 
It is **Sub-set of AI**. It provides statistics tools (mathematical models) to analyze, visualize, prediction, and forcasting of data.

## DL (Deep Learning):-
It is **sub-set of ML**. Main Aim -> **Mimic Human brain**. For the purpose **Multi-layered Neural-Network** has been created to train machines/applications whatever we want to train/create. Using DL, we are able to solve complex to complex cases.

| Image 1 | 
| :--- |
| <img src="AI-ML-Figures/AI_ML_DL_DS.png" width="700" height="450"> |
| *AI Vs ML Vs DL* | 

## ML & DL classifications:
<table>
  <thead>
    <tr>
      <th colspan="2" align="center">Supervised ML</th>
      <th colspan="2" align="center">Un-Supervised ML</th>
       <th colspan="2" align="center">Reinforcement</th>
    </tr>
    <tr>
      <th align="left">Regression</th>
      <th align="left">Classification</th>
      <th align="left">Clustering</th>
      <th align="left"> Dimensionality Reduction </th>
       <th align="left"> </th>
    </tr>   
  </thead>
  <tbody>
    <tr>
      <td> 1. Linear Regression (Maths & Geometric Intution) <br/>
      2. Rigdge & Lasso <br/>
      3. logestic Regression  <br/>
      4. Decision Tree <br/>
      5. AdaBoost <br/>
      6. Random Forest <br/>
      7. Gradent Boosting  <br/>
      8. XgBoost <br/>
      9. Naive Baye's <br/>
      10. SVM <br/>
      11. KNN   <br/>
      </td>
      <td>   </td>
      <td> 1. K-Means <br/>
      2. DB-Scan <br/>
      3. Hierarchial Clustering <br/> 
      4. K-Nearest Neighbor clustering <br/> 
      </td>
       <td> 1. PCA <br/> 
      2. LDA <br/> </td>
    </tr>
  </tbody>
</table>

### **Supervised Machine Learning (SML)**:- 

1. **Labeled data** (inputs paired with correct answers). Predict outcomes or classify new data.
2. Whenever we are trying to solve any problem in a case of SL in ML. There will be one dependent feature and there can be any no. of independent features.
   | Image 1 |
   | :--- |
   | <img src="AI-ML-Figures/SML.png" width="500" height="350"> |
   | *Supervised-ML* |
   
#### A. Regression Problem:- 

1. When **o/p is a continuous random variable** then it becomes a regression problem.
2. **Interview Q1:**: Do you see any local minima in your linear regression 

   **Ans Q1:-** No: The cost function that we use will not give us local minima But in deep learning (DL) technique like ANN (Artificial Neural Network) we have different-different kind of optimisers which will solve this local Minima particular problem.

   **Q2:** When will $J(\theta)$ will be stopped ?
   
    **Ans Q2:-** Conversion of cost-f will be stopped when $J(\theta)$ theta will be very very less. 

| Image 1 | Image 2 |
| :--- | :--- |
| <img src="AI-ML-Figures/Reg_eg.png" width="500" height="350"> | <img src="AI-ML-Figures/linear_reg.png" width="500" height="350"> |
| *1.1 Regression* | *1.2 Linear Regression Model* |
| <img src="AI-ML-Figures/eq_SL.png" width="500" height="350"> | <img src="AI-ML-Figures/min_solve.png" width="500" height="350"> |
| 1.3 Straight Line Equation* | *1.4* Mean Squared Error (MSE) |
| <img src="AI-ML-Figures/cost_f.png" width="500" height="350"> | <img src="AI-ML-Figures/Reg_error.png" width="550" height="450"> |
| *1.5 Cost-f* | *1.6 Expected and Trure Value should be minimized* |
| <img src="AI-ML-Figures/J_theta.png" width="500" height="350"> | <img src="AI-ML-Figures/Gradient.png" width="550" height="450"> |
| 1.7 $J (\theta_1)$ Cal. | 1.8 Gradient Descent (MSE($J(\theta_0,\theta_1))$ Vs $\theta_1$) |
| <img src="AI-ML-Figures/alpha_learning_rate.png" width="500" height="350"> | <img src="AI-ML-Figures/local_min.png" width="500" height="350"> |
| 1.9 Learning Rate ($\alpha$): should be optimum (Not too high/too low) otherwise stuck and will not reach to global Minima | 2.0 Local Minima |
| <img src="AI-ML-Figures/Convg_algo_eq.png" width="550" height="500"> | <img src="AI-ML-Figures/Convg_algo_eq2.png" width="550" height="500">
| 2.1 Convergence Algo. Equation | 2.2 Convergence Algo Equation|



#### B. Classification Problem:-

1. When **o/p have fixed no. of categories**. It can be a **Binary-classification problem ** (two o/p as T/F or P/F) or **multi-classification problem** more than two o/p.
   | Image 1 | 
   | :--- |
   | <img src="AI-ML-Figures/class.png" width="500" height="350"> |
   | *1. Classification* |
   
### **Un-Supervised Machine Learning (UML)**:- 
1. **Unlabeled data** (raw inputs without answers). Discover hidden structures, groupings, or relationships.
   
#### A. Clustering
   | Image 1 | 
   | :--- |
   | <img src="AI-ML-Figures/clustering.png" width="500" height="350"> |
   | *1.1 Clustering* |
   
#### B. Dimensionality Reduction
   | Image 1 | 
   | :--- |
   | <img src="AI-ML-Figures/dim.png" width="500" height="350"> |
   | *1.2 D-reduction* |
