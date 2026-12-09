![[extra_problems_blok2.pdf]]

## Ex 2.
Ah yes, I have done this almost three times now and I still struggle.

The hardest part here again, is to choose your coordinates efficiently.
Normally it doesn't really matter how or what you define them as, but some make life easier.
![[Pasted image 20261005121616.png]]

Intuitively, you would say that $x = l/2 sin(\theta) -q$. However, since minus signs can be annoying and it is **the only part where we use it**, we might as well change our free coordinate to be the negative of $q = -p$ to get rid of the minus sign. 

**NB:** If we were to use $q$ anywhere else we would have to rewrite it there as well. Free coordinates are exactly that; free. But we do have to remain consistent!

$x_{cm} = \frac{l}{2}sin(\theta) + p$
$y_{cm} = \frac{l}{2}cos(\theta)$
*(Quick check, if $\theta = 0$, do we get the correct values?)*

$x'_{cm} = \frac{l}{2}\theta'cos(\theta) + p'$ $\textrightarrow x'^2_{cm} = \frac{l^2}{4}\theta '^2 cos^2(\theta)+ p'^2 + l\theta 'p'cos(\theta)$
$y'_{cm} = -\frac{l}{2}\theta' sin(\theta)$ $\textrightarrow y'^2_{cm} = \frac{l^2}{4}\theta'^2sin^2(\theta)$

$v^2_{cm} = \frac{l^2}{4}\theta'^2 + p'^2 + l\theta'p'cos(\theta)$

$T = \frac{1}{2}m(\frac{l^2}{4}\theta'^2 + p'^2 + l\theta'p'cos(\theta)) + \frac{1}{2}mI\theta'^2$

$U = \frac{mgl}{2}cos(\theta)$

---

$L = \frac{1}{2}m(\frac{l^2}{4}\theta'^2 + p'^2 + l\theta'p'cos(\theta)) + \frac{ml^2}{24}\theta'^2 - \frac{mgl}{2}cos(\theta)$

Immediately you should see that $\frac{\partial L}{\partial p} = 0$
Meaning that $\frac{d}{dt}\frac{\partial L}{\partial p'} = 0$
$\frac{\partial L}{\partial p'} = mp' + \frac{1}{2}ml\theta'cos(\theta) = C_1$

Derivative with respect to time gives;
$mp'' + \frac{ml}{2}\theta''cos(\theta) - \frac{ml}{2}\theta'^2sin(\theta) = 0$

Ok I did it wrong on my PC at first by forgetting the Rotational Energy.
Because I was tired and upset, I wrote it down on paper cause it's faster.
Here you go:
![[IMG_20261005_143952_039.jpg]]

![[IMG_20261005_143956_798.jpg]]

## Ex. 3
**Non-Homogeneous ODE:**
$q = q_h + q_p$

This is the general solution for a function with the diff. equation;
$q'' + \omega_0^2 q = \omega_0^2 A sin(\omega t)$

Where $q_h = C sin(\omega_0 t + \delta)$ such that $q_p'' = -\omega_{0}^2 q_p$
The funny part here is that in the differential equation, it vanishes.

The particular solution is then;
$q_p = Dsin(\omega t)$ with $q_p'' = -\omega^2Dsin(\omega t)$

Substitute this in the ODE and you get;
$-\omega^2Dsin(\omega t) + \omega_0^2Dsin(\omega t) = \omega_0^2Asin(\omega t)$

$Dsin(\omega t)(\omega_0^2 - \omega^2)) = \omega_0^2A sin(\omega t)$
$D = \frac{A\omega_0^2}{\omega_0^2 - \omega^2}$
(in this case with $\omega_0 = \sqrt{\frac{k}{m}}$)
