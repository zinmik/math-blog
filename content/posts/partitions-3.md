+++
date = '2026-12-30'
layout = 'blog'
katex = true
showDate = true
title = 'Partitions in number fields 3: Hecke L-functions'
summary = 'The third post in the series, where we deal with the functional equation for Hecke L-functions.'
categories = ['featured']
tags = ['math-heavy','partitions']
+++

The [second post](https://zinmik.github.io//math-blog/posts/partitions-2/) in the series contains an overview of the asymptotics for the integer partition function $p(n)$. Before we undertake an overview of the analogous problem over number fields, we will take a detour through the theory of Hecke L-functions. The reason is that one step in the proof uses their functional equation, stated in the original paper of Meinardus [1, (36)] without reference. It would be possible to treat it as a black box but we at least show how the special case that we need can be derived from the general form. The most standard source I could find (and that actually proves the functional equation for *partial* Hecke L-functions) is Neukirch's book [2, Chapter VII, (8.5) Theorem]. It will not be clear at this stage how exactly these functions appear in the proof. That will have to wait until next time.

In the rest of this post, $K=\mathbb{Q}(\sqrt{d})$ is a real quadratic field of discriminant $d$ (so that $d\equiv 0,1 \pmod{4}$ need not be squarefree). We will use $\mathcal{I}$ to denote the group of fractional ideals of $K$, $\mathcal{P}$ the group of principal fractional ideals, and $\operatorname{Cl}(K)$ the class group of $K$. The order of $\operatorname{Cl}(K)$ is the class number $h$. A class of ideals will be denoted by $\mathfrak{K}$ and the class of an ideal $\mathfrak{a}$ by $[\mathfrak{a}]$.

Let $\mathfrak{m}$ be an integral ideal of $K$, $\mathcal{I}_\mathfrak{m}$ be the group of all ideals of $K$ which are relatively prime to $\mathfrak{m}$, and $S^1 = \{z\in\mathbb{C}| |z|=1\}$. The following is [2, Chapter VII, (6.1) Definition].

**Definition.** A *Größencharakter* mod $\mathfrak{m}$ is a character $\chi: \mathcal{I}_\mathfrak{m}\to S^1$ for which there exists a pair of characters
\[
    \chi_f: (\mathcal{O}_K/\mathfrak{m})^\times \to S^1,\qquad \chi_\infty: \mathbb{R}^{2\times}\to S^1
\]
such that
\[
    \chi((\mu)) = \chi_f(\mu)\chi_\infty(\mu)
\]
for every algebraic integer $\mu\in\mathcal{O}_K\setminus\{0\}$ relatively prime to $\mathfrak{m}$.

Here $\chi_\infty(\mu)$ is defined via the embedding $K\hookrightarrow \mathbb{R}^2$, $\mu \mapsto (\mu,\mu')$ into the Minkowski space, where $\mu'$ is the Galois conjugate.

To show that a function $\chi:\mathcal{I}_\mathfrak{m}\to S^1$ is a Größencharakter, it is enough to check that $\chi$ is a homomorphism, and there exists $\chi_\infty$ as in the definition satisfying
\[
    \chi((\mu))=  \chi_\infty(\mu)
\]
for all $\mu\in\mathcal{O}_K$ such that $\mu\equiv 1\pmod{\mathfrak{m}}$. The existence of $\chi_f$ then follows automatically because one can set
\[
    \chi_f(\mu) = \chi((\mu))\chi_\infty(\mu)^{-1}
\]
for $\mu\in(\mathcal{O}_K/\mathfrak{m})^\times$.

It turns out that every character $\chi_\infty: \mathbb{R}^{2\times}\to S^1$ is of the form
\[
    \chi(x_1,x_2) = \left(\frac{x_1}{|x_1|}\right)^{p_1}|x_1|^{iq_1}\left(\frac{x_2}{|x_2|}\right)^{p_2}|x_1|^{iq_2}
\]
with $\mathbf{p}=(p_1,p_2)\in\mathbb{Z}^2$ and $\mathbf{q}=(q_1,q_2)\in\mathbb{R}^2$. If $\chi_\infty$ is the associated character to a Größencharakter $\chi$, then we say that $\chi$ is of *type* $(\mathbf{p},\mathbf{q})$ and call $\mathbf{p}-i\mathbf{q}$ the *exponent* of $\chi$.

The Größencharakter $\chi:\mathcal{I}_\mathfrak{m}\to S^1$ can be extended to the set of all integral ideals of $K$ by setting $\chi(\mathfrak{a})=0$ whenever $\mathfrak{a}$ and $\mathfrak{m}$ are not coprime. The *Hecke L-series* of $\chi$ is defined for $s\in\mathbb{C}$, $\operatorname{Re}(s)>0$, by
\[
    L(\chi,s) = \sum_{\mathfrak{a}} \frac{\chi(\mathfrak{a})}{N(\mathfrak{a})^s},
\]
where the sum runs over all integral ideals of $K$. Here $N(\mathfrak{a})$ is the absolute ideal norm, hence a positive integer. In the particular case when $\mathfrak{m}=\mathcal{O}_K$ and $\chi(\mathfrak{a})=1$ for every integral ideal of $K$, this becomes the *Dedekind zeta function* of $K$:
\[
    \zeta_K(s) = \sum_{\mathfrak{a}} \frac{1}{N(\mathfrak{a})^s}.
\]

In fact, what is needed in the proof of the asymptotics for partitions over $K$ are the partial Hecke L-functions. These functions arise when, instead of summing over all integral ideals, we sum only over ideals in a given class $\mathfrak{K}$. Thus, the *partial Hecke L-series* is defined by
\[
    L(\mathfrak{K},\chi,s) = \sum_{\mathfrak{a}\in\mathfrak{K}} \frac{\chi(\mathfrak{a})}{N(\mathfrak{a})^s},
\]
with the *partial Dedekind zeta function*
\[
    \zeta_K(\mathfrak{K},s) = \sum_{\mathfrak{a}\in\mathfrak{K}} \frac{1}{N(\mathfrak{a})^s}
\]
being a special case. Clearly, we have
\[
    L(\chi,s) = \sum_{\mathfrak{K}\in\operatorname{Cl}(K)} L(\mathfrak{K},\chi,s).
\]
It is easier to develop the theory of the functions $L(\mathfrak{K},\chi,s)$ and then obtain the theory of the functions $L(\chi,s)$ as a corollary rather than the other way around. This is the approach taken by Neukirch.

The partial zeta function $\zeta_K(\mathfrak{K},s)$ admits a meromorphic continuation to $\mathbb{C}$ which is holomorphic except for simple poles at $s=0$ and $s=1$. The residue at $s=1$ is given by [2, Chapter VII, (5.9) Theorem]
\[
    \operatorname{Res}_{s=1}(\zeta_K(\mathfrak{K},s)) = \frac{2\log \varepsilon}{\sqrt{d}},
\]
where $\varepsilon>1$ is the fundamental unit and $d$, as before, is the discriminant. We remark that summing over the all the ideal classes gives
\[
    \operatorname{Res}_{s=1}(\zeta_K(s)) = \frac{2h\log \varepsilon}{\sqrt{d}},
\]
the famous Class Number Formula (although it plays no role in the proof of the asymptotics).

We will simply state the functional equation [2, (8.5) Theorem] and comment on it after. But one concept that is worth defining upfront is the *different*. The inverse different, or *codifferent*, is the fractional ideal
\[
    \left\{\delta\in K|\operatorname{Tr}(\delta\mu)\in\mathbb{Z}\text{ for every }\mu\in\mathcal{O}_K\right\}.
\]
The *different* $\mathfrak{d}$ is the inverse ideal of the codifferent; it is an integral ideal of $K$. The ideal norm of $\mathfrak{d}$ is the ideal in $\mathbb{Z}$ generated by the discriminant $d$. Hence, in a quadratic field, the different is the principal ideal $\mathfrak{d} = (\sqrt{d})$.

**Theorem.** Let $\chi$ be a primitive Größencharakter mod $\mathfrak{m}$. Then the function
\[
    \Lambda(\mathfrak{K},\chi,s) = \left(|d|N(\mathfrak{m})\right)^{s/2}L_\infty(\chi,s)L(\mathfrak{K},\chi,s),\qquad \operatorname{Re}(s)>1,
\]
has a meromorphic continuation to the complex plane $\mathbb{C}$ and satisfies the functional equation
\[
    \Lambda(\mathfrak{K},\chi,s) = W(\chi)\Lambda(\mathfrak{K}',\bar{\chi},1-s)
\]
where $\mathfrak{K}\mathfrak{K'} = [\mathfrak{m}\mathfrak{d}]$, and the constant factor is given by
\[
    W(\chi) = \left[i^{\operatorname{Tr(\bar{\mathbf{p}})}}N\left(\left(\frac{m\sqrt{d}}{|m\sqrt{d}|}\right)^{\bar{\mathbf{p}}}\right)\right]^{-1}\frac{\tau(\chi_f)}{\sqrt{N(\mathfrak{m})}}.
\]
It has absolute value $|W(\chi)|=1$.

$\Lambda(\mathfrak{K},\chi,s)$ is holomorphic except for poles of order at most one at $s=\operatorname{Tr}(-\mathbf{p}+i\mathbf{q})/2$ and $s=1+\operatorname{Tr}(\mathbf{p}+i\mathbf{q})/2$. In the case $\mathfrak{m}\neq \mathcal{O}_K$ or $\mathbf{p}\neq \mathbf{0}$, $\Lambda(\mathfrak{K},\chi,s)$ is holomorphic on all of $\mathbb{C}$.

Quite a few symbols in the above statement require an explanation. For a start, what is $m$? It is a fixed *ideal number* such that $\mathfrak{m}=(m)$. This does not need to concern us very much, because we will apply the theorem for $\mathfrak{m}=\mathcal{O}_K$, when we take $m=1$. If $\chi$ is a character of type $(\mathbf{p},\mathbf{q})$, then $L_\infty(\chi,s)$, which may be called the *Gamma factor* or the *archimedian local factor*, is given by
\[
    L_\infty(\chi,s) = \Gamma\left(\frac{s+p_1-iq_1}{2}\right)\Gamma\left(\frac{s+p_2-iq_2}{2}\right).
\]
Because we are in a real quadratic field, we have $\bar{\mathbf{p}}=\mathbf{p}$ and $\operatorname{Tr}(\bar{\mathbf{p}}) = p_1+p_2$. Similarly, $\operatorname{Tr}(\mathbf{p}+i\mathbf{q}) = p_1+p_2+i(q_1+q_2)$. The norm in the definition of the *root number* $W(\chi)$ should be interpreted as
\[
    N\left(\left(\frac{m\sqrt{d}}{|m\sqrt{d}|}\right)^{\bar{\mathbf{p}}}\right) = \left(\frac{m\sqrt{d}}{|m\sqrt{d}|}\right)^{p_1}\left(\frac{-m'\sqrt{d}}{|-m'\sqrt{d}|}\right)^{p_2}.
\]
Also, $\tau(\chi_f)$ is a Gauss sum. We have $\tau(\chi_f)=1$ when $\mathfrak{m}=\mathcal{O}_K$.

Let us finally turn to the Größencharakters and their L-functions that are relevant for the paper of Meinardus. Not all elements of the same norm have the same number of partitions. In $K=\mathbb{Q}(\sqrt{2})$, for example, both $7$ and $9+4\sqrt{2}$ have norm $49$ but $p_K(7)=34$ and $p_K(9+4\sqrt{2})=33$. (These values were computed using the recurrence for $p_K(\alpha)$ mentioned [here](https://zinmik.github.io//math-blog/posts/partitions-1/).) In fact, $49$ is the smallest positive integer $n$ such that there exist two different integral elements $\mu_1$ and $\mu_2$ in $\mathbb{Q}(\sqrt{2})$ of norm $n$ that are neither associated nor conjugate (meaning that neither $\mu_2 = \mu_1\varepsilon_1$ for a unit $\varepsilon_1\in\mathcal{O}_K^\times$ nor $\mu_2=\mu_1'$). This must be somehow reflected in the proof. Although an element $\mu\in K$ is not uniquely determined by its norm $N(\mu)$, it is uniquely determined by $N(\mu)$ together with the "slope" $\mu'/\mu$. Let $\eta>1$ be the smallest totally positive unit in $K$. Meinardus defines the function
\[
    \lambda(\mu) = \exp\left(ib\log\left|\frac{\mu'}{\mu}\right|\right),\qquad b = \frac{\pi}{\log\eta}
\]
for $\mu\in K^\times$. This is not quite yet a Größencharakter. First of all, the definition of $\lambda$ should be extended to ideals. But more importantly, $\lambda$ is not necessarily a homomorphism. There are two possibilities: either the fundamental unit $\varepsilon>1$ is totally positive, in which case $\eta=\varepsilon$ and
\[
    \lambda(\varepsilon) = \exp\left(ib\log\left(\frac{1}{\varepsilon^2}\right)\right) = \exp(-2\pi i) = 1,
\]
or it is not totally positive, in which case $\eta=\varepsilon^2$ and $\lambda(\varepsilon)=-1$. This problem is fixed with the help of a sign character (*Vorzeichencharakter*). Namely, we define
\[
    v_0(\mu) = 1,\qquad v_1(\mu) = \operatorname{sgn}(\mu\mu')
\]
for $\mu\in K$. If $n\in\mathbb{Z}$ and $v \in \{v_0,v_1\}$ are such that $\lambda^n(\varepsilon)v(\varepsilon) = 1$, then we let
\[
    \chi(\mu) = \lambda^n(\mu)v(\mu).
\]
Now $\chi((\mu))=\chi(\mu)$ is a homomorphism on the group of principal ideals $\mathcal{P}$. The homomorphism extends to a Größencharakter mod $\mathfrak{m}=\mathcal{O}_K$, but not uniquely: in view of the exact sequence
\[
    0 \longrightarrow \mathcal{P} \longrightarrow \mathcal{I} \longrightarrow \operatorname{Cl}(K) \longrightarrow 0,
\]
there are precisely $h$ extensions of $\chi$ to the group $\mathcal{I}$ of all fractional ideals of $K$. To verify that (either one of these extensions of) $\chi$ is a Größencharakter, we must check the existence of $\chi_\infty:\mathbb{R}^{2\times}\to S^1$ satisfying $\chi(\mu)=\chi_\infty(\mu)$ for $\mu\in\mathcal{O}_K\setminus\{0\}$. If we let
\[
    \lambda_\infty(x_1,x_2) = \exp\left(ib\log\left|\frac{x_2}{x_1}\right|\right),
\]
then
\[
    \chi_\infty(x_1,x_2) = \lambda_\infty(x_1,x_2)^n\times\begin{cases}
        1&\text{if $v=v_0$,}\\
        \operatorname{sgn}(x_1x_2)&\text{if $v=v_1$}
    \end{cases}
\]
has the required property.

Now fix $\mathfrak{K}$ to be the class of principal ideals. Following Meinardus, we define
\[
    \zeta_n(s,v) = L(\mathfrak{K},\chi,s) = \sum_{(\nu)}\frac{\chi(\nu)}{|N(\nu)|^s}
\]
if $\lambda^n(\varepsilon)v(\varepsilon)=1$ and $\zeta_n(s,v) = 0$ otherwise (the $\nu$ in the sum runs over a set of represenatives of the generators of all principal ideals).

If $n=0$ and $v=v_0$, this is the partial Dedekind zeta function for the class of principal ideals. Hence, $\zeta_0(s,v_0)$ has poles of order $1$ at $s=0$ and $s=1$.

**Lemma.** The completed function
\[
    \xi_n(s,v) = \left(\frac{\sqrt{d}}{\pi}\right)^s \Gamma\left(\frac{s+a}{2}+\frac{inb}{2}\right)\Gamma\left(\frac{s+a}{2}-\frac{inb}{2}\right)\zeta_n(s,v),
\]
where
\[
    a = \begin{cases}
        0&\text{if $v=v_0$,}\\
        1&\text{if $v=v_1$,}
    \end{cases}
\]
has a meromorphic continuation to the entire complex plane $\mathbb{C}$ and satisfies the functional equation
\[
    \xi_n(s,v) = \xi_{-n}(1-s,v).
\]
It is an entire function if $(n,v)\neq (0,v_0)$.

We explain how the lemma follows from the theorem. If $v=v_0$, then
\[
    \chi_\infty(x_1,x_2) = \left|\frac{x_2}{x_1}\right|^{ibn},
\]
hence $\mathbf{p}=(0,0)$ and $\mathbf{q}=(-bn,bn)$, and if $v=v_1$, then
\[
    \chi_\infty(x_1,x_2) = \operatorname{sgn}(x_1x_2)\left|\frac{x_2}{x_1}\right|^{ibn} = \frac{x_1}{|x_1|}|x_1|^{-ibn}\frac{x_2}{|x_2|}|x_2|^{ibn},
\]
hence $\mathbf{p}=(1,1)$ and $\mathbf{q}=(-bn,bn)$. Thus, we have $\mathbf{p}=(a,a)$ in both cases. The Gamma factor is given by
\[
    L_\infty(\chi,s) = \Gamma\left(\frac{s+a+ibn}{2}\right)\Gamma\left(\frac{s+a-ibn}{2}\right).
\]
Next, we calculate $W(\chi)$. We have
\[
    i^{-\operatorname{Tr}(\bar{\mathbf{p}})} = i^{-p_1-p_2} = (-1)^a.
\]
As we have remarked above, we take $m=1$, so that
\[
    N\left(\left(\frac{m\sqrt{d}}{|m\sqrt{d}|}\right)^{\bar{\mathbf{p}}}\right) = \left(\frac{\sqrt{d}}{\sqrt{d}}\right)^{p_1}\left(\frac{-\sqrt{d}}{\sqrt{d}}\right)^{p_2} = (-1)^a.
\]
Therefore, the root number $W(\chi)$ in this case is simply $1$. Because the different in a real quadratic field is the principal ideal $\mathfrak{d} = (\sqrt{d})$, the class of principal ideals is self-dual: we have $\mathfrak{K}\mathfrak{K}' = [\mathfrak{d}]$ for $\mathfrak{K}'=\mathfrak{K}$. Since $\bar{\chi}(\mu) = \lambda^{-n}(\mu)v(\mu) $, the Hecke L-function of $\bar{\chi}$ is $\zeta_{-n}(s,v)$. This concludes our derivation of the functional equation from the theorem.

If $v=v_1$, then $\mathbb{p}\neq \mathbb{0}$ and it follows from the theorem that $\xi_n(s,v_1)$ is entire. The same conclusion in the case $n \neq 0$ and $v=v_0$ does not quite follow from the theorem. It is necessary to look into the proof: The function is holomorphic on $\mathbb{C}$ if $a_0=0$, where $a_0$ is given by a certain integral formula [2, Chapter VII, (8.4) Proposition], and it is possible to show that when $\mathbb{q}=(q_1,q_2)$ is such that $q_1\neq q_2$, then the integral vanishes.

## References

[1] G. Meinardus, *Über das Partitionenproblem eines reell-quadratischen Zahlkörpers* (German), Math. Ann. **126** (1953), 343-361.

[2] J. Neukirch, *Algebraic number theory*. Grundlehren Math. Wiss., 322 [Fundamental Principles of Mathematical Sciences], Springer-Verlag, Berlin, 1999. xviii+571 pp.