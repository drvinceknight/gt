---
layout: solution
title: "Replicator Dynamics"
tag: "replicator-dynamics"
---

# Replicator Dynamics: worked solutions

Solutions to the example questions on the
[Replicator Dynamics](/topics/replicator-dynamics.html) page. Each question is
worth 25 marks.

## Question 1 [25 marks]

[YouTube video](https://www.youtube.com/watch?v=U6SmfC6cThk)

**(a) Fitnesses.** [3]

\[
f_D = 3x + 2(1 - x) = x + 2, \qquad f_S = 4x + 0(1 - x) = 4x.
\]

**(b) Replicator equation.** [7]

\[
\dot{x} = x(f_D - \phi) = x(1 - x)(f_D - f_S) = x(1 - x)\bigl((x + 2) - 4x\bigr)
= x(1 - x)(2 - 3x).
\]

**(c) Stable populations.** [3]

Setting \(\dot{x} = 0\) gives the stable populations \(x = 0\), \(x = 1\) and
\(x = \tfrac{2}{3}\).

**(d) Which is approached.** [6]

For \(0 < x < \tfrac{2}{3}\) the factor \((2 - 3x) > 0\), so \(\dot{x} > 0\); for
\(\tfrac{2}{3} < x < 1\) it is negative, so \(\dot{x} < 0\). From any interior
start the dynamics therefore approach \(x = \tfrac{2}{3}\), while \(x = 0\) and
\(x = 1\) are repelling. This is exactly where the class settled: about
two-thirds of the room playing Dig.

**(e) ESS.** [6]

The characterisation of ESS in two-player games says that \(\sigma^*\) is an
ESS if and only if, for every \(\sigma \ne \sigma^*\), either
\(f(\sigma^*, \sigma^*) > f(\sigma, \sigma^*)\), or
\(f(\sigma^*, \sigma^*) = f(\sigma, \sigma^*)\) and
\(f(\sigma^*, \sigma) > f(\sigma, \sigma)\). [2]

Against \(\sigma^* = (\tfrac{2}{3}, \tfrac{1}{3})\) both pure strategies earn the
same:

\[
A \sigma^* = \begin{pmatrix} 3 \cdot \tfrac{2}{3} + 2 \cdot \tfrac{1}{3} \\
4 \cdot \tfrac{2}{3} + 0 \cdot \tfrac{1}{3} \end{pmatrix}
= \begin{pmatrix} \tfrac{8}{3} \\ \tfrac{8}{3} \end{pmatrix},
\]

so \(f(\sigma, \sigma^*) = \tfrac{8}{3} = f(\sigma^*, \sigma^*)\) for every
\(\sigma\). The first condition fails, and we check the second. [1]

Let \(\sigma = (\omega, 1 - \omega)\). Then
\(A \sigma = (\omega + 2, \; 4\omega)\), which gives

\[
f(\sigma^*, \sigma) = \tfrac{2}{3}(\omega + 2) + \tfrac{1}{3} \cdot 4\omega
= 2\omega + \tfrac{4}{3},
\qquad
f(\sigma, \sigma) = \omega(\omega + 2) + (1 - \omega) \cdot 4\omega
= 6\omega - 3\omega^2.
\]

Subtracting,

\[
f(\sigma^*, \sigma) - f(\sigma, \sigma) = 3\omega^2 - 4\omega + \tfrac{4}{3}
= 3\left(\omega - \tfrac{2}{3}\right)^2 > 0
\quad \text{for } \omega \ne \tfrac{2}{3}.
\]

[2]

The second condition holds for every \(\sigma \ne \sigma^*\), so
\(\sigma^* = (\tfrac{2}{3}, \tfrac{1}{3})\) is an ESS. In words: a mutant earns
exactly what the residents earn against the residents, but does strictly worse
against its own kind, so a small invading group cannot spread. This agrees with
part (d), where the dynamics return to \(x = \tfrac{2}{3}\). [1]

## Question 2 [25 marks]

[YouTube video](https://www.youtube.com/watch?v=LggkzNQZiXk)

**(a) Replicator equation.** (Bookwork.) [3]

\[
\dot{x}_1 = x_1(f_1(x) - \phi), \qquad \phi = x_1 f_1(x) + x_2 f_2(x).
\]

**(b)(i) Interpretation.** [2]

Each fitness is a base value of \(1\) (the payoff to not crashing) plus a term
increasing in the proportion of others using the same side, since matching the
majority lowers the chance of a collision.

**(b)(ii) Replicator equation.** [6]

\[
\dot{x} = x(1 - x)(f_L - f_R)
= x(1 - x)\bigl((1 + x) - (2 - x)\bigr) = x(1 - x)(2x - 1).
\]

**(b)(iii) Stable populations.** [4]

Setting \(\dot{x} = 0\) gives the stable populations \(x = 0\), \(x = 1\) and
\(x = \tfrac{1}{2}\).

**(b)(iv) Stability and ESS.** [8]

Examining the sign of \(\dot{x} = x(1 - x)(2x - 1)\):

- Near \(x = \tfrac{1}{2}\): for \(x < \tfrac{1}{2}\), \((2x - 1) < 0\) so
  \(\dot{x} < 0\); for \(x > \tfrac{1}{2}\), \(\dot{x} > 0\). The dynamics move
  **away** from \(x = \tfrac{1}{2}\), so it is repelling and not an ESS.
- Near \(x = 0\): \(\dot{x} < 0\) for small \(x > 0\), so the population returns
  to \(0\); it is approached.
- Near \(x = 1\): \(\dot{x} > 0\) for \(x\) just below \(1\), so the population
  returns to \(1\); it is approached.

So \(x = 0\) and \(x = 1\) are approached and \(x = \tfrac{1}{2}\) is not. [3]

For the ESS question we use the characterisation of ESS in two-player games,
with \(A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}\). Note that
\(A x = (1 + x, \; 2 - x)\) recovers the fitness functions \(f_L\) and \(f_R\).

- \(x = 1\), everyone drives left, \(\sigma^* = L\): \(f(L, L) = 2\) and
  \(f(R, L) = 1\), so \(f(\sigma^*, \sigma^*) > f(\sigma, \sigma^*)\) for every
  \(\sigma \ne L\), since any such \(\sigma\) puts weight on \(R\). The first
  condition holds, so \(L\) is an ESS. [2]
- \(x = 0\), everyone drives right: by the same argument with the roles of
  \(L\) and \(R\) swapped, \(R\) is an ESS. [1]
- \(x = \tfrac{1}{2}\), \(\sigma^* = (\tfrac{1}{2}, \tfrac{1}{2})\): here
  \(A \sigma^* = (\tfrac{3}{2}, \tfrac{3}{2})\), so every \(\sigma\) earns the same
  against \(\sigma^*\) and the first condition fails. With
  \(\sigma = (\omega, 1 - \omega)\),
  \(f(\sigma^*, \sigma) = \tfrac{3}{2}\) and
  \(f(\sigma, \sigma) = 2\omega^2 + 2\omega(1 - \omega) + 2(1 - \omega)^2
  = 2\omega^2 - 2\omega + 2\), so
  \(f(\sigma^*, \sigma) - f(\sigma, \sigma) = -2(\omega - \tfrac{1}{2})^2 < 0\)
  for \(\omega \ne \tfrac{1}{2}\). The second condition fails, so the mixed population is not an ESS. [2]

The two ESS are exactly the two populations the dynamics approach.

**(b)(v) Which convention wins.** [2]

The game has three stable populations, but the dynamics only settle on the two
evolutionarily stable ones, \(x = 0\) and \(x = 1\). These are separated by the
mixed stable population \(x = \tfrac{1}{2}\), which the dynamics move away from.
Which side everyone ends up on is determined by history: whichever side starts
in the majority is reinforced and takes over. Because \(x = \tfrac{1}{2}\) is
repelling, any tiny imbalance grows, so the symmetric mixed population is never observed: a
population settles on a single convention, all driving left or all driving
right.

## Question 3 [25 marks]

[YouTube video](https://www.youtube.com/watch?v=pDsMKvbY6gQ)

**(a) Fitnesses and average fitness.** [5]

Each fitness is the corresponding row of \(A x\):

\[
f_R = x_S - x_P, \qquad f_P = x_R - x_S, \qquad f_S = x_P - x_R.
\]

The average fitness is

\[
\phi = x_R f_R + x_P f_P + x_S f_S
= x_R(x_S - x_P) + x_P(x_R - x_S) + x_S(x_P - x_R) = 0,
\]

since \(A\) is antisymmetric and every term cancels in pairs.

**(b) Replicator equations.** [4]

With \(\phi = 0\), the replicator equation \(\dot{x}_i = x_i(f_i - \phi)\)
reduces to

\[
\begin{aligned}
\dot{x}_R &= x_R(x_S - x_P), \\
\dot{x}_P &= x_P(x_R - x_S), \\
\dot{x}_S &= x_S(x_P - x_R).
\end{aligned}
\]

**(c) Interior stable population.** [5]

At an interior stable population every proportion is positive and each
\(\dot{x}_i = 0\), so we need \(f_R = f_P = f_S = 0\). From \(f_R = 0\) we get
\(x_S = x_P\), and from \(f_P = 0\) we get \(x_R = x_S\). Hence
\(x_R = x_P = x_S\), and with \(x_R + x_P + x_S = 1\) this gives the unique
interior stable population \(x_R = x_P = x_S = \tfrac{1}{3}\).

**(d) A constant of motion.** [7]

Along any interior trajectory,

\[
\begin{aligned}
\frac{d}{dt} \ln H
&= \frac{d}{dt}\bigl(\ln x_R + \ln x_P + \ln x_S\bigr) \\
&= \frac{\dot{x}_R}{x_R} + \frac{\dot{x}_P}{x_P} + \frac{\dot{x}_S}{x_S} \\
&= \frac{x_R f_R}{x_R} + \frac{x_P f_P}{x_P} + \frac{x_S f_S}{x_S} \\
&= f_R + f_P + f_S \\
&= (x_S - x_P) + (x_R - x_S) + (x_P - x_R) = 0.
\end{aligned}
\]

Hence \(\ln H\), and so \(H = x_R x_P x_S\) itself, keeps the same value all the
way along a trajectory. We can use this to see how the dynamics behave. Suppose
we start in the interior, so all three proportions are positive and \(H > 0\). If
one of the proportions ever dropped to zero, the product \(H = x_R x_P x_S\)
would be zero too; but \(H\) cannot change, so this never happens and the
trajectory stays away from the edges of the simplex. Equally, the dynamics cannot
drift in to the centre and stop there, because the centre is the only fixed
point and any other starting value of \(H\) is different from its value there.

The trajectory is therefore boxed in: it can never settle down (the only
resting point is the centre, which it does not start at) and it can never reach
the edges. With nowhere to go, it simply loops back on itself, tracing a closed
curve around the centre \(\left(\tfrac{1}{3}, \tfrac{1}{3}, \tfrac{1}{3}\right)\)
and repeating the same cycle forever. A small perturbation away from the centre
neither grows nor shrinks; it just circulates. The interior population is
therefore stable, in that nearby populations stay nearby, but not asymptotically
stable, since the dynamics never return to it.

**(e) Not an ESS.** [4]

An evolutionarily stable strategy must be asymptotically stable under the
replicator dynamics. From part (d) the interior population is only stable, not
asymptotically stable, so \(\left(\tfrac{1}{3}, \tfrac{1}{3}, \tfrac{1}{3}\right)\)
is not an ESS. This reflects the cyclic structure of the game: Rock beats
Scissors, Scissors beats Paper, and Paper beats Rock. Whenever one strategy
becomes common the strategy that beats it gains, so the population chases its
own tail through Rock, Paper and Scissors without ever settling.

## Question 4 [25 marks]

**(a) The function is non-negative.** [5]

Write \(V(x) = -\sum_i x^{*}_i \ln\!\dfrac{x_i}{x^{*}_i}\). Since \(\ln\) is
concave and the weights \(x^{*}_i\) sum to one, Jensen's inequality gives

\[
\sum_i x^{*}_i \ln\!\frac{x_i}{x^{*}_i}
\le \ln\!\left(\sum_i x^{*}_i \frac{x_i}{x^{*}_i}\right)
= \ln\!\left(\sum_i x_i\right) = \ln 1 = 0.
\]

Hence \(V(x) \ge 0\). Equality in Jensen's inequality holds only when the ratios
\(x_i/x^{*}_i\) are all equal; since both \(x\) and \(x^{*}\) sum to one this
forces \(x = x^{*}\).

**(b) Its rate of change.** [9]

Differentiating along a trajectory, and using \(\sum_i x^{*}_i = 1\),

\[
\frac{d}{dt} V
= -\sum_i x^{*}_i \frac{\dot{x}_i}{x_i}.
\]

The replicator dynamics give \(\dot{x}_i = x_i\bigl(f_i - \phi\bigr)\), with
\(f_i = (A x)_i\) the fitness of strategy \(i\) and \(\phi = x A x\) the average
fitness, so \(\dot{x}_i / x_i = f_i - \phi\). Therefore

\[
\frac{d}{dt} V
= -\sum_i x^{*}_i\bigl(f_i - \phi\bigr)
= -\left(\sum_i x^{*}_i f_i - \phi\right)
= -\bigl(x^{*} A x - x A x\bigr),
\]

since \(\sum_i x^{*}_i f_i = x^{*} A x\) and \(\phi = x A x\).

**(c) Asymptotic stability.** [6]

For \(x \neq x^{*}\) near \(x^{*}\) the evolutionarily stable strategy condition
gives \(x^{*} A x > x A x\), so \(x^{*} A x - x A x > 0\) and hence
\(\tfrac{d}{dt} V < 0\). Together with part (a), \(V\) is positive away from
\(x^{*}\), zero at \(x^{*}\), and strictly decreasing along every nearby
trajectory. It is therefore a Lyapunov function, and \(x^{*}\) is asymptotically
stable: nearby populations not only stay close but converge to \(x^{*}\).

**(d) Contrast with Rock-Paper-Scissors.** [5]

In the Rock-Paper-Scissors game of Question 3 the interior population is only
neutrally stable, not an evolutionarily stable strategy, so the inequality
\(x^{*} A x > x A x\) fails: the antisymmetry of the payoff matrix makes
\(x^{*} A x = x A x\) for every \(x\). The same calculation then gives
\(\tfrac{d}{dt} V = 0\), so the cross-entropy neither decreases nor increases. The
natural conserved quantity there is \(H = x_R x_P x_S\), with
\(\tfrac{d}{dt}\ln H = 0\). Because a constant of motion is preserved rather than a
Lyapunov function decreasing, the trajectories cannot approach the centre; they
trace closed orbits around it. The decreasing \(V\) of an evolutionarily stable
strategy gives convergence, whereas the conserved \(H\) of Rock-Paper-Scissors
gives perpetual cycling.

## Marking exercises

**Marking exercise 1 (Question 2(b)(ii) and (iii)).**

The replicator equation compares a strategy's fitness with the *average*
fitness of the population, \(\phi = x f_L + (1 - x) f_R\), not with the
rival's fitness:

\[
\dot{x} = x(f_L - \phi) = x(1 - x)(f_L - f_R) = x(1 - x)(2x - 1),
\]

as in the solution above. The missing factor \((1 - x)\) silently deletes
the stable population \(x = 1\), and the transcript's list of stable
populations, "nobody on the left" and "half and half", should be absurd on
its face: in a symmetric coordination game, everyone driving on the left
must be a stable population exactly as everyone driving on the right is.
The wrong answer breaks the symmetry of the game, which is the kind of
sense-check that catches this without any algebra. A fair mark is [2] of
[6] for (ii), for the correct fitness difference, and [2] of [4] for
(iii), for the two fixed points that survive.

**Marking exercise 2 (Question 1(e)).**

The final answer is right and the justification is not. The pivotal claim
runs the implication backwards: an evolutionarily stable strategy is
asymptotically stable under the replicator dynamics, but a stable population
need not be an ESS: the interior population of the Rock-Paper-Scissors game
in Question 3 is stable (trajectories stay nearby) yet is not an ESS. So
stability alone cannot certify an ESS. The question also names the method, the
characterisation of ESS in two-player games, and the transcript checks neither
of its conditions. The solution above does: \(f(\sigma, \sigma^*) =
f(\sigma^*, \sigma^*)\) for every \(\sigma\), so the first condition fails, and
\(f(\sigma^*, \sigma) - f(\sigma, \sigma) = 3(\omega - \tfrac{2}{3})^2 > 0\), so
the second holds. An examiner gives method marks for \(x^{*}\) and withholds
the rest: a right answer justified by a false theorem is not a right answer. A
fair mark is [3] of [6].
