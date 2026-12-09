![[extra_problems_blok1.pdf]]
---

### Notes
Similar to [[6.24 ***]] we have to again use Fermat's principle. Only this time $n = n_0\sqrt{1-\beta r^2}$.

$T = \int \frac{n_0}{c}\sqrt{1 - \beta r^2}ds$, but since the problem states we can make it two-dimensional we can say that $n(r) = n(y)$.

$T = \frac{n_0}{c} \int \sqrt{1 - \beta y^2}\sqrt{1 + y'^2}dx$

The usual Euler-Lagrange:
$\frac{\partial f}{\partial y} = \frac{d}{dx}\frac{\partial f}{\partial y'}$
Could work, but Beltrami Identity works better here: (see [[6.22 ***]])
$f - y'\frac{\partial f}{\partial y'} = const.$

$\frac{\partial f}{\partial y'} = \frac{y'\sqrt{1 - \beta y^2}}{\sqrt{1 + y'^2}}$
---
### 1.a
$T = \frac{n_0}{c} \int \sqrt{1 - \beta y^2}\sqrt{1 + x'^2}dy$

Since $\frac{\partial f}{\partial x} = 0$ meaning that $\frac{\partial f}{\partial x'} = const$

$\frac{\partial f}{\partial x'} = \frac{x'\sqrt{1-\beta y^2}}{\sqrt{1+x'^2}} = C_1$
Solve for y

### 1.b
You simply have to plug in the equation $y=Asin(\gamma x)$ and show that it solves for the differential equation. 

The last part is really just understanding that the tangent of $\theta_0$ is equal to $\frac{dy}{dx}$ and solving it.