# 2. A sonic obstruction allowing weak profiles

Use the notation of [Section 1](README.md). Consider a radial weak solution of the full conservation laws satisfying the physical entropy inequality in conservative form $\partial_t(\rho S)+\operatorname{div}(\rho u S)\ge0$. Assume

$$
y=r/\tau^b,\quad u=\tau^{-a}U(y),\quad c=\tau^{-a}C(y),\quad
\rho=\tau^{-d}R(y),\quad a=1-b,\quad 0<b<1.
$$

Let $U,C$ be essentially bounded on the positive half-line and $R,P=RC^2/g$ positive a.e., with $R^{2/3}/C^2$ bounded and $P$ bounded below by a positive constant in some neighborhood of zero. Assume uniformly bounded energy on a fixed ball. No profile BV, continuity at sonic points, or prescribed number of shocks is required.

**Conclusion.** $d=3a$ and $1/b\le 3-\sqrt3$. In particular $a\le h<1/4$, excluding the required rate. A pressure value assigned just at zero without a positive lower bound nearby is outside this result.

### Flux regularity

Put $v=U+by$, $j=Rv$, $F=y^2 j$, and $n=3b-d$. Energy on a fixed nontrivial similarity shell scales like $\tau^{n-2a}$, so $n\ge2a>0$. The mass equation gives $F'=ny^2R$, with zero integration constant at zero since $R$ is bounded. Thus $j>0$ for $y>0$. On compact subintervals of $(0,\infty)$, $v,R$ are bounded below by positive constants by their upper bounds and the flux product. So are $C,P$ by the inverse entropy bound. Near zero $R,C$ are bounded below by the pressure hypothesis, whence $v$ is comparable to $y$.

For transparency, a density $Q$ of scaling exponent $e$ with radial flux $L$ of exponent $e+a$ and source $N$ of exponent $e+1$ obeys in profile variables

$$
[y^2(L+byQ)]'=(3b-e)y^2 Q+y^2 N .
$$

This follows by substitution against test functions away from zero. Use the triples $(R,RU,0)$, $(RU,RU^2+P,2P/y)$ and $(E,U(E+P),0)$ with $E=RU^2/2+P/(g-1)$ and exponents $d,d+a,d+2a$. The moving fluxes divided by $y^2$ are $j,M=jU+P,D=vE+UP$. All are locally Lipschitz. Consequently so are

$$
J=M+byj=jv+P,\qquad H=(D+by M+(by)^2j/2)/j=v^2/2+5P/(2R).
$$

### The first sonic point

Write $L_0=J/j$. Algebra gives $H=(5/2)L_0v-2v^2$, so

$$
(v-5L_0/8)^2=\Delta=(5L_0/8)^2-H/2\ge0 .
$$

The smaller root has $v<C$, the larger $v>C$ when physical. Equality means $v=C$. Initially the smaller root holds by the bounds at zero.

With $s=\log(P/R^g)$ and $q=2a-2d/3$, physical entropy is $s-q\log\tau$. Its inequality reads

$$
(Fs)'\ge ny^2Rs-q y^2R.
$$

Thus $Fs$ has locally bounded variation on the open half-line (subtract an absolutely continuous primitive to obtain a nondecreasing representative), and so does $s$, with no downward jumps. Where two physical roots exist the smaller has strictly larger entropy. Indeed $\exp s=j^{1-g}(L_0-v)v^g$. For $z=v/L_0$, the derivative of $\log[(1-z)z^g]$ is $(5-8z)/(3z(1-z))$. At equal distances from $5/8$ the negative derivative on the right has larger magnitude than the positive derivative on the left.

Hence the smaller branch persists up to the first zero of $\Delta$. More explicitly, at any point with positive discriminant the admissible limiting states are separated, and their entropies distinct. Each side has a unique essential state limit by the one-sided BV limits of $s$ and continuity of the fluxes. An unphysical limiting root is excluded by the local positive bounds. Each side must therefore use a single branch near that point up to null sets. A first switch from smaller to larger would decrease entropy. On the smaller branch the state is locally Lipschitz by inversion, then smooth by the flux equations. There $v s'=-q$ by smooth energy conservation. Bounded $s$ and $v\asymp y$ at zero force $q=0$. A first zero $y_*>0$ must occur since $v=by+O(1)$ eventually exceeds bounded $C$.

### Compatibility without differentiating the weak state

At $y_*$ the branches coalesce and all state variables have a common essential limit on both sides. The flux equations give classical derivatives of the continuous fluxes there by averaging their right sides. Thus $\Delta'(y_*)=0$ at this interior minimum. One can realize all three flux derivatives by finite trial state derivatives. Take the trial functions $v_0=5L_0/8$, $R_0=j/v_0$, $P_0=j(L_0-v_0)$ and $U_0=v_0-by$. They reproduce $j,J$ exactly, and their enthalpy differs from $H$ by $2\Delta$, of zero value and derivative at the point. They therefore satisfy all three conservation equations to first order there. No derivative of the actual state at the sonic point has been assumed.

At this positive state the ordinary primitive equations follow by the product rule for the trial derivatives, including $v s'=-q=0$. Apply (1) of Section 1 at this one jet with $W_*=3C-U$ in profile variables. Its left side after scaling is

$$
(a-b\sigma)y^\sigma W_*+(v-C)(y^\sigma W_*)'.
$$

The second term and entropy term vanish. Thus

$$
(a-b\sigma)y_*^\sigma(2C+by_*)=-\sigma y_*^{\sigma-1}(U+\sqrt3 C)^2\le0 .
$$

This proves $a\le b\sigma$, as asserted.


