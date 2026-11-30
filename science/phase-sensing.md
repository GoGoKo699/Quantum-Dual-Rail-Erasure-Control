# Phase sensing before the loss pulse

Suppose a logical qubit acquires an unknown phase from $`|1\rangle\langle1|`$ before the [controlled loss interval](model.md#physical-model). Use the calibrated right singular modes of the pulse propagator $`A`$ as the logical basis at the start of that interval, and correct the known left singular basis on survival. A parameter-independent basis change can provide the alignment after phase encoding. The resulting survivor operator is $`\mathrm{diag}(\sqrt{s_0},\sqrt{s_1})`$, where $`s_0,s_1`$ are the two survival eigenvalues. The receiver observes vacuum flags, and the local quantum Fisher information (QFI) includes all trials. The pulse duration $`T`$ charges the continuous rail loss and bounded coupling. Phase encoding, any basis changes and the flag measurement are separate operations.

The [versioned proof](https://github.com/GoGoKo699/Quantum-Erasure-Budget-Metrology/blob/14a4ee70d3eb4efb04cdda537ab4de7cca5799d8/science/unequal-rail-loss.md) in [Quantum-Erasure-Budget-Metrology](https://github.com/GoGoKo699/Quantum-Erasure-Budget-Metrology) gives the exact finite-array QFI for identical independent copies of this channel. Its receiver can recover the erased logical charge on trials with at least one survivor, using the survivors and a protected register, without access to the baths.

## Exact single-sensor deadline frontier

Let $`q`$ be the encoded population of $`|1\rangle`$. The vacuum flag probability is phase independent. The conditional surviving qubit carries QFI $`4s_0s_1q(1-q)/[s_0(1-q)+s_1q]^2`$, so multiplying by survivor probability and optimizing $`q`$ gives

```math
q_*=\frac{\sqrt{s_0}}{\sqrt{s_0}+\sqrt{s_1}},\qquad
F^*_{\mathrm{raw}}(1;s_0,s_1)=\frac{4s_0s_1}{(\sqrt{s_0}+\sqrt{s_1})^2}.
```

The same upper bound holds with a protected reference. Conditioned on success the joint state can be taken pure and the QFI is four times the variance of its logical charge. The vacuum branch is phase independent. A single pure sensor at the population above attains the bound.

At fixed $`T`$ the [determinant identity](model.md#the-determinant-budget) gives the unordered eigenvalues $`b(T)e^{\pm r}`$ with $`r\ge0`$. Therefore

```math
F^*_{\mathrm{raw}}(1)=b(T)\mathrm{sech}^2(r/2),\qquad
F_{\mathrm{deadline}}(1;T)=b(T)\mathrm{sech}^2\!\left(\frac12\log\frac{b(T)}{p_*(T)}\right),
```

where $`p_*(T)`$ is the [optimal minimum survival](frontier.md#pulse-and-guarantee). Minimizing $`r`$ is exactly the original control objective, so the same pulse optimizes this aligned, single-sensor phase experiment at each deadline. For a fixed unequal survival pair the terminal filter produces exact erasure at $`\min(s_0,s_1)`$, which gives strictly lower QFI for a single sensor. The full finite-array proof establishes the same strict loss of optimal QFI at every finite array size when both survivals are positive and unequal, allowing protected storage.

## Ten sensors can favor leaving the coupling off

Fix $`T>0`$. Take one stable rail and a phase-sensing rail with decay rate $`-2\log(7/8)/T`$. Then $`b(T)=7/8`$ and $`a=-\log(7/8)/(2T)`$. Set the cap to $`\sqrt{a^2+\pi^2/T^2}`$. The least-survival-optimal pulse achieves exact coherent erasure at this deadline. Its QFI in a ten-sensor experiment is bounded by $`29.866`$, even with arbitrary protected memory. To obtain the bound, use the sister project's random-count objective $`H(v)=100\sum_t\binom{10}{t}(1/8)^t(7/8)^{10-t}f_t(v)`$, where $`v`$ is the normalized input charge variance, $`f_0(v)=v`$, $`f_{10}(v)=0`$, and $`f_t(v)=v(1-v)/[1+(9t/(10-t)-1)v]`$ for the other counts. Concavity and the positive derivative at $`v=18/25`$ give the rational upper bound $`H(18/25)+(7/25)H'(18/25)\lt29.866`$.

Turn the drive off for the same duration. The two survivals are now $`1`$ and $`49/64`$. Encode charge on the lossy rail, and prepare the equal coherent superposition of the ten-qubit Dicke states of charges 2 and 10. Each loss identifies one erased unit of charge, so the receiver needs only the location flags and the survivors. For $`P_w(j)=\binom wj(15/64)^j(49/64)^{w-j}`$, the local QFI of the probe is

```math
128\sum_{j=0}^{2}\frac{P_2(j)P_{10}(j)}{P_2(j)+P_{10}(j)}\gt30.89.
```

For a fixed erased set, the remaining probe is pure. The receiver uses a local phase-sensitive measurement within that branch. Counts above two contribute zero because only the initial charge 10 remains possible. The unfiltered experiment therefore gives higher phase sensitivity with no protected register at the same deadline and coupling cap. Choosing the optimal raw waveform for a general sensor array remains open.
