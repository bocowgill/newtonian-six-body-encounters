# Six bodies with a regular three-body encounter between two long flights

> **Informal draft, December 26, 2026.** See the [proof audit](AUDIT.md) for the route used in the completed Lean proof.

This note concerns a single interacting six-body system. It proves a conditional null-set theorem by using both the incoming and outgoing motion at the same encounter. The proof controls how much changes to the three distant bodies can change the near motion. This dependence matters for inverse-square gravity.

## 1. Conditions on the encounters

Fix six positive masses, a compact regular initial set \(K\), a time bound \(T>0\) and constants \(0<c<1<C\), \(s_0\ge2\). Use the equations of [the reduction](PhaseVolume.md). At a regular time \(t_0\in[0,T]\) and scales \(V\ge2\), \(R>0\) define
\[
  L=V^2R,\quad s=V^3(t-t_0),\quad
  Q_i(s)=V^2 q_i(t_0+s/V^3),\quad U_i(s)=v_i(t_0+s/V^3)/V.
\]
The scaled motion satisfies the same equations. A center and its velocity always mean the mass-weighted averages for the indicated labels. For a binary in these variables use its relative state \((x,\dot x)\), where the dot is a derivative in scaled time. Write \(e_K=|\dot x|^2/2-(m_i+m_j)/|x|\) for its energy per unit reduced mass.

Consider the following conditions, with \(L\) sufficiently large in terms of \(c,C,s_0\).

1. On \([-s_0,s_0]\) the distances within a specified triple \(D\) are in \([c,C]\). At \(s=0\) every distance involving a label outside \(D\) is in \([cL,CL]\). All scaled velocities are bounded by \(C\) throughout the intervals in these conditions.
2. In each time direction choose a pair inside \(D\), possibly different in the two directions. Write \(\lambda=|s|\) for the outward time in that direction. From \(s_0\) to a time \(S_\pm\in[cL,CL]\), the pair has
\[
        c\le |x|\le C,\qquad e_K\le-c,\qquad |x\times\dot x|\ge c .
\]
The five centers are this binary and the four singles. All particle distances **between** distinct centers, and all distances of distinct centers themselves, are at least
\[
                          c\min(\lambda,1+S_\pm-\lambda).
\]
3. At each endpoint \(S_\pm\) two of those centers are within \(C\) of one another, with at least one of the two labels or groups outside \(D\). Both full intervals are regular and in the physical time range \([0,T]\).

**Theorem.** The set of initial states in \(K\) admitting such encounters at arbitrarily large \(V\) has measure zero. The constants are uniform over the sequence, and changing the labels with the encounter is allowed.

This covers an isolated binary–single interaction of bounded scaled duration with incoming and outgoing binaries of uniformly nondegenerate elliptic shape, when the other centers have comparable long flights between close approaches. It does not assert that every noncollision singularity has such a sequence.

## 2. Comparing the central motions

We will estimate a volume in the instantaneous phase space at \(t_0\). Fix the **relative** positions and velocities of \(D\) at \(s=0\). Compare any two motions meeting the conditions with those same internal data. The exterior positions, exterior velocities and translation and velocity of \(D\) are allowed to differ. Fix the chosen binary on each side. We show that for \(h=\alpha L\), with \(\alpha>0\) sufficiently small and fixed, the two velocities of each of the two centers in \(D\), measured relative to the triple center at \(h\), differ between the two motions by \(O(1/L)\). The same assertion holds at \(-h\).

Treat one side with time \(\lambda\) increasing away from zero. The exterior distances remain at least \(cL/2\) until \(h\) by the velocity bound and initial distances, if \(\alpha<c/(4C)\). Decrease \(\alpha\) so \(2h<S_\pm\). The force per unit mass from each exterior body has magnitude \(O(L^{-2})\), and its differences on the triple are \(O(L^{-3})\) times the distance between the two triple members. This last estimate follows from the derivative bound on the Newtonian force, since the triple has diameter at most \(C+2Ch\), and we can decrease \(\alpha\) again to keep all intervening segments far from the exterior. The center velocity of \(D\) thus changes by \(O(1/L)\). On any fixed interval \([0,s_1]\), \(s_1\ge s_0\), the relative motions of the triple differ by \(O_{s_1}(L^{-3})\), by the uniform lower distance bound and Grönwall's inequality on the relative equations. The force comparison here only uses the small **difference within each triple**. The two exterior configurations need not be close.

For larger \(\lambda\) let \(y\) be the position of the third particle relative to the chosen pair center, and let \(m=m_i+m_j\), \(m_D=\sum_{k\in D}m_k\). Choose \(s_1\) large in terms of \(c,C,s_0\). Then \(|y|\ge c\lambda\) and \(|x|\le C\) on \([s_1,h]\), and
\[
 \begin{split}
   x''&=-m x/|x|^3+f(x,y)+f_0,\\
   y''&=-m_D y/|y|^3+g(x,y)+g_0 .
 \end{split}
\]
Primes in these two equations are derivatives in \(\lambda\). The exterior terms obey \(|f_0|\lesssim L^{-3}\), \(|g_0|\lesssim\lambda L^{-3}\). The remaining terms obey, for differences between the two motions denoted by \(\Delta\),
\[
 \begin{split}
 |f|&\lesssim\lambda^{-3},&
 |\Delta f|&\lesssim\lambda^{-3}|\Delta x|+\lambda^{-4}|\Delta y|,\\
 |g|&\lesssim\lambda^{-4},&
 |\Delta g|&\lesssim\lambda^{-4}|\Delta x|+\lambda^{-5}|\Delta y|.
 \end{split}                                                       \tag{57}
\]
Indeed \(f\) is a fixed mass multiple of a difference of the third body's field across \(x\). In the mean field of the pair at \(y\) the term of degree one in \(x\) cancels because the expansion is about the center of mass. The derivative of order \(j\) of \(z/|z|^3\) is bounded by \(C_j|z|^{-2-j}\), by homogeneity and compactness of the unit sphere. Taylor's formula gives (57), including the first derivative bounds. If the segment between the two \(y\)'s comes too close to zero, then \(|\Delta y|\ge c\lambda/2\) and the separate absolute bounds give the same estimates.

### Controlling the oscillation of the binary

A direct Lipschitz bound on the binary equation over an interval of length \(h\) would give an exponential loss. Instead let \(\phi_t\) be the Kepler flow for \(x''=-m x/|x|^3\) on negative-energy states \(a=(x,x')\) with nonzero angular momentum. Set
\[
       \omega(a)=(-2e_K(a))^{3/2}/m,\qquad F_\theta(a)=\phi_{\theta/\omega(a)}(a).
\]
This is a smooth circle action of period \(2\pi\). For completeness, the conserved specific angular momentum \(l\ne0\) confines motion to a plane with polar angular speed \(|l|/r^2\). For \(u=1/r\) the radial equation gives \(u_{\varphi\varphi}+u=m/|l|^2\). Thus \(r=(|l|^2/m)/(1+e\cos(\varphi-\varphi_0))\), with \(e^2=1+2e_K|l|^2/m^2<1\) by substitution in the energy. The ellipse has semimajor axis \(-m/(2e_K)\) and semiminor axis equal to the semimajor axis times \(\sqrt{1-e^2}\). Dividing its area by the areal speed \(|l|/2\) gives \(2\pi/\omega\), including the circular case. Energy preservation gives the group law. Smooth dependence follows from the smooth vector field away from zero. On a compact set of these elliptic states and all its Kepler phases the action and its derivatives are uniformly bounded, since the circle and the set are compact.

On either perturbed orbit take \(\theta(s_1)=0,\ \theta'=\omega(a)\), and \(z=F_{-\theta}(a)\). Then
\[
             a=F_\theta(z),\qquad
             z'=D_a F_{-\theta}(a)(0,f+f_0),\qquad
             \theta'=\omega(z).
\]
The Kepler vector field cancels in \(z'\) because \(F\) commutes with \(\phi\). All the states lie in the compact region required for uniform derivative bounds by condition 2 and the velocity bound. Smooth maps on this region have uniform Lipschitz estimates between any two of its points, by local bounds and compactness. In particular
\[
 \begin{split}
 |\Delta a|&\lesssim |\Delta z|+|\Delta\theta|,\qquad
 |\Delta\theta'|\lesssim|\Delta z|,\\
 |\Delta z'|&\lesssim \lambda^{-3}(|\Delta z|+|\Delta\theta|)
                    +\lambda^{-4}|\Delta y|+L^{-3},\\
 |\Delta y''|&\lesssim \lambda^{-3}|\Delta y|
                 +\lambda^{-4}(|\Delta z|+|\Delta\theta|)+\lambda L^{-3}.
 \end{split}
\]
For \(B(s)=\sup_{s_1\le u\le s}(|\Delta z(u)|+|\Delta y'(u)|)\), integration gives
\[
           B(s)\le C s^2 L^{-3}
                         +C\int_{s_1}^s u^{-2} B(u)\,du .
\]
Here we used \(|\Delta\theta(u)|+|\Delta y(u)|\lesssim L^{-3}+u B(u)\) and the fixed-interval estimate at \(s_1\). The kernel \(u^{-2}\) is integrable. Grönwall gives \(B(h)\lesssim h^2L^{-3}\lesssim1/L\). The two center velocities relative to the triple center are fixed mass multiples of \(y'\). This proves the comparison on both sides, with the outward velocities converted to the common forward-time sign.

## 3. Two constraints from the neighboring contacts

At \(s=0\) replace the triple by its center. For the four resulting points take either orientation of each edge \(e=ij\), consistently in both directions. Define
\[
              X_e=(q_i-q_j)/R,\qquad P_e=(v_i-v_j)/V .
\]
Thus \(|X_e|+|P_e|\lesssim1\). Each endpoint specifies an edge \(e_\pm\) of these four points, by collapsing the part of the triple in the specified contact to the triple center. Fix these choices, including the actual labels of the contacting centers. On each nonempty fiber of fixed internal triple data there are bounded vectors \(b_\pm\), **constant on that fiber**, such that
\[
 \left|X_{e_\pm}\ \pm a_\pm(P_{e_\pm}+b_\pm)\right|\le d,\qquad
          a_\pm=S_\pm/L\in[c,C],\qquad d=C_1(1+\log L)/L .       \tag{58}
\]
The times \(a_\pm\) can vary over the fiber. To get \(b_\pm\) choose one reference motion on it. Use the forward velocity relative to the triple center of the contacting member of the triple at \(s=\pm h\), with the sign of that member in the oriented edge. If the contact is between two exterior bodies, take \(b_\pm=0\). At \(\pm h\) the scaled relative velocity for the edge of actual contacting centers is \(P_{e_\pm}+b_\pm+O(1/L)\). This follows from Section 2 and the \(O(L^{-2})\) accelerations of the exterior bodies and the triple center up to \(h\).

To check the error in position, track each actual contacting center, using the same collection of labels back to zero. Its acceleration \(A\) in scaled variables has size \(O((1+\lambda)^{-2})\) up to \(h\), and \(O(\lambda^{-2}+(1+S_\pm-\lambda)^{-2})\) thereafter. The fixed initial interval uses the pairwise lower bounds, and later internal forces cancel in each center. Uniform motion with its velocity at \(h\) incurs endpoint error at most
\[
       \int_0^h \lambda |A(\lambda)|\,d\lambda
            +\int_h^{S_\pm} (S_\pm-\lambda)|A(\lambda)|\,d\lambda
                        \lesssim 1+\log L .
\]
At zero, replacing the contacting part of the triple by its center costs \(O(1)\) in scaled position. At the endpoint the two centers are within \(C\), and the velocity error contributes \(O(S_\pm/L)\). Dividing by \(L\) gives (58).

The two conditions together save a factor \(O(d^4)\) in the relative volume, including when they concern the same edge.

* For distinct edges they are members of a forest. At fixed \(P_e\) each corresponding \(X_e\) is in a tube of radius \(d\) about a bounded line segment. Its volume is \(O(d^2)\).
* For the same edge subtract the two vector equations up to error \(2d\). Since \(a_++a_-\ge 2c\), \(P_e\) lies within \(O(d)\) of the segment joining \(-b_+\) to \(-b_-\). This saves \(O(d^2)\) in velocity. At fixed \(P_e\) either test saves \(O(d^2)\) in position.

The choice of reference motion is used only to bound the volume of each individual fiber. No measurable choice is needed.

## 4. The phase estimate and the time count

Write \(H=RV\) in this section only. In physical coordinates the total center position and velocity range over a bounded set by the initial compactness and the time bound. Total angular momentum is bounded too. The relative coordinates inside \(D\) contribute at most \(C V^{-6}\), from two positions of size \(O(V^{-2})\) and two velocities of size \(O(V)\).

For the remaining four centers use the distinct tested edges as coordinates within each connected component of their forest, followed by successive relative joins of the component centers to a single tree. Use the same transformations on velocities. The Jacobian is a nonzero constant depending only on masses and combinatorial choices. All three relative positions are \(O(R)\) and velocities \(O(V)\), so the cost before restrictions is \(O(H^9)\). At least one join between components remains. Fix everything except the last join, with position \(x\) and velocity \(u\) in physical units. The angular momentum is the sum of terms already fixed and \(\mu x\times u\), with \(\mu>0\) the reduced mass of the join. This identity follows by expanding the sum of the mass-weighted cross products about the two component centers and their common center. The angular momentum bound saves a further factor \(O(\min(1,H^{-2}))\). Indeed the velocity at fixed \(x\ne0\) has volume at most \(C V\min(V^2,|x|^{-2})\) by projection to \(x^\perp\), and integration over the position ball proves the claim uniformly in the fixed terms. The tests (58) do not use the last join once the internal data are fixed. Thus at one physical time the full phase volume is at most
\[
                C V^{-6}H^9 \min(1,H^{-2})d^4 .                 \tag{59}
\]
These volume estimates can use Borel encounter sets. For example, work first on compact sets of phase points and endpoint times whose solutions stay bounded with all pair distances bounded below by \(1/j\) throughout the interval. Such restrictions with closed bounds are compact by continuous dependence and continuation on compact subsets of the regular region. The encounter inequalities are closed there, including the uniform inequalities on time intervals, by rescaling the intervals to fixed domains. Projection of a compact set is compact. A countable exhaustion suffices, and one may impose the conserved bounds directly. Fubini then applies to the fibers above.

For the counting step take \(V,R\) dyadic. This suffices with enlarged constants. In fact an encounter with original scales \(V_0,R_0\) supplies a whole interval of times \(|t-t_0|\le\delta V_0^{-3}\) at which the hypotheses hold with relaxed constants and \(V\le V_0<2V,\ R\le R_0<2R\). Keep the original physical endpoints. The new scaled times are obtained by an additive shift of at most \(\delta\) in the old units and a factor between \(1/8\) and 1. Choose a fixed new central interval, for instance with radius \(s_0+2\), taking \(\delta<1\). Its additional portions lie in the old separated region where the binary and all other interparticle distances have a positive lower bound. The central upper bound follows from bounded velocities. On the new outward intervals the old bounds scale by bounded factors, with the shift absorbed using \(\lambda\ge s_0+2\) and the unchanged physical endpoints. The exterior distances at the shifted origin change by bounded amounts in old scaled units. These arguments apply for all sufficiently large \(L\) in terms of the fixed constants. Any bounded range of smaller \(L\) can instead use just the instantaneous position and velocity bounds for this interval, with comparable dyadic \(R\), omitting both ray tests.

The Newtonian vector field has divergence zero, so at each time the flow preserves volume on its regular domain by the Jacobian equation and uniqueness. Integrating over \([0,T]\) and dividing by the supplied duration bounds the measure of initial points with an encounter at given dyadic scales by \(C V^3\) times (59). When \(H\le1\), omitting both tests gives \(O(V^{-3})\). When \(H\ge1\) the bound is
\[
             C V^{-3}(RV)^7\frac{(1+\log L)^4}{L^4}
                     = C V^{-4}R^3(1+\log L)^4 .
\]
The physical time bound gives \(R\le C T V\), and \(L\) is bounded below by a positive constant. Consequently this last expression is \(O(V^{-1}(1+\log V)^4)\), and there are only \(O(1+\log V)\) dyadic choices of \(R\) per \(V\). The bounds are summable over dyadic \(V\). The first Borel–Cantelli lemma proves the theorem. A countable union allows all fixed constants, compact initial sets in a countable exhaustion, and finite time bounds.

The main issue for the full problem is obtaining suitably restrictive encounter conditions from a finite lifetime. This argument assumes two well-separated legs and a controlled central interaction. It provides no estimate on how often a long, tightly bound three-body interaction can occur, or on the number and scales of other centers in general singular histories.

