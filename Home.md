# Welcome to the surf-pde wiki!

This small library solves the following surface PDEs using TraceFEM:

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
### Evolving-surface Diffusion: 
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

### Fixed-Surface Steady Stokes
```math
\begin{cases}
\begin{array}{rl}
\alpha \mathbf{u}_T -2 \mu \mathbf{P} \text{div}_\Gamma (E_s (\mathbf{u}_T)) + \nabla_\Gamma p = \mathbf{f}, & \\ 
\text{div}_\Gamma \mathbf{u}_T = g, &
\end{array}
\end{cases} \text{ on } \Gamma
```
where $\alpha, \mu \in \mathbb{R}_+$.
### Fixed-Surface Unsteady Stokes
```math
\begin{cases}
\begin{array}{rl}
\alpha \frac{\partial \mathbf{u}_T}{\partial t} - 2 \mu \mathbf{P} \text{div}_\Gamma (E_s (\mathbf{u}_T)) + \nabla_\Gamma p = \mathbf{f}, & \\ 
\text{div}_\Gamma \mathbf{u}_T = g, &
\end{array}
\end{cases} \text{ on } \Gamma
```
where $\alpha, \mu \in \mathbb{R}_+$.

### Fixed-Surface Navier-Stokes

### Evolving-Surface Navier-Stokes

