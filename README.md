# Two obstructions to rapid radial Euler implosion

周惠民 · 清华大学 · [Physics Commons PC-2404](https://openrsi.foundation/openrsi-physics/commons/p/PC-002404/)

**Partial result.** A rapid classical radial implosion must develop exceptionally large spatial gradients. Independently, a bounded radial similarity profile with pressure bounded below near its center cannot pass the rate test even if entropy shocks are allowed. Neither result excludes general three-dimensional flow, time-dependent shock patterns without similarity, or classical radial flow with sufficiently fast gradient growth.

Use $g=5/3$, signed radial velocity $u$, $c=\sqrt{g\theta}$, $S=\log(p/\rho^g)$, $\tau=T-t$. Put

$$
\sigma=2-\sqrt3,\qquad h=\sigma/(1+\sigma),\qquad B=1/(4h)=(3+\sqrt3)/4.
$$

## 1. A gradient threshold without any similarity ansatz

Consider classical spherical Euler flow on a fixed ball through times $t_0\le t<T$, regular at the center with $u(t,0)=0$, positive density and pressure, uniformly bounded total energy there and bounded $\rho^{2/3}/\theta$. Assume $|u|+c$ stays bounded on each closed annulus away from zero. Suppose for some $1\le k\le6/5$ and fixed $K\ge1$,

$$
|u_r|+|c_r|\le K\tau^{-k}.
$$

Then on the ball

$$
\sup r^\sigma(3c-u)_+ = O(1),\qquad
\sup (|u|+c)=O(\tau^{-kh}).
$$

Consequently **every** physical rate integral in the question is finite near collapse if $k<B$. This concerns the norm on the ball, hence also the global test for an isolated focus with bounded exterior amplitudes. At $k=B$ the conclusion on integrability still holds for $\gamma<1$. In particular any rapid isolated classical radial example must have unbounded $\tau^k\|(|u_r|+|c_r|)\|_\infty$ for every $k<B$.

### Proof

Start late enough that $\tau\le1$. With $D_\pm=\partial_t+(u\pm c)\partial_r$, $W=3c-u$, $Z=3c+u$, and $\beta=1/[g(g-1)]$, one has

$$
D_-W=-2cu/r+\beta c D_-S,\qquad
D_+Z=-2cu/r+\beta c D_+S.
$$

Indeed the material derivatives of $S,c,u$ are respectively zero, $-c(u_r+2u/r)/3$ and $-3cc_r+\beta c^2S_r$. Completing the square gives the crucial identity

$$
D_-(r^\sigma W)=-\sigma r^{\sigma-1}(u+\sqrt3 c)^2+\beta r^\sigma c D_-S. \tag{1}
$$

The entropy error must be estimated even where $u$ is large and positive, since $W$ alone need not control $c$ there.

Write $m=4\pi\int_0^r \rho(t,z)z^2\,dz$. Uniform control of $\int\rho^{5/3}\,dx$ follows from the inverse entropy bound and internal energy. Thus $m\le C r^{6/5}$ by Hölder. Mass is transported and $D_\pm m=\pm4\pi r^2\rho c$. Start sufficiently late that material curves ending in a fixed small center neighborhood cannot cross a surrounding fixed annulus backwards before the initial slice, by the uniform velocity bound on that annulus. Thus $S=S_0(m)$ there by transport, with $S_0$ induced by that slice. Choose $R$ much smaller than this fixed neighborhood. Then $|S_0'(m)|\le C m^{-2/3}$ since initially $\rho$ is positive and $S_r$ bounded. On any one acoustic characteristic segment in this ball,

$$
\int r^{-1/8}|dS|\le C\int_0^{CR^{6/5}} m^{-2/3-5/48}\,dm=:\epsilon(R)\to0. \tag{2}
$$

Only monotonicity of mass on the ray is used. Fix $t<T$ and let $A=1+\sup r^\sigma W_+$ over $[t_0,t]\times[0,R]$. Below $C$ is independent of $R,t$, while $C_R$ may depend on the initial and boundary values for this cylinder. For $s\le t$, write $\tau_s=T-s$. Lipschitz interpolation gives

$$
\sup_{r\le R} W_+(s,r)\le C_R+C A^{1/(1+\sigma)}\tau_s^{-kh}. \tag{3}
$$

Indeed take $\ell=(A\tau_s^k/K)^{1/(1+\sigma)}$. Outside $\ell$ use the weight, inside compare to the value at $\min(\ell,R)$ using $|W_r|\le3K\tau_s^{-k}$. When $\ell>R$ the boundary value is bounded by $C_R$.

We claim $r^{\sigma+1/8}c\le C_R+C A$ throughout. For $u\le0$ this follows immediately with $R\le1$. Otherwise trace the plus ray backwards while $u>0$ to the initial slice or a zero of $u$ (possibly at the center), say $(s,x)$. It moves outward in forward time. On this segment $3c\le Z$, so (2) and Gronwall yield $Z\le2H$ with $H=Z(s,x)$, for all sufficiently small $R$. Hence $r\le x+2H\tau_s$. Initial values cost only $C_R$. At a zero of $u$, $H=W(s,x)=3c(s,x)$. If $r\le2x$ the claim follows from $x^\sigma H\le A$.

Otherwise $r\le4H\tau_s$. Two bounds on $H$ are needed. First (3) implies either $H\le2C_R$ or $H^{1+\sigma}\tau_s^{k\sigma}\le C A$. Second,

$$
H\le C\tau_s^{-3k/8}.
$$

Indeed $S_0$ is bounded above on these labels, so $\rho\ge C^{-1}c^3$. On the interval from $x$ to $x+H\tau_s^k/(6K)$ we have $c\ge H/6$. This interval lies inside a fixed larger center neighborhood for small $R$ and late times, since comparison with $c$ at a fixed small radius $L>R$ gives $H\tau_s^k/(6K)\le (L-x)/2+C_L\tau_s^k$. Choose $L$ inside the label neighborhood and handle earlier compact times by enlarging $C$. The internal energy thus dominates a constant times $H^5(H\tau_s^k)^3$. Combining the bounds in the large $H$ case gives

$$
r^{\sigma+1/8} c \le C A\,\tau_s^{(1-3k/8)/8-\sigma(k-1)}\le C A,
$$

since the exponent is positive even at $6/5$. This proves the claim.

Trace each minus ray backwards to the initial slice or $R$ (the speed at zero is strictly negative). Dropping the square in (1) and using (2) gives $A\le C_R+\beta\epsilon(R)(C_R+C A)$. Fix $R$ small enough to absorb the last term. Now (3) controls $|u|+c$ for $u\le0$ up to a constant factor. For $u>0$ the plus-ray estimate gives the same bound using $\tau_s\ge\tau_t$. Integrating $\tau^{-kh(3+\gamma)}$ proves the assertion.



## Scope and literature

[Section 2](Similarity.md) gives a separate weak-profile theorem. The number $3-\sqrt3$ itself is familiar. [Golding, Henderson and Silvestre, §§2.4–2.5](https://arxiv.org/abs/2605.20426) discuss the kinetic test and this ceiling for known smooth and continuous examples. See also [Jenssen and Tsikkou](https://arxiv.org/abs/2211.04309) for radial positive-pressure blowup. The contributions here are a time-dependent estimate with no limiting profile and a flux argument imposing sonic compatibility even without a prescribed piecewise regular shock structure. Neither proof assumes a classification theorem.

[Chen, Shkoller and Vicol](https://arxiv.org/abs/2605.00808) allow zero pressure at the very center. This loses the regular initial entropy used above. [Jiang et al.](https://arxiv.org/abs/2611.02970) treat very hard potentials outside the physical range here. The spatially homogeneous density blowup in [Caja-Lopez et al.](https://arxiv.org/abs/2611.05236) fails bounded local mass. We do not construct a kinetic lift.

The file trace.jsonl contains selected timestamped shell excerpts and outputs or summaries from the AI-assisted research session. The two local research helpers query GitHub issues and extract arXiv text respectively. The SymPy checks are standalone. They verify algebra only.
