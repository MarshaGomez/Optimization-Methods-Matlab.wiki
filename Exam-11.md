[Exercise 11.](https://github.com/MarshaGomez/Optimization-Methods-Matlab/raw/master/Exams/Exam_11.mlx) Consider the following multi-objective problem:

## 11.1 Is it a convex problem? Why?

We have to analyze individualy the convexity of each Objective Function and the constraints.
* Objective Function: $f_1 \left(x\right)=x_1^2 +x_2^2 -16x_1 -12x_2$ and $f_2 \left(x\right)=-x_1 +2x_2$ . With the second Objective function $f_2 \left(x\right)$ we can confirm is a linear function, which it means is convex. On the case of $f_1 \left(x\right)$ we can recognize a quadratic function: $f\left(x\right)=\frac{1}{2}x^T Q\;x+q^T x+b$ . We need to check if $\nabla^2 f_1 \left(x\right)\ge 0$ ,the Hessian Matrix, is positive semi-definite  to conclude if the function is convex or not. To check if the Hessian Matrix is positive semi-definite we need to check the eigen-values of Q are not-negative. 

$$H_1 =\left\lbrack \begin{array}{cc}
4 & 0\\
0 & 4
\end{array}\right\rbrack$$

* Constraints: $g_1 \left(x\right)=x_1 +x_2 \le 10$ ; $g_2 \left(x\right)=x_1 \ge 0$ and $g_3 \left(x\right)=x_2 \ge 0$ . The constraints functions $g_2 \left(x\right)\;$ and $g_3 \left(x\right)\;$ are both linear inequalities and the feasible region belong to the non-negative Castersian plane, and it means is convex set. The constraint function $g_1 \left(x\right)\;$ is also linear inequality constraint and the region is defined by $x_1 +x_2 =10$ , $x_1 =0$ and $x_2 =0$ makes a triangle set that is also convex.

Since all the objective functions and the feasible region are convex, we can confirm that this multi-objective optimization problem is convex.

````matlab
% Evaluation of f1
H1 = [4 0
      0 4];

fprintf("Eigen-values Objective Function f1: ");
disp(eig(H1));
````

> Output
````out
Eigen-values Objective Function f1: 
     4
     4
````

## 11.2 Do minima exist? Why?
## 11.3 Is the point (5, 5) a minimum? Why?
## 11.4 Is the point (10, 0) a weak minimum? Why?
## 11.5 Find a subset of minima by using the scalarization method.
## 11.6 Find the set of all weak minima by using the scalarization method.
## 11.7 Find the set of all minima.
## 11.8 Find the ideal point.