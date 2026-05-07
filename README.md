# Vortex Dynamics and Dissipation in Holographic Superfluids: From DGPE Simulations to AdS/CFT
## INTRODUCTION
#### This project explores the interface of string theory and condensed matter physics. We use AdS/CFT correspondance to map the gravitational physics of a charged black hole in 4D Anti-De-Sitter(AdS) space to the 3D (2+1D)dynamics of a superfluid on the boundary. This project studies vortex dynamics, dissipation, relaxation in holographic superfluids using the AdS/CFT correspondance. We combine bulk gravitational calculations of holographic superconductors with boundary simulations based on dissipative Gross-Pitaevskii eqiation (DGPE).

## MOTIVATION
#### Understanding dissipation and vortex dynamics in strongly coupled quantum fluids remains an important problems in condensed matter physics, superfluidity and holography. Using AdS/CFT correspondance, strongly interacting quantum systems can be mapped to gravitational dynamics in higher-dimensional Anti-de-Sitter (AdS) spacetime. This project explores how black hole physics influences the dynamics of vortices and relaxation processes in boundary superfluids.

## MATHEMATICAL MODELS
#### 1. Boundary DGPE Model: modification of Gross-Pitaevskii equation(GPE) used to account for energy loss & thermal fluctuations in a Bose-Einstein Condensate(BEC). DGPE is essential for simulating how a system reaches equilibrium or how vortices decay.
#### $\Large (i - \gamma) \hbar \dfrac{\partial \psi}{\partial t} = [- \frac{\hbar^2}{2m} \nabla^2 + V_{ext}(r) + g |\psi(r,t)|^2 - \mu] \psi(r,t)$
#### where $i \hbar \partial_t \psi \longrightarrow$ standard unitary evolution
####       $- \gamma \hbar \partial_t \psi \longrightarrow$ dissipation (It forces the system to move toward the lowest energy state. In holography, it represents Black ####       hole absorbing energy)
####       $- \frac{\hbar^2}{2m} \nabla^2 \longrightarrow$ Kinetic energy/Dispersion (it makes the wave spread out)
####       $g |\psi(r,t)|^2 \longrightarrow$ Non-linear interaction (makes the particles repel each other & creating the superfluid pressure)
####       $-\mu \longrightarrow$ Chemical potential (sets the background density of fluid)

#### 2. Background Geometry: We use planar Schwarzchild $AdS_4$ Black hole where metric is defined by-
#### $\Large ds^2 = \frac{L^2}{z^2} (-f(z) dt^2 + \frac{dz^2}{f(z)} + dx^2 + dy^2)$
#### where $f(z) = 1- \frac{z^3}{z_{h} ^3} \longrightarrow$ planar Schwarzchild $AdS_4$ blackening function 
####        $f(z) \longrightarrow$ 1 as $z \longrightarrow$ 0 (boundary); $f(z_h) = 0$ (horizon) 
####       $L \longrightarrow$ AdS radius, $z \longrightarrow$ bulk radial coordinate

#### 3. Holographic Superconductor Setup (HHH Model): We use Hartnoll–Herzog–Horowitz (HHH) model where a charged scalar field is coupled to Einstein-Maxwell theory in asymptotically AdS spacetime. Below a critical temperature, the scalar field condenses near the black hole horizon, corresponding to superconducting order in the boundary theory. We work in the probe limit of the Hartnoll–Herzog–Horowitz (HHH) holographic superconductor model, where the bulk spacetime geometry is fixed and matter fields evolve on a static AdS black hole background. The coupled Maxwell–scalar action is given by:
#### $\Large S = \int d^4(x) \sqrt{-g} [-\frac{1}{4} F_{\mu \nu} F^{\mu \nu} - |(\partial_{\mu} - iqA_{\mu})\phi|^2 - m^2|\phi|^2]$
#### where $F_{\mu \nu} $ is the Maxwell field strength and $\partial_{\mu} - iqA_{\mu}$ is the covariant derivative term

#### In this approximation, the scalar and gauge fields do not backreact on the spacetime metric, simplifying the numerical analysis while preserving the essential superconducting physics.

## NUMERICAL SIMULATION
#### Task 1 (Static): Use the shooting method to find the bulk profile $\Phi(z)$ when the boundary source is zero. The resulting bulk profile provides the equilibrium value of the condensate <O> below Tc (critical temperature). This determines the static "ground state" of the superconductor.
#### Task 2 (Dynamic): Introduce a small fluctuation $\delta\Phi(x,t)$. Slove the wave equation to find the complex frequencies $\omega_{QNM}$. The QNMs tells how the superconductor rings. They determine relaxation time $\tau \propto 1/\Im(\omega)$
#### Task 3 (Vortices): We have data- amplitude of order parameter <O>(T) & decay rate $\Gamma$ of perturbations from the QNMs. We connect these bulk properties to a boundary simulation. We solve the time-dependent DGPE(Dissipative Gross-Pitaveski equation) for a boundary wavefunction $\psi(x,t)$:

####           $\Large \Gamma \dfrac{d\psi}{dt} = K\nabla^2 \psi + \alpha(T) \psi - \beta(T)|\psi|^2 \psi + ... $
#### The coefficients ($\Gamma$, $K$, $\alpha$, $\beta$) are derived from the bulk black hole properties(QNMs, temeprature, order parameter).
