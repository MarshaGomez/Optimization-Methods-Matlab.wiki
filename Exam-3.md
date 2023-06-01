[Exercise 3.](https://github.com/MarshaGomez/Optimization-Methods-Matlab/raw/master/Exams/Exam_3.mlx) Consider the following multi-objective problem:

$$\left\lbrace \begin{array}{ll}
\mathrm{minimize} & x_2 \ ,-x_1 -2x_2 \\
s\ldotp t & x_1 \ge 0\\
 & x_2 \ge 0\\
 & x_1 +x_2 \le 5
\end{array}\right.$$

## 3.1 Is it a convex problem? Why?

We need to analyze the convexity of all the objective function and the feasible region:
* Objective Function: $f_1 \left(x\right)=x_2$ and $f_2 \left(x\right)={-x}_1 -2x_2$ .The objective function $f_1 \left(x\right)$ is a linear function, as same as $f_2 \left(x\right)$, which it means both of the objective functions are convex.

* Constraints: $g_1 \left(x\right)=x_1 \ge 0$  ,  $g_2 \left(x\right)=x_2 \ge 0$ and $g_3 \left(x\right)=x_1 +x_2 \le 5$ . The constraints functions $g_1 \left(x\right)\$ and $g_2 \left(x\right)\$ are both linear inequalities and the feasible region belong to the non-negative Castersian plane, and it means is convex set.  
The constraint function $g_3 \left(x\right)\;$ is also linear inequality constraint and the region is defined by $x_1 +x_2 =5$ , $x_1 =0$ and $x_2 =0$  makes a triangle set that is also convex.
Since all the objective functions and the feasible region are convex, we can confirm that this multi-objective optimization problem is convex.
    
````matlab
% Definition of the objective functions and the constraints
objective_function_1 = @(x1,x2) x2;
objective_function_2 = @(x1,x2) -x1 - 2.*x2;
constraint_1 = @(x1) -x1;
constraint_2 = @(x2) -x2;
constraint_3 = @(x1,x2) x1 + x2 - 5;

% Creation of the grid with x1 and x2
x1 = linspace(0, 5, 100);
x2 = linspace(0, 5, 100);
[X1,X2] = meshgrid(x1,x2);

% Evaluate the objective functions and the feasible region
F1 = objective_function_1(X1,X2);
F2 = objective_function_2(X1,X2);
C1 = constraint_1(x1);
C2 = constraint_2(x2);
C3 = constraint_3(X1,X2);
````

````matlab
% Create a 3D plot
figure;
surf(X1,X2,F1);
hold on
surf(X1,X2,F2);
plot3(x1,C1,zeros(size(x1)), 'r-');
plot3(-C2, x2,zeros(size(x2)), 'b-');
surf(X1,X2,C3, 'FaceAlpha', 0.3);

plot3(x1,-C1,zeros(size(x1)), 'r-');
plot3(C2,x2, zeros(size(x2)), 'b-');

xlabel("x1");
ylabel("x2");
zlabel("Objective Function");

legend("F1", "F2", "C1", "C2", "C3");
title("3D Multi-objective Function");

view(3);

hold off
````
> Output
<img src="https://github.com/MarshaGomez/Optimization-Matlab-Exams/blob/master/Exams/img/Exam_3_1.png" width="300" height="300" /> 

````matlab
% Create 2D Plot
figure;
contour(X1,X2,F1, [0 0], 'k', 'LineWidth', 0.5);

hold on
contour(X1,X2,F2, [0 0], 'k', 'LineWidth', 0.5);
contour(X1,X2,C1, [0 0], 'b', 'LineWidth', 0.3);
contour(X1,X2,C2, [0 0], 'g', 'LineWidth', 0.3);
contour(X1,X2,C3, [0 0], 'r', 'LineWidth', 0.3);

legend('F1', 'F2', 'C1', 'C2', 'C3');
xlim([-5 10]);
ylim([-5 10]);
title('2D Multi-objective Optimization Problem');

grid on
hold off
````

> Output
<img src="https://github.com/MarshaGomez/Optimization-Matlab-Exams/blob/master/Exams/img/Exam_3_2.png" width="300" height="300" />


## 3.2 Do minima exist? Why?

As we see on the previous point, we have a convex optimization problem and the feasible region is in the non-negative quadrant of the Cartesian plane that is bounded by a triangular region. The Pareto frontier lies within this feasible region. 
This given multi-objective optimization problem does have  minima, which correspond to the points on the Pareto frontier within the feasible region defined by the constraints.

## 3.3 Is the point (0, 2) a weak minimum? Why?

First of all, we have as Objective Function $f_1 \left(x\right)=x_2$ and $f_2 \left(x\right)={-x}_1 -2x_2$ . Let's evaluate both objective functions at point (0,2):

````matlab
x1 = 0;
x2 = 2;

fprintf("Evaluation at point (%2.2f %2.2f)", x1,x2);
fprintf("F1: %2.2f",objective_function_1(x1,x2));
fprintf("F2: %2.2f",objective_function_2(x1,x2));
````

````out
Evaluation at point (0.00 2.00)
F1: 2.00
F2: -4.00
````

Now, let's consider nearby point that are within the feasible region and evaluate the objectives again with those points:

````matlab
epsilon = 0.5;
phi = 0.5;

new_x1 = x1 + epsilon;
new_x2 = x2 - phi;

fprintf("Evaluation at point (%2.2f %2.2f)", new_x1,new_x2);
fprintf("F1: %2.2f",objective_function_1(new_x1,new_x2));
fprintf("F2: %2.2f",objective_function_2(new_x1,new_x2));

new_x1 = x1 - epsilon;
new_x2 = x2 + phi;

fprintf("Evaluation at point (%2.2f %2.2f)", new_x1,new_x2);
fprintf("F1: %2.2f",objective_function_1(new_x1,new_x2));
fprintf("F2: %2.2f",objective_function_2(new_x1,new_x2));
````

````out
Evaluation at point (-0.50 2.50)
F1: 1.50
F2: -3.50

Evaluation at point (-0.50 2.50)
F1: 2.50
F2: -4.50
````

It means, exists at least one better objective function values for at least one objective compare to the point (0,2). Therefore, this point is not a weak minima.


We can also check by solving the corresponding auxiliary problems:

$$\left\lbrace \begin{array}{ll}
\mathrm{maximize} & v\\
s\ldotp t & v\le \varepsilon_1 \\
 & f_i \left(x\right)+\varepsilon_i \le f_i \left(x^{\star } \right)\\
 & \varepsilon_i \ge 0\\
 & x\ \epsilon \ \Omega 
\end{array}\right.$$

Then $f\left(x^{\star } \right)=\left(2,4\right)$

The formula is transform to:

$$\left\lbrace \begin{array}{ll}
-\mathrm{minimize} & -v\\
s\ldotp t & v\le \varepsilon_1 \\
 & f_i \left(x\right)+\varepsilon_i \le f_i \left(x^{\star } \right)\\
 & \varepsilon_i \ge 0\\
 & x\ \epsilon \ \Omega 
\end{array}\right.$$

````matlab
x = [0
     2];

C = [ 0  1
     -1 -2];

A = [-1  0
      0 -1
      1  1];

b = [0
     0
     5];

% Number of variables
n = size(C,2);
% Number of objective functions
p = size(C,1);
% Number of Constraints
m = size(A,1);

c = [zeros(n,1)
     zeros(p,1)
     -1 ];

P = [zeros(p,n) -eye(p) ones(p,1)
     C eye(p) zeros(p,1)
     A zeros(m,p) zeros(m,1)
     zeros(n,n) -eye(p) zeros(p,1) ];

q = [zeros(p,1)
     C*x
     b
     zeros(p,1)];

options = optimset('Display', 'off');
[optimal,v_weak_minimum] = linprog(c,P,q,[],[],[],[],[],options);

fprintf("Weak Minima at point (%2.2f %2.2f): %2.2f",x(1),x(2),v_weak_minimum);

fprintf("Optimal Solution (%2.2f %2.2f) \n", optimal(1), optimal(2));
fprintf("Slackness Variables (epsilon1 = %2.2f epsilon2 = %2.2f epsilon2 = %2.2f) \n", optimal(3), optimal(4), optimal(5));
````

````out
Weak Minima at point (0.00 2.00): -1.50

Optimal Solution (4.50 0.50) 
Slackness Variables (epsilon1 = 1.50 epsilon2 = 1.50 epsilon2 = 1.50) 
````

## 3.4 Find all the minima by using the scalarization method.

$$\left\lbrace \begin{array}{ll}
\mathrm{minimize} & \sum_{i=1}^p \alpha_i {\ f}_i \left(x\right)\\
s\ldotp t & x\ \epsilon \ \Omega 
\end{array}\right.$$

With scalarization method, we have the optimization problem $P_{\alpha }$ with $\alpha_1 +\alpha_2 =1$ is given by:

$$\left\lbrace \begin{array}{l}
\begin{array}{ll}
\mathrm{minimize} & \alpha_1 \left(x_2 \right)\ +\ \alpha_2 \left(-x_1 -2x_2 \right)=x_1 \left(\alpha_1 -1\right)\ +x_2 \left(3\alpha_1 -2\right)\\
s\ldotp t & {-x}_1 \le 0\\
 & {-x}_2 \le 0\\
 & x_1 +x_2 \le 5
\end{array}
\end{array}\right.$$

````matlab
% x1*(alpha-1) + x2*(3*alpha-2) 

figure;
contour(X1,X2,F1, [0 0], 'k', 'LineWidth', 0.5);
hold on

contour(X1,X2,F2, [0 0], 'k', 'LineWidth', 0.5);
contour(X1,X2,C1, [0 0], 'b', 'LineWidth', 0.3);
contour(X1,X2,C2, [0 0], 'g', 'LineWidth', 0.3);
contour(X1,X2,C3, [0 0], 'r', 'LineWidth', 0.3);

xlim([-5 10]);
ylim([-5 10]);
title('2D Multi-objective Optimization Problem');
grid on


A = [-1  0
      0 -1
      1  1];
b = [0
     0
     5];

options = optimset("Display", "off");

for alpha = 0.001 : 0.001 : 0.999
    f = [alpha-1
         3*alpha-2];
    x = linprog(f,A,b,[],[],[],[],options);
    plot3(x(1),x(2),[0 0], 'DisplayName','Alpha');
end

% Alpha = 0
alpha = 0;
f = [alpha-1
     3*alpha-2];
x = linprog(f,A,b,[],[],[],[],options);
plot3(x(1),x(2),[0 0], 'DisplayName','Alpha 0');

% Alpha = 1
alpha = 1;
f = [alpha-1
     3*alpha-2];
x = linprog(f,A,b,[],[],[],[],options);
plot3(x(1),x(2), [0 0], 'DisplayName','Alpha 1');

hold off
````
> Output
<img src="https://github.com/MarshaGomez/Optimization-Matlab-Exams/blob/master/Exams/img/Exam_3_3.png" width="300" height="300" /> 

## 3.5 Find all the weak minima by using the scalarization method.


## 3.6 Find the ideal point.

The ideal point calculation is: $z_i =\underset{x\ \epsilon \ \Omega }{\mathrm{minimize}} \ f_i \left(x\right)$

````matlab
z = zeros(p,1);
for i = 1:p
    f = C(i,:)';
    [~, z(i)] = linprog(f,A,b, [],[],[],[],[],options);
end

fprintf("The ideal point is: ");
disp(z);
````

> Output
````out
The ideal point is:      (0, -10)
````

## 3.7 Apply the goal method with s=1

The goal method ${\left\|\ldotp \right\|}_1$

$$\left\lbrace \begin{array}{ll}
\underset{x,y}{\mathrm{minimize}}  & \sum_{i=0}^p y_i \\
s\ldotp t & y_i \ge C_i x-z_i \ \ \  \ \ \forall i=1,\ldotp \ldotp \ldotp ,p\\
 & y_i \ge z_i -C_i x\ \ \  \ \ \forall i=1,\ldotp \ldotp \ldotp ,p\\
 & A\ x\le b
\end{array}\right.$$

````matlab
f1 = [zeros(n,1)
     ones(p,1)];
A1 = [ C -eye(p)
      -C  eye(p)
      A   zeros(m,p)];

b1 = [ z
      -z
       b];

goal_method1 = linprog(f1,A1,b1, [], [],[],[],options);

fprintf("Goal Method with s=1 are: ");
disp(goal_method1(1:n));
````
> Output
````out
Goal Method with s=1 are: 
     5
     0
````

## 3.8 Apply the goal method with s=2

The goal method  ${\left\|\ldotp \right\|}_2$

$$\left\lbrace \begin{array}{ll}
    \mathrm{minimize} & \frac{1}{2}{\left\|C\ x-z\right\|}_2^2 =\frac{1}{2}x^T C^T C\ x-x^T C^T z+\frac{1}{2}z^T z\ \\
    s\ldotp t & A\ x\le b
    \end{array}\right.$$

````matlab
H2 = C'*C;
f2 = -C'*z;
goal_method2 = quadprog(H2,f2,A,b, [],[],[],[],[],options);

fprintf("Goal Method with s=2 are:");
disp(goal_method2(1:n));
````

> Output

````out
Goal Method with s=2 are:
    2.5000
    2.5000
````

## 3.9 Apply the goal method with s=infinity

$$\left\lbrace \begin{array}{ll}
    \underset{x,y}{\mathrm{minimize}}  & y\\
    s\ldotp t & y\ge C_i x-z_i \ \ \  \ \ \forall i=1,\ldotp \ldotp \ldotp ,p\\
     & y\ge z_i -C_i x\ \ \  \ \ \forall i=1,\ldotp \ldotp \ldotp ,p\\
     & A\ x\le b
    \end{array}\right.$$

````matlab
f_inf = [zeros(n,1)
         1];
A_inf = [ C -ones(p,1)
         -C -ones(p,1)
          A  zeros(m,1)];
b_inf = [ z
         -z
          b];

goal_method_inf = linprog(f_inf, A_inf,b_inf, [],[],[],[],options);

fprintf("Goal Method with s=infinity");
disp(goal_method_inf(1:n));
````

> Output

````out
Goal Method with s=infinity
    2.5000
    2.5000
````

Goal Method Plot with all the points

````matlab
x = [5 0 0 5];
y = [0 0 5 0]
goal_x = [goal_method1(1)
          goal_method2(1)
          goal_method_inf(1)];
goal_y = [goal_method1(2)
          goal_method2(2)
          goal_method_inf(2)];
plot(x,y,'-k');
hold on
plot(goal_x,goal_y,'ro');
xlim([-5 10]);
ylim([-5 10]);
title('2D Multi-objective Optimization Problem');

grid on
hold off
````

> Output
<img src="https://github.com/MarshaGomez/Optimization-Matlab-Exams/blob/master/Exams/img/Exam_3_4.png" width="300" height="300" /> 



