# MfML 2.3.1 — Particular vs. General Solution
> Converted from Jupyter Notebook to Obsidian-compatible Markdown.
# MfML 2.3.1 — Particular vs. General Solution

These notes follow *Mathematics for Machine Learning* (Deisenroth et al.), Section 2.3.1.

All mathematical expressions are written in LaTeX and should render correctly in Jupyter and on GitHub when viewing this notebook.
## Problem setup

We solve a linear system

$$
Ax=b,
$$

where:

- $A\in\mathbb{R}^{m\times n}$ is a matrix (a linear map),
- $x\in\mathbb{R}^n$ is the unknown vector (input space),
- $b\in\mathbb{R}^m$ is the target vector (output space).

In the book example,

$$
A=
\begin{bmatrix}
1 & 0 & 8 & -4\\
0 & 1 & 2 & 12
\end{bmatrix},\quad
x=
\begin{bmatrix}
x_1\\
x_2\\
x_3\\
x_4
\end{bmatrix},\quad
b=
\begin{bmatrix}
42\\
8
\end{bmatrix}.
$$
## 1) Column view: what does $Ax$ mean?

Let $(a_1,\dots,a_4)$ be the columns of $A$. Then

$$
Ax = x_1 a_1 + x_2 a_2 + x_3 a_3 + x_4 a_4.
$$

So solving $Ax=b$ means: **choose weights** $(x_1,\dots,x_4)$ so the weighted sum of columns equals $b$.

In this example,

$$
a_1=\begin{bmatrix}1\\0\end{bmatrix},\quad
a_2=\begin{bmatrix}0\\1\end{bmatrix},\quad
a_3=\begin{bmatrix}8\\2\end{bmatrix},\quad
a_4=\begin{bmatrix}-4\\12\end{bmatrix}.
$$
## 2) Particular solution ($x_p$)

A **particular solution** is **one specific** vector $x_p$ satisfying:

$$
Ax_p=b.
$$

### Why the book picks $x_3=x_4=0$

Setting free variables to zero is a simple way to get one solution (not the only way).

If we choose

$$
x_3=0,\quad x_4=0,
$$

then

$$
Ax = x_1 a_1 + x_2 a_2.
$$

Since $a_1=\begin{bmatrix}1\\0\end{bmatrix}$ and $a_2=\begin{bmatrix}0\\1\end{bmatrix}$ (the standard basis of $\mathbb{R}^2$),

$$
42a_1 + 8a_2 = \begin{bmatrix}42\\8\end{bmatrix}.
$$

So one particular solution is:

$$
x_p=\begin{bmatrix}42\\8\\0\\0\end{bmatrix}.
$$

> Note: “standard basis vectors” here refers to the **output space** ($\mathbb{R}^2$) (columns of $A$), not the 4D input coordinates.
## 3) Homogeneous solutions ($x_h$) and why we care

A **homogeneous solution** satisfies:

$$
Ax_h=0.
$$

### Key reason

If $x_p$ solves $Ax=b$ and $x_h$ solves $Ax=0$, then:

$$
A(x_p+x_h)=Ax_p+Ax_h=b+0=b.
$$

So $x_h$ describes **“invisible moves”** in input space that **do not change the output**.

Also, if $x^{(1)}$ and $x^{(2)}$ are both solutions of $Ax=b$, then:

$$
A(x^{(1)}-x^{(2)})=Ax^{(1)}-Ax^{(2)}=b-b=0,
$$

so:

$$
x^{(1)}-x^{(2)}\in \mathrm{Null}(A).
$$

Meaning: **all differences between solutions lie in the null space**.
## 4) Null space ($\mathrm{Null}(A)$)

The **null space** is:

$$
\mathrm{Null}(A)=\{x\in\mathbb{R}^n : Ax=0\}.
$$

It is always a **subspace** of $\mathbb{R}^n$.

For the book example, solving $Ax=0$ yields:

$$
x_h=
s\begin{bmatrix}-8\\-2\\1\\0\end{bmatrix}
+
t\begin{bmatrix}4\\-12\\0\\1\end{bmatrix},
\quad s,t\in\mathbb{R}.
$$
## 5) General solution

All solutions to $Ax=b$ are:

$$
\boxed{x = x_p + x_h,\quad \text{where } x_h\in \mathrm{Null}(A).}
$$

Equivalently, the solution set is:

$$
\boxed{\{x:Ax=b\} = x_p + \mathrm{Null}(A).}
$$
## 6) Space vs. subspace vs. affine subspace

- **Vector space**: closed under vector addition and scalar multiplication.
- **Subspace** ($V\subseteq \mathbb{R}^n$): a vector space inside $\mathbb{R}^n$; must contain the origin $0$.
- **Affine subspace**: a shifted subspace:

$$
x_p + V = \{x_p + v : v\in V\}.
$$

It generally **does not** pass through the origin.

Here:

- $\mathrm{Null}(A)$ is a **subspace** (passes through $0$),
- $\{x:Ax=b\}=x_p+\mathrm{Null}(A)$ is an **affine subspace** (passes through $x_p$).
## Geometric / ML intuition (why it matters)

- $A$ maps from a higher-dimensional input space to a lower-dimensional output space (e.g., $\mathbb{R}^4\to\mathbb{R}^2$), so it typically **loses information**.
- The null space contains the directions in input space that get “collapsed” to zero:

$$
x_h\in\mathrm{Null}(A)\Rightarrow A(x+x_h)=Ax.
$$

- In ML (e.g., linear regression $\hat y = Xw$):

$$
Xv=0 \Rightarrow X(w+v)=Xw,
$$

so **different parameters** can yield **the same predictions** (non-uniqueness).
## Important concepts to grasp (bullet checklist)

- $Ax$ is a **linear combination of columns** of $A$.
- A **particular solution** $x_p$ is any one vector with $Ax_p=b$.
- The **homogeneous system** $Ax_h=0$ captures all “do-nothing-to-output” directions.
- The **null space** $\mathrm{Null}(A)$ is the set of all homogeneous solutions and is a **subspace**.
- The full solution set is:

$$
\{x:Ax=b\}=x_p+\mathrm{Null}(A),
$$

an **affine subspace** (shifted null space).
- Non-uniqueness in solutions/parameters is exactly controlled by $\mathrm{Null}(A)$.
```python
import sympy as sp

A = sp.Matrix([[1, 0, 8, -4],
               [0, 1, 2, 12]])
b = sp.Matrix([42, 8])

# Particular solution
x_p = sp.Matrix([42, 8, 0, 0])

# Nullspace basis vectors
v1 = sp.Matrix([-8, -2, 1, 0])
v2 = sp.Matrix([4, -12, 0, 1])

print("A*x_p =", A*x_p)
print("b     =", b)
print("\nCheck nullspace vectors:")
print("A*v1 =", A*v1)
print("A*v2 =", A*v2)

# Example: general solution with parameters s,t
s, t = sp.symbols('s t', real=True)
x = x_p + s*v1 + t*v2
print("\nGeneral solution x =", x)
print("A*x =", A*x)
```
