# Welcome to the surf-pde wiki!

This small library solves the following surface PDEs using TraceFEM [1]:

## Second-order scalar PDEs:

### Fixed-surface Poisson problem:
```math
\alpha u - \nu \text{div}_{\Gamma}(\nabla_{\Gamma} u) = f, \quad \text{ on } \Gamma,
``` 
where $\alpha, \nu \in \mathbb{R}_+$.

### Fixed-surface Diffusion: 
```math
\alpha u_t -\nu \text{div}_{\Gamma}(\nabla_{\Gamma} u) = f, \quad \text{ on } \Gamma,
``` 
where $\alpha, \nu \in \mathbb{R}_+$.

### Evolving-surface Diffusion [2]:
```math
\begin{cases}
\begin{array}{rl}
\alpha(u_t + \mathbf{w} \cdot \nabla u) + (\text{div}_\Gamma \mathbf{w}) u - \nu \text{div}_{\Gamma}(\nabla_{\Gamma} u) = f, & \text{ on } \Gamma(t) \\ 
\nabla u \cdot \mathbf{n} = 0,& \text{ in } \mathcal{O}(\Gamma(t))
\end{array}
\end{cases}
``` 
where $\alpha, \nu \in \mathbb{R}_+$.

## Second-order Vector PDEs:

### Fixed-Surface (Tangential) Steady Stokes [3,4,5]
```math
\begin{cases}
\begin{array}{rl}
\alpha \mathbf{u}_T -2 \mu \mathbf{P} \text{div}_\Gamma (E_s (\mathbf{u}_T)) + \nabla_\Gamma p = \mathbf{f}, & \\ 
\text{div}_\Gamma \mathbf{u}_T = g, &
\end{array}
\end{cases} \text{ on } \Gamma
```
where $\alpha, \mu \in \mathbb{R}_+$.

### Fixed-Surface (Tangential) Unsteady Stokes [3,4,5]
```math
\begin{cases}
\begin{array}{rl}
\rho \frac{\partial \mathbf{u}_T}{\partial t} - 2 \mu \mathbf{P} \text{div}_\Gamma (E_s (\mathbf{u}_T)) + \nabla_\Gamma p = \mathbf{f}, & \\ 
\text{div}_\Gamma \mathbf{u}_T = g, &
\end{array}
\end{cases} \text{ on } \Gamma
```
where $\rho, \mu \in \mathbb{R}_+$.

### Fixed-Surface (Tangential) Navier-Stokes [3]
```math
\begin{cases}
\begin{array}{rl}
\rho (\frac{\partial \mathbf{u}_T}{\partial t} + \mathbf{u}_T \cdot \nabla_\Gamma \mathbf{u}_T) - 2 \mu \mathbf{P} \text{div}_\Gamma (E_s (\mathbf{u}_T)) + \nabla_\Gamma p = \mathbf{f}, & \\ 
\text{div}_\Gamma \mathbf{u}_T = g, &
\end{array}
\end{cases} \text{ on } \Gamma
```
where $\rho, \mu \in \mathbb{R}_+$.

### Evolving-Surface (Tangential) Navier-Stokes [6,7]
```math
\begin{cases}
\begin{array}{rlll}
\rho (\frac{\partial \mathbf{u}_T}{\partial t} + \mathbf{w}_N \cdot \nabla \mathbf{u}_T + w_N \mathbf{H} \mathbf{u}_T + \mathbf{u}_T \cdot \nabla_\Gamma \mathbf{u}_T) - 2 \mu \mathbf{P} \text{div}_\Gamma (E_s (\mathbf{u}_T)) + \nabla_\Gamma p & = & \mathbf{b}_T + 2 \mu \mathbf{P} \text{div}_\Gamma (w_N \mathbf{H}) + \frac{\rho}{2}\nabla_\Gamma w_N^2, & \text{ on } \Gamma(t) \\ 
\text{div}_\Gamma \mathbf{u}_T & = & -w_N \kappa, & \text{ on } \Gamma(t) \\
\mathbf{n} \cdot \nabla \mathbf{u}_T & = & 0, & \text{ in } \mathcal{O}(\Gamma(t)) 
\end{array}
\end{cases}
```
where $\rho, \mu \in \mathbb{R}_+$.

## References:
[1] Maxim A. Olshanskii, Arnold Reusken, and J¨org Grande. “A Finite Element Method for Elliptic Equations on Surfaces”. en. In: SIAM Journal on Numerical Analysis 47.5 (Jan. 2009), pp. 3339–3358. issn: 0036-1429, 1095-7170. doi: 10.1137/080717602. url: http://epubs.siam.org/doi/10.1137/080717602.

[2] Christoph Lehrenfeld, Maxim A. Olshanskii, and Xianmin Xu. A stabilized trace finite element method for partial differential equations on evolving surfaces. arXiv:1709.07117 [math]. Mar. 2018. url: http://arxiv.org/abs/1709.07117.

[3] Thomas Jankuhn, Maxim A. Olshanskii, and Arnold Reusken. “Incompressible fluid problems on embedded surfaces: Modeling and variational formulations”. In: Interfaces and Free Boundaries 20.3 (Nov. 2018). arXiv:1702.02989 [math-ph, physics:physics], pp. 353–377. issn: 1463-9963. doi: 10.4171/IFB/405. url: http://arxiv.org/abs/1702.02989.

[4] Maxim A. Olshanskii et al. A finite element method for the surface Stokes problem. Number: arXiv:1801.06589 arXiv:1801.06589 [math]. Jan. 2018. url: http://arxiv.org/abs/1801.06589.

[5] Philip Brandner et al. Finite element discretization methods for velocity-pressure and stream function formulations of surface Stokes equations. arXiv:2103.03843 [cs, math]. Feb. 2022. url: http://arxiv.org/abs/2103.03843.

[6] Maxim A. Olshanskii, Arnold Reusken, and Alexander Zhiliakov. Tangential Navier-Stokes equations on evolving surfaces: Analysis and simulations. arXiv:2203.01521 [cs, math]. Mar. 2022. url: http://arxiv.org/abs/2203.01521.

[7] Maxim A. Olshanskii, Arnold Reusken, and Paul Schwering. An Eulerian finite element method for tangential Navier-Stokes equations on evolving surfaces. arXiv:2302.00779 [math-ph]. Feb. 2023. url: http://arxiv.org/abs/2302.00779.
