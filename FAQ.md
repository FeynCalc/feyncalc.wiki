## Frequently Asked Questions
* [FeynCalc is open-source but it requires Mathematica which is proprietary. Why?](#why_mathematica)
* [Since FeynCalc is open-source, why can't you just port it to work with Maxima, Axiom, sympy etc.?](#why_not_sth_else)
* [Why should I use FeynCalc when there are other tools that can compute Feynman diagrams faster and easier?](#why_feyncalc)
* [Why would one use "slow" Mathematica for algebraic manipulations when you can take FORM?](#why_not_form)
* [What is the relation between FeynCalc and FormCalc?](#fcfc)
* [Is FeynCalc used in professional research?](#cit)
* [What is the difference between stable and development versions of FeynCalc?](#devsta)
* [Does FeynCalc support working in other spacetime dimensions than 4?](#other_dims)
* [What do "FeynCalcExternal", "FCI", "FeynCalcExternal" and "FCE" mean?](#fci_fce)
* [How can I get a complete list of FeynCalc objects?](#list_of_objects)
* [How can I automatically generate amplitudes for my Feynman diagrams to evaluate them with FeynCalc?](#auto_amps)
* [FeynArts' functions CreateTopologies, InsertFields and Paint generate a lot of text output that makes my notebook difficult to read. How can I avoid this?](#faverbose)
* [What are the sign conventions used in FeynArts?](#fasigns)
* [Why DiracTrace doesn't evaluate my expression?](#dtrace)
* [Can I use FeynCalc's tensors together with Mathematica's tensors (e.g. `KroneckerDelta`, `LeviCivitaTensor`)  and tensor functions (e.g. `TensorContract`, `TensorTranspose`, `TensorProduct`)?](#mtensors)
* [Why there is no Kronecker delta in FeynCalc?](#kronecker)
* [FeynCalc denotes all spinors with a phi letter. How do I distinguish between u, ubar, v and vbar?](#spinors)
* [In FeynCalc the Lorentz indices of the epsilon tensor are sometimes replaced by 4-momenta. What does 
this mean?](#eps)
* [How are the loop integrals in FeynCalc normalized?](#loopnorm)
* [How can I define a complex four vector?](#compvec)
* [The result of a loop calculation with FeynCalc 9.1 or above is different from the result that I get with an older version. Is it a bug?](#limitto4)
* [I created a custom model for FeynArts using FeynRules. How  can I use it for calculations with FeynCalc?](#fafr)
* [How does FeynCalc treat the 5th Dirac matrix g^5 in D-dimensions?](#g5ddim)
* [Why should I avoid using OneLoop?](#oneloop)
* [Tensor reduction with TID is very slow, is there a way to accelerate it?](#tidslow)

----



### FeynCalc is open-source but it requires Mathematica which is proprietary. Why? <a name="why_mathematica"/>

Even though Mathematica is proprietary, we consider it to be an exceptionally good tool for symbolic manipulations in terms of performance, functionality and documentation. Furthermore, as far as QFT computations are concerned, there are plenty of tools like FORM, GiNaC, GoSam, sympy etc. that are open-source and don't rely on proprietary software. Therefore, no one is forced to use FeynCalc
and Mathematica if he or she doesn't want to. 

### Since FeynCalc is open-source, why can't you just port it to work with Maxima, Axiom, sympy etc.? <a name="why_not_sth_else"/>

The source code of FeynCalc strongly relies on the rule based programming paradigm that is common
in Mathematica. Porting this amount of internal logic to a different system would require a lot of
time and effort that can be better spent on improving FeynCalc and adding new features. However, since 
FeynCalc is published und LGPLv3 there is nothing preventing a person with enough time, knowledge and
motivation to port the source code to something he or she finds more appropriate than Mathematica.


### Why should I use FeynCalc when there are other tools that can compute Feynman diagrams faster and easier? <a name="why_feyncalc"/>

It is true that some tools provide much higher automation level than FeynCalc, such that  in some
cases the user just has to specify which fields go in and out and then enter a couple of standard commands. 
This is especially true for standard model processes where the corresponding models are usually already supplied by the developers.

However, you must also be aware that such tools often act like a black box, where you can hardly understand how the computation is actually done without looking into the source code. This behavior can be rather inconvenient if the result you obtain is not what you expect and you would like to "debug" the computation.

FeynCalc, on the other hand, allows you to organize your computations in the manner which is most convenient
for you. For example, you can decide if the SU(N) algebra should be done before or after tensor decomposition of the loop integrals or whether it makes sense to simplify the Dirac algebra before squaring the matrix element or not. With this amount of flexibility you can work with FeynCalc in a similar way as you would do when doing a calculation with pen and paper. It also makes it easier for you to compare to the results of other people or perform cross checks of the intermediate results. Of course, to benefit from all this freedom you must very well understand what you are computing and what kind of result you expect to obtain.

Last but not least, if you are familiar with Mathematica programming, it is quite easy to extend FeynCalc and 
add features that are required for your computation but are not available in the official version.

### Why would one use "slow" Mathematica for algebraic manipulations when you can take FORM? <a name="why_not_form"/>

When it comes to algebraic manipulations that are common in QFT computations, FORM is indeed a valid  alternative to Mathematica, in particular in terms of performance. Unfortunately, FORM doesn't provide any convenient interface to interact with the user. While this is fine if you write code for a particular computation, a general framework would inevitably require some kind of wrapper that generates FORM code out of user's input and converts FORM output to the something more readable. While similar approaches have been successfully employed by different developers, we believe that choosing Mathematica over FORM doesn't  automatically make FeynCalc slower than similar software tools. If the performance of FeynCalc is really an issue for you, you still can use FeynCalcFormLink to let FORM evaluate parts of your code and return the result back to FeynCalc.


### What is the relation between FeynCalc and FormCalc? <a name="fcfc"/>

[FormCalc](http://www.feynarts.de/formcalc/) is a Mathematica package for calculating Feynman diagrams developed by Thomas Hahn ([hep-ph/9807565](http://arxiv.org/abs/hep-ph/9807565)). For performance reasons, most of the computations are done using [FORM](http://www.nikhef.nl/~form/). However, the input and output are handled by Mathematica, so that the
user doesn't really need to know FORM in order to use FormCalc. A nice feature of FormCalc is the seamless integration with FeynArts, i.e. FormCalc can evaluate FeynArts diagrams out of the box. This is not surprising since both packages are mainly developed by the same person. 

Despite the similarity in the names and the fact that both tools are used for doing similar things, FeynCalc and FormCalc are not related to each other in
any way. Both are independent projects developed by different people.

### Is FeynCalc used in professional research? <a name="cit"/>
Yes! See the citations list of the original FeynCalc paper on [INSPIRE](http://inspirehep.net/record/28757/citations?ln=en).

### What is the difference between stable and development versions of FeynCalc? <a name="devsta"/>

In short, the stable version of FeynCalc is the last officially released
version of the package. This version receives support until the next
official release, in the sense that we will provide patches to fix the
discovered issues or ensure the compatibility to the newly released
Mathematica versions. While those patches will fix bugs, they will
not introduce any new features.

The development version of FeynCalc is the test ground for new ideas,
features and functions. There is no guarantee that everything will work
and some previously introduced symbols may be renamed or removed
without further notice. When the development version is considered to
be robust enough, it gets released as the new stable version.

Both versions are publicly available in the official FeynCalc repository.

* The stable version is contained in the [hotfix-stable](https://github.com/FeynCalc/feyncalc/tree/hotfix-stable) branch
* The development version resides in the [master](https://github.com/FeynCalc/feyncalc/tree/master) branch

The installation instructions for both versions are available [here](https://github.com/FeynCalc/feyncalc/wiki/Installation)

Notice that many of the [examples](https://github.com/FeynCalc/feyncalc/tree/master/FeynCalc/Examples) shipped with the development version will not run with the stable version since they make use 
of new, previously unavailable routines.

### Does FeynCalc support working in other spacetime dimensions than 4? <a name="other_dims"/>

FeynCalc can handle objects in 4 and D dimensions, where D is understood in the sense of dimensional regularization. Explicitly, the user can enter objects (e.g. momenta, metric tensors, Dirac matrices) that live
in 4, D and D-4 dimensions, where D can be any symbol like D, d, dim etc. Specifying dimension in a different way (e.g. by writing 2, 3, 10, D-5, D+1, 2 Epsilon etc.) is not supported. If quantities in different dimensions are contracted with each other, the contraction is always resolved according to the rules of the Breitenlohner-Maison-'t Hooft-Veltman (BMHV) scheme. For example, contracting a D-dimensional vector with the D-4 dimensional metric tensor will return a D-4 dimensional vector, while contracting a 4 dimensional Dirac matrix with a D-4 dimensional Dirac matrix will give zero.

### What do "FeynCalcExternal", "FCI", "FeynCalcExternal" and "FCE" mean? <a name="fci_fce"/>

"FeynCalcInternal" or "FCI" is the name of the notation that FeynCalc uses to encode different physical entities as Mathematica  functions. This notation is very useful for _programming_ FeynCalc, but can be
rather inconvenient and verbose when used by the user for _working_ with FeynCalc. To address this issue FeynCalc also supports a different notation, called "FeynCalcExternal" or "FCE" which is much shorter and easier to use than "FCI". For example, a D-dimensional momentum vector in the FCI notation reads  ```Pair[LorentzIndex[mu, D], Momentum[p, D]]``` while in the FCE notation it is just ```FVD[p,mu]```. FeynCalc provides the functions ```FeynCalcInternal``` or ```FCI```  and ```FeynCalcExternal``` or ```FCE``` to convert between the two notations. The user input can use any of the two notations or even mix them.
For example,

```Contract[FV[p,mu] MT[mu,nu]]```,

```Contract[Pair[LorentzIndex[mu], LorentzIndex[nu]]*Pair[LorentzIndex[mu], Momentum[p]]]``` and

```Contract[Pair[LorentzIndex[mu], Momentum[p] MT[mu,nu]]]```

are all valid FeynCalc expressions. This is because all FeynCalc functions first convert the
user input to the FCI notation. Some commonly used FCE functions are
* ```GA[mu]``` (Dirac matrix in 4 dimensions) for ```DiracGamma[LorentzIndex[mu]]```
* ```GS[p]``` (Dirac slash in 4 dimensions) for ```DiracGamma[Momentum[p]]```
* ```FV[p,mu]``` (Vector in 4 dimensions) for ```Pair[LorentzIndex[mu], Momentum[p]]```
* ```LC[mu, nu, rho, sigma]``` (epsilon tensor in 4 dimensions) for ```Eps[LorentzIndex[mu], LorentzIndex[nu], LorentzIndex[rho], LorentzIndex[sigma]]```
* ```MT[mu, nu]``` (metric tensor in 4 dimensions) for ```Pair[LorentzIndex[mu], LorentzIndex[nu]]```
* ```SP[p1,p2]``` (scalar product in 4 dimensions) for ```Pair[Momentum[p1], Momentum[p2]]```

To get the complete list of the FCE functions evaluate ```$FCS```.


### How can I get a complete list of FeynCalc objects? <a name="list_of_objects"/>

A complete list of FeynCalc objects is stored in the variable ```$FeynCalcStuff```. Not all functions are documented yet. Some are either very special ones (e.g. for tools for 2-loop QCD diagrams originating in twist-2 OPE) or still experimental. 


### How can I automatically generate amplitudes for my Feynman diagrams to evaluate them with FeynCalc? <a name="auto_amps"/>

The simplest way is to use FeynArts and convert its output to Feyncalc. See [here](https://github.com/FeynCalc/feyncalc/wiki/FeynArts) for more information on making FeynArts work with FeynCalc.


### FeynArts' functions CreateTopologies, InsertFields or Paint generate a lot of text output that makes my notebook difficult to read. How can I avoid this? <a name="faverbose"/>

First of all, make sure that you put a semicolon after each FeynArts function, e.g.

```Mathematica
    tops = CreateTopologies[0, 2 -> 2];
    diags = InsertFields[tops, ...];
    Paint[diags];
```

Second, you can prevent FeynArts from printing info messages by setting 

```Mathematica
    $FAVerbose=0;
```

Finally, as far as the graphical output via ```Paint``` is concerned, you can use the options ```Numbering``` and ```SheetHeader``` to control the amount of additional information when visualizing your diagrams. Last but not least, using the ```ColumnsXRows``` option can make the diagrams look bigger and thus more readable. Compare  the output of 

```Mathematica
    tops = CreateTopologies[0, 2 -> 2]
    diags = InsertFields[tops, {F[2, {1}], -F[2, {1}]} -> {F[2, {1}], -F[2, {1}]}, 
    InsertionLevel -> {Classes}, Model -> "SM", ExcludeParticles -> {S[1], S[2], V[2]}]
    Paint[diags]
```

with

```Mathematica
    $FAVerbose=0;
    tops = CreateTopologies[0, 2 -> 2];
    diags = InsertFields[ tops, {F[2, {1}], -F[2, {1}]} -> {F[2, {1}], -F[2, {1}]}, 
    InsertionLevel -> {Classes}, Model -> "SM", ExcludeParticles -> {S[1], S[2], V[2]}];
    Paint[diags, ColumnsXRows -> {2, 1}, Numbering -> None, SheetHeader -> False];
```

and you will immediately see the difference.

### What are the sign conventions used in FeynArts? <a name="fasigns"/>
The `CreateFeynAmp` function of FeynArts generates `I*M` multiplied by the value of `PreFactor`, which is set to `-I*(2Pi)^(-4 LoopNumber)` by default. Hence, for a tree level diagram you will get `M` as an output. To get `I*M` you need to change the value of PreFactor to `1`, i.e. use

```Mathematica
    CreateFeynAmp[diags, PreFactor -> 1]
```

The signs in the vertices depend on the model used. The `SM` model is based on the conventions used in arXiv:0709.1075. This means that 

* The 2 Leptons-Gauge Boson vertex (e.g. 2 electrons-photon) is proportional to i e g^mu

* The 2 Quarks-Gauge Boson vertex is defined is proportional to - i Q g  g^mu, where for charged bosons (photon, Z, W)
Q is the electric charge of the quark, i.e. 2/3 for the up-type quarks and -1/3 for the down type quarks and for the 
gluon Q is just 1. So the 2 Quarks - Gluon vertex goes like - i g.

The same conventions are used in Bohm, Denner, Joos, "Gauge Theories of the Strong and Electroweak Interaction" and in Pokorski, "Gauge Field Theories". Keep in mind that the conventions in Peskin and Schroeder are different! There 
the 2 electrons-photon is proportional to - i e g^mu, the 2 quarks-gluon vertex to  i g g^mu, 2 quarks-photon vertex to i Q g  g^mu.

### Why DiracTrace doesn't evaluate my expression? <a name="dtrace"/>
By default `DiracTrace` isn't immediately applied. This is because in practical computations one often doesn't evaluate the trace right away, either because one wants to work with the expression inside the trace first or because it is desirable to have the final result with an unevaluated trace. An immediate evaluation of DiracTrace can be invoked by setting the option `DiracTraceEvaluate` to `True` or by replacing `DiracTrace` with `TR`. For example, `DiracTrace[GA[mu, nu]]` remains unevaluated but `DiracTrace[GA[mu, nu],DiracTraceEvaluate -> True]` or `TR[GA[mu, nu]]` are evaluated immediately.


### Can I use FeynCalc's tensors together with Mathematica's tensors (e.g. `KroneckerDelta`, `LeviCivitaTensor`)  and tensor functions (e.g. `TensorContract`, `TensorTranspose`, `TensorProduct`)? <a name="mtensors"/>
No, you cannot mix those objects. FeynCalc's tensor functions like `Contract` can work properly only with tensors that are defined in FeynCalc (i.e. `FV`, `MTD`, `TensorFunction`). The same goes for Mathematica's `TensorContract` applied to FeynCalc`s tensors. Trying to combine tensors from Mathematica and FeynCalc will either not evaluate at all or produce wrong results.


### Why there is no Kronecker delta in FeynCalc? <a name="kronecker"/>
FeynCalc doesn't really distinguish between upper and lower Lorentz indices. This is perfectly fine as long as you're working with manifestly Lorentz covariant expressions where Einstein summation convention is understood (which is normally the case in relativistic, manifestly Lorentz covariant QFTs like QED, QCD etc.). Hence, instead of Kronecker's delta you would use the metric tensor `MT[mu,nu]` (in 4-dimensions) or `MTD[mu,nu]` (in D-dimensions). This is not surprising since the Minkowskian Kronecker delta is just the metric tensor with one index up and the other down. If one of those indices is a dummy index, you can always pull it upstairs or downstairs, thus converting your Kronecker delta into metric tensor with both indices up or down.

### FeynCalc denotes all spinors with a phi letter. How do I distinguish between u, ubar, v and vbar? <a name="spinors"/>
FeynCalc (and FeynArts) figure out the type of the spinor depending on its
position in the chain and the sign of its momentum. The first spinor in the chain
with positive momentum is ubar (outgoing fermion) and if the momentum is negative it is vbar 
(ingoing antifermion). Likewise, the last spinor in the chain with positive momentum is u (ingoing
fermion) and if the momentum is negative it is v (outgoing antifermion).


### In FeynCalc the Lorentz indices of the epsilon tensor are sometimes replaced by 4-momenta. What does this mean? <a name="eps"/>
It is just a convention (also used e.g. in FORM) to denote contractions between 4-vectors and the epsilon tensor. So, `LC[mu, nu, rho][p]` is the same as `Contract[LC[mu, nu, rho, si] FV[p, si]]`. There is also a technical reason for using this notation. Writing conctractions without explicitly introducing dummy indices avoids the necessity to canonicalize the indices, e.g. to ensure that say `LC[mu, nu, rho, si] FV[p, si] - LC[mu, nu, rho, tau] FV[p, tau]` is indeed zero.


### How are the loop integrals in FeynCalc normalized? <a name="loopnorm"/>
FeynCalc contains two objects that represent loop integrals: `FAD` and  `PaVe`.
`FAD` is the denominator of a general loop integral and doesn't imply any
normalization factors. E.g.

 * `FAD[{p,m}]` stands for `\Int d^D p 1/[p^2-m^2]`
 * `FAD[{q1-p,m},{q2,m},{q1-q2}]` stands for
`\Int d^D q1 d^D q2  1/([(q1-p)^2-m^2] [q2^2-m^2] [(q1-q2)^2])`
 * `(FVD[l,mu] z^2 + FVD[p,mu]SPD[p,l])FAD[{l,m1},{l-p,m2}]` stands for
`\Int d^D l (l^mu z^2 + p^mu p.l)/[p^2-m^2]`

`PaVe` stands (depending on its arguments) for a Passarino-Veltman coefficient or scalar
function. In FeynCalc they are normalized differently as compared to the literature,
such that

`PaVe[0, {}, {m}]` (1-point scalar function) stands for `1/(I Pi^2) \Int d^D 1/[l^2-m^2]`

the same normalization holds also for all the other PaVe functions. This normalization
is used also e.g. in the OneLoop package.

To sum it up, if we denote `\Int d^D p/(2Pi)^4 1/[p^2-m^2]` (1-loop tadpole integral with the standard
normalization) as `I0` and `(16 Pi^2) I0/I` (1-point PaVe scalar function with the standard
normalization) as `A0`, then we have

* `FAD[{p,m}]` = `(2Pi)^D I0` = `I Pi^2 (2 Pi)^(D-4) A0` = `I Pi^2 PaVe[0, {}, {m}]`

This is consistent with the well known relation

* `I0 = I/(16 Pi^2) A0`

Note, than when you convert FAD-type loop integrals to PaVe, FeynCalc automatically introduces the prefactor 1/(I Pi^2), to account for the fact that

* `PaVe[0, {}, {m}] -> 1/(I Pi^2) FAD[{p,m}]`

If the prefactor `1/(2Pi)^D`  in front of each 1-loop integral from `FAD` or `PaVe` is taken to be implicit (i.e. it understood but not written down explicitly), then one can conveniently work with the following replacements

* `FAD[{p,m}]` -> `I0`
* `FAD[{p,m}]` -> `I/(16 Pi^2) A0`
* `PaVe[0, {}, {m}]` -> `1/(I Pi^2) I0`
* `PaVe[0, {}, {m}]` -> `1/(2 Pi)^4 A0`

For practical purposes, this approach is indeed the most covneinent one. If you are generating your
amplitudes with FeynArts, you need to use the option `Prefactor` of `CreateFeynAmp` to prevent FeynArts from adding explicit `1/(2Pi)^D` prefactors. For example, `CreateFeynAmp[myDiagrams, PreFactor -> -1]` will generate you the amplitude (I*M) without those prefactors.


### How can I define a complex four vector? <a name="compvec"/>
The simplest way is to write something like `FV[{a,I},mu]`. The presence of an explicit `I` will make this vector change under `ComplexConjugate`, such that 
```
ComplexConjugate[FV[{a,I},mu]]//FCE
```
will give you `FV[{a,-I},mu]`.


### The result of a loop calculation with FeynCalc 9.1 or above is different from the result that I get withan older version. Is it a bug? <a name="limitto4"/>

Not necessarily. If somewhere in your code you naively take the `D` to the `4` limit with

```Mathematica
myexp /. D -> 4
```
then most likely it is not a bug. As you should know, in dimensional regularization divergent 1-loop integrals can be parametrized as
```Mathematica
c0/Epsilon + c1
```
where `c1` is the finite part. When such an integral is multiplied by a rational function of `D`, with `D= 4 - 2 Epsilon`, the `D`-dependent prefactor modifies the finite part, as `Epsilon/Epsilon = 1`. This is why should never naively set `D = 4` in your expression, as long as it contains `D`-dependent prefactors. 

But it worked with older FeynCalc versions! 
Older FeyncalcVersions had the option `$LimitTo4` set to `True`. This allowed `OneLoop` and `PaVeReduce` to simplify objects like `f(D) * LoopIntegral` by exploiting the fact that UV-divergent parts of 1-loop scalar integrals are well known. However, this trick works only for integrals that are only UV-divergent. As soon as IR-divergences appear, this procedure will return inconsistent results. In the early 90s, when FeynCalc appeared, it was common to regularize IR-divergences with fictitious masses, such that `$LimitTo4` was often useful. Since most users seem not to be aware of this subtlety, the option `$LimitTo4` was reworked in FeynCalc 9.1 Now `$LimitTo4` uses the trick only for A0 and B0 coefficient functions, that are only UV-divergent. `C0` and `D0` functions (that can be IR-divergent ) are taken care of only when `$LimitTo4IRUnsafe` is set to `True`. By default, both options are now set to `False`. This ensures that the results returned by FeynCalc are always correct. If needed, `$LimitTo4` can be activated by the user. This is also safe, apart from the case when one uses `$KeepLogDivergentScalelessIntegrals`  to disinguish between UV and IR divergences. Finally `$LimitTo4IRUnsafe`, should be set to `True` only when you explictly take care to regularize all of the IR divergences in your loop integrals by hand, so that they do not manifest themselves at `1/Epsilon` poles.

So if you want newer FeynCalc versions to reproduce your old results, you can use

```Mathematica
$LimitTo4 = True;
$LimitTo4IRUnsafe = True;
```

Just make sure that you understand what you are doing. My recommendation is, however, to leave both options disabled. If you need analytic results for your 1-loop integrals, it is better to use [FeynHelpers](https://github.com/FeynCalc/feynhelpers).


### I created a custom model for FeynArts using FeynRules. How  can I use it for calculations with FeynCalc? <a name="fafr"/>

You need to copy your model to `FileNameJoin[{$FeynArtsDirectory, "Models"}]` and evaluate (needed only once)

```Mathematica
FAPatch[PatchModelsOnly -> True];
```

This will patch the new model to be compatible with FeynCalc, after which you can follow the standard procedure of
generating amplitudes with patched FeynArts and converting them to FeynCalc using `FCFAConvert`. Notice that some models you create with FeynRules might not work with FeynCalc, if they contain objects that are not present in FeynCalc (e.g. Majorana spinors)

### How does FeynCalc treat the 5th Dirac matrix g^5 in D-dimensions? <a name="g5ddim"/>

FeynCalc essentially offers two ways to handle the Dirac algebra involving g^5 in D-dimensions. The default is anticommuting g^5 which corresponds to the naive dimensional regularization (NDR). That is, 

```
DiracSimplify[GA[5].GAD[mu]]
```

returns 

```
-GAD[mu].GA[5]
```

As far as Dirac traces are concerned, a trace that contains an even number of g^5 (so that they can be anticommuted to the very right and eliminated via (g^5)^2 = 1) can be computed directly, e.g.

```
DiracSimplify[DiracTrace[GAD[i1,i2,i3,i4].GA[5].GAD[i5,i6].GA[5]]]
```

does not cause any problems. If the trace contains an odd number of g^5, NDR does not provide an unambiguous prescription to deal with such quantities. Therefore, FeynCalc will refuse to calculate such a trace, cf.

```
DiracSimplify[DiracTrace[GAD[i1,i2,i3,i4].GA[5]]]
```

An alternative prescription to handle g^5 available in FeynCalc is the so-called t'Hooft-Veltman scheme, also known as Breitenlohner-Maison-t'Hooft-Veltman (BMHV) scheme. This scheme is algebraically consistent in the sense that D-dimensional traces involving any number of g^5 can be evaluated unambigously. However, it is often perceived as cumbersome,
as in this scheme we must explicitly distinguish between quantities (Dirac matrices, Lorentz vectors etc.) that live in D, 4 and D-4 dimensions. Furthermore, this scheme breaks axial Ward identitites that have to be manually restored with a special counter-term. Cf. e.g. arXiv:1809.01830, p. 101 for a brief overview. This scheme is activated by setting the global variable `$BreitMaison` to `True`. After that FeynCalc can directly calculate traces with an odd number of g^5

```
$BreitMaison=True;
DiracSimplify[DiracTrace[GAD[i1,i2,i3,i4,i5,i6].GA[5]]]
```

As one can immediately see, the price to pay is that the algebra involving g^5 becomes more complicated

```
DiracSimplify[GA[5].GAD[mu]]
```

In this context quantities living in different dimensions are distinguished by having a bar (4-dimensions)
a hat (D-4 dimensions) or no additional markers (D-dimensions). Cf.

```
{GAD[mu], GSD[mu], FVD[p,mu], SPD[p,q]} (*D-dim*)
{GA[mu], GS[mu], FV[p,mu], SP[p,q]} (*4-dim*)
{GAE[mu], GSE[mu], FVE[p,mu], SPE[p,q]} (*D-4-dim*)
```

To return to the NDR scheme, you need to set

```
$BreitMaison=False
```

Notice that FeynCalc merely evaluates the user expressions according to the scheme setting.  Since
g^5 in D-dimensions is always a problematic topic, it is up to you to make sure that what you are
calculating makes sense from the physics point of view. Moreover, in case of the BMHV scheme, it is
your task to workout the additional counter terms (which is often very nontrivial) and ensure that
the axial current conservation is restored.

### Why should I avoid using OneLoop? <a name="oneloop"/>

`OneLoop` is a legacy function that was originally introduced to completely handle the evaluation of
1-loop amplitudes in FeynCalc. Over the years, we realized that this approach is not very flexible
and that it is often better to tackle the evaluation of the amplitude by applying lower level functions
such as `TID`, `DiracSimplify`, `SUNSimplify` etc. in the order determined by the type of the given
amplitude. Moreover, it was observed that in some cases `OneLoop` may return inconsistent results, 
especially when calculating diagrams that involve `g^5`. Unfortunately, the enormous complexity of the
`OneLoop` source code makes it unlikely that it can be fixed and debugged in the near future. This is
why we recommend the FeynCalc users to avoid calling `OneLoop` altogether and use other (simpler) functions instead.
In particular, as far as the tensor reduction of 1-loop integrals is concerned, `TID` can do everything
(and even more) that is offered by `OneLoop`.


### Tensor reduction with TID is very slow, is there a way to accelerate it? <a name="tidslow"/>
By default `TID` attempts to reduce all the occurring tensor integrals to scalar ones (tadpole, bubble, triangle
and box). For integrals that are of a high rank and/or depend on many complicated invariants, such a reduction will
generate a huge number of terms. This is why in such cases `TID` might require a lot of time to generate the output. However, very often the reduction to the basic scalar integrals is not really needed. If the output will be evaluated numerically (e.g. using `LoopTools`) or analytically with the aid of `FeynHelpers`, it is fully sufficient to reduce each tensor integral to the corresponding Passarino-Veltman coefficient functions. In this case the reduction occurs much faster and the output is very compact. This mode can be activated via the option `UsePaVeBasis`.
Compare e.g. the output of 

```
TID[FVD[p, mu] FVD[p, nu] FAD[{p, m0}, {p + q1, m1}, {p + q2, m2}], p]
```

with

```
TID[FVD[p, mu] FVD[p, nu] FAD[{p, m0}, {p + q1, m1}, {p + q2, m2}], p,
  UsePaVeBasis -> True]
```
to see the difference.

