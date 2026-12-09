---

---
-## Exercises. 
*(An X means they are worth doing again)*
*(Two X's (XX) means they are rather difficult)
(A small X (x) means it's not that difficult but worth doing again*)
An 'o' means I have revisited them with the solution

| Week 1                          | Week 2                        | Week 3         | Week 4           |
| ------------------------------- | ----------------------------- | -------------- | ---------------- |
| ~~[[6.2 *]]~~ o                 | ~~[[7.16 *]]~~ X              | ~~[[7.45]]~~   | ~~[[WK4E-1]]~~   |
| ~~[[6.4 **]]~~ X o              | ~~[[7.20 *]]~~ (x)            | ~~[[7.46]]~~   | ~~[[11.2]]~~     |
| ~~[[6.6 **]]~~ o                | ~~[[7.23 *]]~~ (x)            | ~~[[13.3]]~~   | ~~[[11.5]]~~     |
| ~~[[6.7 *]]~~ o                 | ~~[[7.27 **]]~~ X             | ~~[[13.11]]~~  | ~~[[11.14]]~~    |
| ~~[[6.9 *]]~~ o                 | ~~[[ExtraWeek2\|Ex1.Wk2]]~~ X | ~~[[WK3E-1]]~~ | ~~[[11.18]]~~ XX |
| ~~[[6.12 **]]~~ o               | ~~[[7.32 **]]~~ XX o          | ~~[[13.13]]~~  | ~~[[11.19]]~~    |
| ~~[[6.22 ***]]~~ X o            | ~~[[ExtraWeek2\|Ex2.Wk2]]~~ o | ~~[[13.18]]~~  | ~~[[WK4E-2]]~~   |
| ~~[6.24 ***](6.24%20***.md)~~ X | ~~[[ExtraWeek2\|Ex3.Wk2]]~~ X | ~~[[WK3E-2]]~~ | ~~[[11.26]]~~    |
| ~~[[ExtraWeek1]]~~ X            |                               | [[WK3E-3]]     | ~~[[11.32]]~~    |
## Exam Practice
~~[[Exam 1]]~~, ~~[[Exam 2]]~~, [[Exam 3]], ~~[[Exam 4]]~~

[[Exam 5]], [[Exam 6]]
## Extra Exercises (for fun really)
~~[[11.24]]~~, [[7.31]], [[7.38]]

## Topics to Revise
- Cyclical coordinates.
- Taylor Expansion.
- Conservation of Energy.

## Study Material.
### **Week 1:**
- 6.1: Two Examples
- 6.2: The Euler-Lagrange Equation
- 6.3: Applications of the Euler-Lagrange Equation
- 6.4: More than Two Variables
### **Week 2:**
- 7.1: Lagrange's Equations for Unconstrained Motion
- 7.2: Constrained Systems; an Example
- 7.3: Constrained Systems in General
- 7.4: Proof of Lagrange's Equations with Constraints
- 7.5: Examples of Lagrange's Equations
- 7.6: Generalized Momenta and Ignorable Coordinates
- 7.7: Conclusion
### **Week 3:**
- 7.8: More about Conservation Laws (_268-272_)
- 7.9: Lagrange's Equations for Magnetic Forces (_272-275_)
- Ch 9, 10: Brief review rotations, Inertia, angular momentum
- 13.1: The Basic Variables
- 13.2: Hamilton's equation for One-Dimensional Systems
- 13.3: Hamilton's equation in Several Dimensions
- 13.4: Ignorable Coordinates
- 13.5: Lagrange's Equations vs. Hamilton's Equations
### **Week 4:**
- 11.1: Two Masses and Three Springs
- 11.2: Identical Springs and Equal Masses
- 11.3: Two Weakly coupled Oscillators
- 11.4: Lagrangian Approach: Double Pendulum
- 11.5: The General Case
- 11.6: Three Coupled Pendulums
- 11.7: Normal Coordinates


## Tips and Tricks
### Finding the eigenvectors
Simply fill in one of the matrix rows in $(K - \omega^2M)\vec{a} = 0$ with 
$\vec{a} = \begin{bmatrix} a_1 \\ a_2 \end{bmatrix}e^{i(\omega t - \delta)}$


### Stable oscillations
For stable oscillations around an equilibrium point, the potential energy must have a minimum at $\theta = 0$ aka $V'' > 0$. (used in exercise [[WK3E-2]] and [[WK4E-1]])

### The Lagrangian
The Lagrangian is your single most valuable source of information. I often end up having to do exercises again because I overlooked something in the Lagrangian (slip up/mistake) so that I have to do all of the derivations again. I can avoid this by taking a small breather and looking properly again at how I set up the Lagrangian. Please do this 2-3 times. It will feel tedious and annoying but it will 100% safe you time and points on exams as you won't have to derive everything again (or get 0 points cause you made an error with the +/- signs)
### Natural frequencies
Whenever you get something among the lines of $\frac{g}{L}$ it safes up difficult equation formulations by substituting it with $\omega_0^2$ (the natural frequency).  
### Moment of Inertia
By definition $I = \int \int \int_{V} r^2 dm$ 
With $I [kg\cdot m^2]$
![[Pasted image 20261013173714.png]]



### Important Mathematical Skills to know 

### Small trick;
$(a + b + c)^2 - b^2 = (a + c)(a + 2b + c)$
### Taylor expansions;
The golden rule; when near equilibrium in the Lagrangian, you must use (and keep) up to the second order ($cos(\theta) = 1 - \frac{1}{2}\theta^2$, $sin(\theta) = \theta$).
But in the equation of motion, (for small oscillations) you approximate the motion by making it linear ($cos(\theta) = 1$, $sin(\theta) = \theta$)

**Taylor expansion for Square root**
$\sqrt{1 + x} \approx 1 + \frac{1}{2}x -\frac{1}{8}x^2$ 
Or most times even (in Lagrangrians you keep up to second order )

### Non-homogeneous ODE
[[ExtraWeek2]](Q3) and [[Exam 3]](Q2)
For the the differential equation;
$q'' + \omega_0^2 q = \omega^2 sin(\omega t)$

We get a **homogeneous** solution and a particular solution;
$q = q_h + q_p$

Where $q_h = C sin(\omega_0 t + \delta)$ such that $q_h'' = -\omega_{0}^2 q_h$
(_The funny part is that in the differential equation, it vanishes_)

Technically the true solution is $Acos(\omega_0 t) + B sin(\omega_0 t)$ 
or $Acos(\omega_0 t + \delta)$ (or the sine equivalent). When starting conditions are given, you can often figure out the constants.

The particular solution is then "guessed"
We look at the function and simply guess;
$p_p = D sin(\omega t)$ such that $p_p'' = -\omega^2 Dsin(\omega t)$
If we fill this particular solution back into our original ODE we get

$-\omega^2 Dsin(\omega t) + \omega_0 ^2 Dsin(\omega t) = \omega^2sin(\omega t)$

Which we can rewrite as;

$D(\omega_0^2 - \omega^2)sin(\omega t) = \omega^2sin(\omega t)$
$Dsin(\omega t) = \frac{\omega^2}{\omega_0^2 - \omega^2}sin(\omega t)$
Which must hold for all $t$ therefore;
$D = \frac{\omega^2}{\omega_0^2 - \omega^2}$

The total solution is then
$q = A cos(\omega_0 t + \delta) + \frac{\omega^2}{\omega_0^2 - \omega^2} sin(\omega t)$

## Some Useful Arithmetic
![[Pasted image 20260926145127.png]]
![[Pasted image 20260926145150.png]]