# Pamametric Equations for Curves

> *Date: July 3rd*


## 1. Parametric Equations of Lines

### 1.1 Definition and Derive
- example 1:
    Given two points $Q_0 = (1, 2, 3)$ and $Q_1 = (2, -1, 3)$. Let's suppose our point moves on a line, assuming *t* represents time, find the equation of $Q(t)$.

    根据题意可知, 该直线对应的方向向量（ *direction vector* ）为 $\overrightarrow{Q_0Q_1} = <1, -3, 0>$, 假设 t 时刻直线上的点为 $Q = (x, y, z)$,则由向量的代数定义可得：$\overrightarrow{Q_0Q} = <x-1, y-2, z-3>$ 所以，有：
    $<x-1, y-2, z-3> = t<1, -3, 0>$
    $\Leftrightarrow x-1=t, y-2=-3t, z-3=0$
    $\Leftrightarrow x=1+t, y=2-3t, z=3$

### 1.2

#### Intersection of Two Lines

给定两个直线参数方程，直接列等式求解即可。
$\begin{cases}
    x(t) = x(u) \\
    y(t) = y(u)
\end{cases}$

> **Note: 一定要将其中一个直线参数方程的自变量替换为u（不同于另一个字母），否则会出错。**


#### Intersection of a Line and a Plane

- **When does the intersection between a line and a plane exist？**
  Given 2 points $Q_0, Q_1$ and a plane $P$, where does the line through $Q_0Q_1$ intersect the plane?

  1. 判断两个点是否在该平面的同侧、不同侧、或处于平面内：
   若给定两个点的具体坐标和平面的具体方程，直接将点的坐标带入平面方程，若满足代入后左式等于右式，则该点位于平面内；若不等，且同时大于（或小于）右式，则两点位于该平面的同侧（ same size ）；反之，两点则在异侧（ opposite sides ）
  2. 两点位于不同侧，所成直线必然与该平面相交；两点位于同侧，可看所构成直线方向向量是否与平面的法向量垂直（dot product is 0），则平行（ parallel ）于平面；否则，则与平面相交。

- What‘s the intersection?
  将直线方程带入平面返程中：
  1. 可以解出t，交与一点
  2. 如果带入后，左式得到一个常数（ constant ）且恒等于右数，则该直线位于这个平面内。
  3. 若该直线平行于这个平面，左式会等于另一个常数（不等于右式）。

##  General Parametric Equations

    // TODO

