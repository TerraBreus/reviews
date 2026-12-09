Learn to Fail and Fail to Learn. Mistakes are golden if you can learn from them. Write down your mistakes here and we will learn from them.
(*tip: Linking is going to be damn useful here.*)

[[Exam 1#Question 1.]]
a. Unable to solve for the velocity.

Did not see that the velocity could be calculated by conservation of energy; $E = T + U = \frac{1}{2}mv^2 + U = const$
Meaning that $\frac{1}{2}mv^2 = -U$ $\textrightarrow v = \sqrt{\frac{-2U}{m}}$ and since $U$ was negative we would have gotten;

$v = \sqrt{\frac{2U_0}{m}}\frac{y}{\sqrt{a^2 + y^2}}$

If I had figured this out I would have been able to solve more of the equation.

**Thus the mistake I made was forgetting that when there is no explicit time dependency in the total energy, we know that the kinetic energy is directly related to the potential energy.**

A shame cause because of this I was unable to solve the rest of the exercise.

[[Exam 1#Question 2.]]
a. Read over an important fact that the ring is horizontal, thus gravity does not contribute. I did write down the correct Lagrangian but with the wrong reasoning, thus it is still wrong.
**The mistake I made here was not understanding the exercise properly. I took the ring to be vertical which made me in include gravity.**
*I can prevent this in the future by reading over the exercise three times*

c. The next thing I did wrong was not realizing that when there is an cyclical coordinate, you must set its time-derivative to a constant.

$\frac{\partial L}{\partial \theta} = 0 \textrightarrow \frac{\partial L}{\partial \theta'} = const$ The "const" you can substitute $\theta'$ for to solve the equations of motion.

d. **Need to learn Taylor approximation!**
[[Exam 1#Question 3.]]
They tell you you can set the constant of $\frac{\partial L}{\partial \theta'} = p_{\theta} = 0$
Then the equation becomes much much simpler. You can rewrite $\theta'$ in terms of $\phi'_1$ and $\phi'_2$ and solve with a 2x2 Matrix.

[[Exam 2#Question 1.]]
I get $r' = G(r) = \sqrt{\frac{r^3}{b}}$ but I don't know how to solve this further.
**Need to redo some exercises from week 1.**

I made this mistake again in [[6.22 ***]] from week 1; If there is no explicit dependency on one of the coordinates you cannot say that
$\frac{d}{dx}\frac{\partial f}{\partial y'} = 0$. This would imply that:

*Let $f'(y, y') = \frac{\partial f}{\partial y'}$*
$\frac{\partial f'}{\partial y'}\frac{\partial y'}{\partial x} +\frac{\partial f'}{\partial y}\frac{\partial y}{\partial x} = 0$

Which is not necessarily true. The only thing you know is that $\frac{\partial f'}{\partial x} = 0$
The equation you can use in this scenario is:
$f - y'\frac{\partial f}{\partial y'} = A$, where $A$ is some constant. (hence where the second note comes from)

- Question d is too difficult for me to understand. I can live with now knowing this (for now)

[[Exam 2#Question 2.]]
Not much went wrong here. I don't need to write everything out so explicitly. This made the derivation to writing the Hamiltonian in terms of generalized momenta and positions to difficult. (I got a huge formula) 

**Redo e)** Just keep $\phi'$ as it is. Write the kinetic energy of $x$ and $y$
as $1/2m(x' -R\phi')^2 + 1/2m(y' + R\phi')^2$ (don't write it out)

[[Exam 2#Question 3.]]
a. I was actually on the right path which is huge.
**Learn Taylor approximation for a square root function**
Then you can continue the exercise!

[[6.22 ***]]
The mistake I made when redoing this exercise was not seeing that
$y' = \frac{dy}{ds}$ which you could integrate by

$\int ds = s = \int \frac{dy}{y'}$

The rest I was able to get pretty easily which is nice to see.

[[Exam 1#Question 1.]]
Second time I'm doing this. Getting velocity out of kinetic energy and potential energy.

Function I end up with is;
$f(y, y') = \frac{\sqrt{(1+y'^2)(a^2+y^2)}}{y}$

Which must adhere to
$f - y'\frac{\partial f}{\partial y'} = c$

However I cannot show that in the event that $y \textrightarrow \infty$, $y'$ becomes a constant. Never mind I found it

[[Exam 2#Question 2.]]Part d & e;
Since $\phi$ is no longer a degree of freedom, we do not need to include it in the lagrangian. This I forgot.

Also I forgot that the Hamiltonian is defined as
$H = \sum p_i\dot{x}_i - L$

**Relearn Hamiltonian and the Hamiltonian equations! (week4)**

## Exam 4
- 1a) ***6/8***; having a hard time with the boundary conditions. I use $\phi_A$ and $\phi_B$ but they very cleverly show it can be twice the integral from $0$ to $\phi_0$. Still technically correct but I'm guessing they will not give me full points.

**Boundary conditions on integrals**

- 1b) Completely correct; ***7/7***
- 1c) ***3/6*** Mistake I made was to rewrite for $r' =$ instead of solving the initial condition $f - y'\frac{\partial f}{\partial y'} = C$. This made my calculation messy.
- 1d) ***2/5***
- 1e) ***0/4***

- 2a) **7/8*** Vector notation error... I had $x_m = (x+ lsin(\theta))\hat{x}$ but because I wrote it like this, I had to write it down as a vector (pretty sure)
- 2b) ***4/4***
- 2c) ***7/7***
- 2d) ***3/3***
- 2e) ***8/8*** Though I haven't written everything nicely so it is *so so* 
  Potentially only 3/8

- 3a) ***3/4***
- 3b) Hmm ok I'm doubtful but I think I do everything correct (just chose different free coordinates). They took the relative displacement, I took the actual (absolute) displacement. 
- **20/22** 

Total grade (in best case scenario): **8/10** 

---
Exam 5.

1a) Gravitational Energy is given by $U = mgy$. I'm guessing you can calculate the mass by  $\rho\int y(x)\Delta z dx$ but even then I don't know what to take for the height in the gravitational mass. Since now, we aren't dealing with a point particle or a center of mass. Should I take the center of mass?
1b) Simply don't know how to calculate the surface tension as energy...
1d) Questions like these confuse me in general. I don't understand how or what I'm supposed to do. **Questions about boundary conditions and tangents**. I think [[ExtraWeek1]] has a question about this.

2a)





