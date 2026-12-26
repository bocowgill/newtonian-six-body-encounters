# Audit of the two-sided six-body theorem

## Claim audited

Fix six positive masses, a compact collision-free initial set, a finite time horizon, and the constants in [the source proof](RESEARCH-NOTE.md). An encounter consists of a compact triple, an elliptic binary from that triple in each outward time direction, and a contact involving at least one exterior label at the end of each flight. In scaled units the starting exterior distances and both flight lengths are comparable to \(L\). Every intercenter particle distance has the stated lower bound throughout each flight. The binaries have uniform bounds away from zero on radius, binding energy and angular momentum. The two terminal contacts may use the same exterior label. The claim concerns the Lebesgue measure of initial conditions with these encounters at unbounded speed scales.

I found no counterexample or unresolved inference in the informal proof after the expansions below. This is a self-audit. The Lean verification status is recorded separately. The scope is a specified class of regular encounters in six-body motion. The proof requires no claim about how often this geometry occurs along singular trajectories.

## 1. From the central triple to two signed tests

Use \(s=V^3(t-t_0)\), \(Q=V^2q\) and \(U=v/V\). The acceleration scaling is \(dU/ds=V^{-4}dv/dt\), which matches the \(V^{-4}\) homogeneity of the force under \(q\mapsto V^2q\). Work separately in the two outward times, reversing the sign of the velocity on the incoming side.

Choose \(h=\alpha L\). All exterior distances are at least \(cL/2\) through \(h\) if \(\alpha\) is small, by the scaled speed bound. The same lower bound up to a fixed factor holds on the segment through the members of the triple when estimating differences of the exterior field. The field and its spatial derivative are \(O(L^{-2})\) and \(O(L^{-3})\) there. On a fixed initial interval ending at \(s_1\ge s_0\), the triple is uniformly collision-free by the central and flight lower bounds. In relative coordinates two such solutions with the same initial relative triple data differ by \(O_{s_1}(L^{-3})\). Indeed the exterior acceleration differences within each triple have this size, and the internal relative vector field has a uniform Lipschitz constant on the allowed data. One can use the mean-value estimate for nearby arguments in the regular region and the bounded force estimate divided by the distance between arguments for far-apart arguments. Grönwall over the fixed interval gives the claim.

From \(s_1\) to \(h\), let \(x\) be the relative binary position and \(y\) the third body's position relative to the pair center. Then \(\|x\|\le C\) and \(\|y\|\ge c s\). Write the internal forces as the leading two-body forces plus the terms \(f\) and \(g\) of (57). The two fields on the binary differ by a displacement \(x\), which gives \(|f|=O(s^{-3})\) and derivative bounds \(O(s^{-3})\) in \(x\) and \(O(s^{-4})\) in \(y\). In \(g\) the offsets from the binary center sum to zero when weighted by their masses. Taylor's integral remainder in the offsets then gives \(O(s^{-4})\), a derivative \(O(s^{-4})\) in \(x\), and a derivative \(O(s^{-5})\) in \(y\). These estimates hold on line segments joining nearby states. If the difference in the third body's position between the states exceeds \(cs/2\), the separate force bounds imply the same difference estimates. The exterior field contributes \(O(L^{-3})\) to the binary relative acceleration and \(O(sL^{-3})\) to the third body's acceleration relative to the pair.

For the binary let \(a=(x,x')\), \(e(a)<0\), and \(\omega(a)=(-2e(a))^{3/2}/m\). The unperturbed orbit stays in the regular region for all time. Conservation of energy and nonzero angular momentum give lower and upper radius bounds and an upper speed bound. Its radial equation in polar angle gives the ellipse and its period \(2\pi/\omega\). In particular the normalized flow \(F_\theta(a)=\phi_{\theta/\omega(a)}(a)\) is a smooth circle action. The region swept by the compact set of allowed binary states and all phases is compact in the negative-energy, nonzero-angular-momentum domain. Smoothness on a neighborhood implies uniform bounds for the action and its first two derivatives there. Pairwise Lipschitz estimates across the compact set follow by a finite cover and the separate bounds for pairs farther apart than the cover's Lebesgue number.

Choose \(\theta'=\omega(a)\), \(\theta(s_1)=0\), and \(z=F_{-\theta}(a)\). The chain rule and energy preservation give
\[
  z'=D_aF_{-\theta}(a)(0,f+f_0),\qquad \theta'=\omega(z).
\]
Specifically, \(D_aF_{-\theta}(a)\) maps the Kepler vector field to the same field at \(z\), and the derivative in \(\theta\) gives its negative divided by \(\omega(z)\). Set \(B(s)=\sup_{s_1\le u\le s}(\|\Delta z(u)\|+\|\Delta y'(u)\|)\). Integration of the phase and relative position differences bounds each by \(O(L^{-3}+sB(s))\). The variation bounds above give
\[
  B(s)\le C s^2 L^{-3}+C\int_{s_1}^s u^{-2}B(u)\,du.
\]
For example the monopole term in the difference of \(y''\) is \(O(u^{-3}\|\Delta y\|)\), which contributes \(O(u^{-2}B(u)+u^{-3}L^{-3})\). The forcing contribution \(O(u L^{-3})\) integrates to \(O(s^2 L^{-3})\). The kernel is integrable uniformly in \(L\), giving \(B(h)=O(L^{-1})\). The required outgoing velocities relative to the triple center are fixed multiples of \(y'(h)\). The two absolute center velocities for a tested edge use, in addition, the triple or exterior velocity at the origin up to \(O(L^{-1})\). Indeed the exterior accelerations and the acceleration of the triple center are \(O(L^{-2})\) up to \(h\).

Track the endpoint's two center positions back to zero using their fixed label sets. Internal forces cancel in each center's acceleration. The intercenter separation bound and the uniform regularity in the central interval give \(O((1+s)^{-2})\) through \(h\) and \(O(s^{-2}+(1+S-s)^{-2})\) thereafter. For any such position curve \(X\) with \(v=X'\) and \(a=v'\),
\[
   X(S)-X(0)-S v(h)
       =\int_h^S (S-s)a(s)\,ds-\int_0^h s\,a(s)\,ds .
\]
The first integral's \(s^{-2}\) term is bounded since \(S/h=O(1)\). The parts with endpoint distance squared in the denominator cost \(O(1+\log L)\) since \(s/(1+s)^2\le 1/(1+s)\) and \((S-s)/(1+S-s)^2\le 1/(1+S-s)\). This yields both signed tests (58) on the collapsed four-center phase coordinates. The shifts \(b_\pm\) can be selected separately on each nonempty fiber of fixed central internal data and fixed labels. Their bounded size and the uniform comparison make each independent of the remaining variables on that fiber.

## 2. The volume calculation

For two distinct collapsed edges, their graph is a forest on the four labeled centers. Each edge gives a position tube about a line segment of bounded length once the relative velocity is fixed. For a repeated edge write the two errors as \(E_+=X+a(P+b_+)\) and \(E_-=X-b(P+b_-)\), with \(a,b\ge c\). Then
\[
  P=-\frac{a}{a+b}b_+-\frac{b}{a+b}b_-+\frac{E_+-E_-}{a+b}.
\]
Thus \(P\) lies in a tube of radius \(d/c\) about a fixed segment, and \(X\) lies in another tube at fixed \(P\). A segment of bounded length is covered by \(O(d^{-1})\) balls of radius \(2d\). The radius-\(d\) tube therefore has three-dimensional volume \(O(d^2)\). The two tests cost \(O(d^4)\) in either case.

Use each forest component's center along with the independent edge differences within the component. Append relative joins of the component centers, retaining the total center and its velocity. This transformation is invertible and linear with a Jacobian depending only on the masses and fixed choices of labels. In particular, the last join does not enter either test. If \(x,u\) are that join's displacement and relative velocity in physical units, the angular contribution is \(\mu x\times u\), where \(\mu>0\) is its reduced mass. To see this, write the child centers as their common center plus mass-weighted multiples of \(x\), and do the same for their velocities. The terms linear in \(x\) or \(u\) cancel and the coefficient of \(x\times u\) is \(\mu\). This calculation recurses over the joins and applies even when the interior coordinates are edge differences rather than Jacobi coordinates.

Fix all other coordinates. For fixed \(x\neq 0\), the angular window around any center bounds two transverse velocity coordinates at radius \(O(|x|^{-1})\). With \(|u|\lesssim V\), its velocity volume is at most \(C V\min(V^2,|x|^{-2})\). The radial integral over \(|x|\lesssim R\) is bounded both by \(C(RV)^3\) and by \(CRV\). The \(x=0\) fiber has zero contribution. This accounts for the factor \(\min(1,(RV)^{-2})\) in (59).

The total center variables occupy a bounded region by initial compactness and conservation of momentum. The two relative joins inside the central triple contribute \(O(V^{-6})\). There are three exterior relative positions and velocities, with scales \(R,V\). Together with the ray and angular factors this gives \(CV^{-6}(RV)^9\min(1,(RV)^{-2})d^4\).

For measurability, use actual local Newtonian trajectories for fixed scales, bounded total center data, fixed labels, and both endpoint durations in their closed bounded ranges. Impose a bound on the velocities and positions and a positive lower bound \(1/j\) on all particle separations over the interval. For each such restriction the candidates are a compact set of initial points and endpoint durations. For closedness, replace each outward interval by a parametrization on \([0,1]\). On the indicated compact regular region the field is uniformly bounded and locally Lipschitz with uniform constants on sufficiently small neighborhoods. Uniform local existence on that region and continuous dependence over finitely many steps give the limit trajectory through both endpoints. All the inequalities pass to the limit on the fixed domains. The projection to the phase variables is compact. Taking a countable exhaustion gives a Borel set for Fubini. At each fixed internal data fiber, use *its* reference motion only to exhibit a bound for that fiber. The argument never integrates a selector of reference trajectories.

## 3. Rounding, occupation and summation

First round \(V\) down to a dyadic scale \(V'\) with \(V'\le V<2V'\). In the new scaled length \(V'^2R\), round down again to a dyadic \(L'\), and use \(R'=L'/V'^2\). Thus \(R'/R\in[1/2,1]\). Length and velocity bounds change by fixed factors, as do the radius, energy and angular bounds for the binaries. The time factor is \((V'/V)^3\). Retain the same physical contact times. Shift \(t_0\) by at most a fixed small multiple of \(V^{-3}\) to generate an entire interval of possible observation times. The original central interval maps inside a fixed enlarged central interval. Its additional portions have bounded length in the old units and retain a positive lower bound on all triple distances by the flight hypotheses, provided \(L\) is sufficiently large. The central upper bound follows by integrating the speed bound over these additional portions. The starting exterior distances change by a bounded additive amount. The bounds on intercenter distances hold with a changed constant because only the times from the observation have shifted by a bounded amount in scaled units, while the times from each terminal contact have only been rescaled. This gives an occupation of duration \(\gtrsim V'^{-3}\) within each rounded event, with uniform enlarged constants. At bounded \(L\), it suffices to count the instantaneous containing set using the position and velocity sizes alone. Those bounds are stable on a short interval within the central window.

Apply the occupation bound for the full Newtonian flow to the Borel set of instantaneous phase points that have the enlarged event and the bounded total center and angular variables. The classical flow is divergence free on its open regular domain. The Lean route uses Tanaka's general occupation theorem via a measure-preserving splitting approximation. The route avoids the differentiability of the flow in initial conditions for this volume-preservation step.

After dividing by the duration, the phase bound in the large-\(RV\) regime with \(d=C(1+\log L)/L\) is bounded by
\[
   C V^{-3}(L/V)^7 \frac{(1+\log L)^4}{L^4}
       =C V^{-10}L^3(1+\log L)^4 .
\]
The physical time bound gives \(L\lesssim_T V^3\), hence \(C V^{-1}(1+\log V)^4\). When \(RV\le 1\) the direct size estimate after dividing by the duration is \(O(V^{-3})\). Indices with bounded \(L\) satisfy that estimate for large \(V\), with different constants. There are \(O(1+\log V)\) allowed dyadic \(L\)'s for each dyadic \(V\). The first Borel–Cantelli lemma gives the conclusion. No independence of encounter events is used.

## Lean proof route

The model fixes the actual Newtonian equations, both flight segments, their separation bounds and the repeated-edge possibility. For the closed time interval the model asks for ambient derivatives at the endpoints. For a classical solution defined up to an endpoint with the left or right derivatives of the equations, one can extend the two time curves affinely beyond that endpoint with those derivatives. The extension affects no encounter or equation on the stated interval. The model allows \(L\ge1\), retaining bounded \(L\) via the direct count described above.

The Lean proof uses the Cartesian Kepler variables and a Sundman clock to compare the two trajectories at equal accumulated phase. The compact exhaustion uses Arzelà–Ascoli and a cutoff Newtonian integral equation to recover the limiting regular arcs. For the dyadic count, Lean rounds the speed and the normalized length \(L=V^2R\). The rounded speed \(W\) satisfies \(W\le V<2W\) and the rounded length is between \(L/8\) and \(L\). The Borel event has a physical volume bound proportional to \(W^{-13}L^3(1+\log(1+CL))^4\) at the assigned scales. Dividing by the occupation window yields the summation in Section 3.

### Equal-phase comparison lemma for the Lean proof

There is an alternative route to the same \(O(L^{-1})\) comparison for uniformly nondegenerate binaries. Start at the same fixed physical \(s_1\) in the two motions, after making \(s_1\) sufficiently large. Write \(r=\|x\|\), \(e\) for the binary specific energy, \(B\) for its Runge–Lenz vector, and \(\nu=\sqrt{-2e}\). Define
\[
  X=x-\frac{B}{2e},\qquad P=\frac{r\,x'}{\nu},\qquad \frac{d\theta}{ds}=\frac{\nu}{r}.
\]
In physical time \((X,P)\) obey the oscillator with frequency \(\nu/r\) and with additional terms linear in the perturbing relative acceleration \(f\). This follows from the energy, Runge–Lenz and scaled-momentum derivatives. The change to
\[
    (\cos\theta\,X-\sin\theta\,P,\;\sin\theta\,X+\cos\theta\,P)
\]
cancels the oscillator. The rotated derivatives, as well as \(de/d\theta\) and \(dB/d\theta\), have the form of bounded smooth coefficients times \(f\). All coefficients are evaluated on a fixed compact domain with \(r\) and \(-e\) bounded below. The chart recovers \(x,x'\) from the rotated variables at a specified \(\theta\) by inverse rotation, addition of \(B/(2e)\) to \(X\), and \(x'= \nu P/r\). The coefficient functions and the inverse chart obey uniform difference bounds on this domain. Uniformity in \(\theta\) follows by periodicity.

Let \(Y\) be the difference between the two third-body positions relative to their respective binary centers at common \(\theta\). Collect differences of the rotated chart coordinates, \(B,e\), and the third body's physical relative velocity in \(D\). Use any fixed norm on this finite product space. The physical clock satisfies \(ds/d\theta=r/\nu\), which is bounded above and below. Its difference between the motions is \(O(\|D\|)\) by the inverse chart. Thus \(\|Y'\|\le g\|D\|\), with differentiation in common \(\theta\). Each relative position has separation from the binary of at least \(c_1(s_1+\theta)\). The Lipschitz estimate for gravitation between separated arguments directly gives \(O((s_1+\theta)^{-3}(\|D\|+\|Y\|))\) for the difference of the internal accelerations between the two triple motions. The separated binary perturbation and the third-body acceleration themselves are \(O((s_1+\theta)^{-2})\), so changes in the coefficients and the clock contribute \(O((s_1+\theta)^{-2}\|D\|)\). The external accelerations can each be bounded by \(CL^{-2}\). Hence
\[
  \|D'\|\le k(s_1+\theta)^{-2}\|D\|+k(s_1+\theta)^{-3}\|Y\|+CL^{-2}.
\]
The constants \(g,k\) depend on the compact bounds and masses but can be fixed before choosing \(s_1\). For compact-time matching through \(s_1\), the modulus is allowed to depend on \(s_1\). Apply the proved abstract coupled stability estimate with \(A=s_1\), chosen so \(2k(1+g)\le s_1\). Up to \(\theta=\alpha L\) the differences of the slow states and relative velocities are consequently \(O(L^{-1})\).

The physical comparison times can differ between the two motions. Each is between fixed positive multiples of \(L\), and before half of its own physical outbound flight if \(\alpha\) is small enough. The extrapolation formula only needs these two properties. Therefore it yields exactly the same signed tube tests as the equal-physical-time comparison. The Lean project proves the clock reparametrization and the force and chart-coefficient bounds on the encounter family. It then applies the coupled estimate before extrapolating to the endpoint contacts. The exact null-set conclusion is in [SixBody/Null.lean](SixBody/Null.lean).
