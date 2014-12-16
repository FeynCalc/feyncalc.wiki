## Table of Contents
* [What is FeynArts?](#what)
* [Using FeynArts with FeynCalc](#fa_plus_fc)
* [Patching FeynArts for FeynCalc](#patching_fa)
* [Using patched and unpatched FeynArts on the same system](#using_fa)
* [Technical details](#technical_fa)
* [Evaluating the output of FeynArts in FeynCalc](#fatofc)
* [The feynarts-mirror repository](#fa_mirror)


***

<a name="what"/>
## What is FeynArts?

**FeynArts** is a Mathematica package for generating Feynman diagrams and the corresponding amplitudes. The original FeynArts was created by J. Küblbeck, M. Böhm and A. Denner in 1990 ([INSPIRE](http://inspirehep.net/record/27276)). Since 1998 it is developed further by Thomas Hahn ([hep-ph/0012260](http://arxiv.org/abs/hep-ph/0012260)). For more information about FeynArts please visit the [official site](http://www.feynarts.de/). The manual is available [here](http://www.feynarts.de/FA3Guide.pdf).

<a name="fa_plus_fc"/>
## Using FeynArts with FeynCalc

FeynArts is not a part of FeynCalc but its output can be used by FeynCalc to evaluate the generated amplitudes. 
Unfortunately, many FeynArts functions have the same name as the FeynCalc functions which makes Mathematica produce lots of warnings when loading both packages in the same session. 

One possible workaround is to first generate the amplitudes with FeynArts, then save them in a notebook, quit Mathematica, open the notebook and only then load FeynCalc and evaluate the amplitudes. However, this method is rather inconvenient if one wants to play with different options and see how this affects the final result.

The preferred way of using FeynArts with FeynCalc is to patch FeynArts, such that all corresponding FeynArts functions are renamed and no shadowing occurs. In this case one can use FeynArts and FeynCalc in the same Mathematica session without any unwanted interference effects.

To apply the patch it is sufficient to put the unpatched FeynArts inside the FeynCalc directory and load FeynCalc together with the PHI module. FeynCalc will ask for confirmation and then modify the files in the  FeynArts directory. After restarting Mathematica and reloading FeynCalc it will detect the patched FeynArts and load it automatically. Since patched FeynArts resides inside the FeynCalc directory it is still possible to have the original FeynArts as a usual package and use it separately.

<a name="patching_fa"/>
## Patching FeynArts for FeynCalc

Here is the step by step guide for patching FeynArts:

* Download the [latest version](http://www.feynarts.de/) of FeynArts and put *FeynArts-X.X* into
your *HighEnergyPhysics* directory. If you don't know where it is, load FeynCalc and evaluate

    ``` $FeynCalcDirectory ```

* Start Mathematica and type

    ```$LoadTARCER = False;```

    ```$LoadPhi = $LoadFeynArts = True; ```

    ```<< HighEnergyPhysics`FeynCalc`; ```

* A dialog asking if you want to patch FeynArts will appear. Type *yes* and hit OK. Wait until the patching process finishes [[Images/fapatch.png]]


* Restart Mathematica and try to load just FeynCalc and FeynArts. There should be no warning messages of any kind.

    ```$LoadPhi = $LoadTARCER  = False; ```

    ```$LoadFeynArts = True;```

    ```<< HighEnergyPhysics`FeynCalc`; ```

<a name="using_fa"/>
## Using patched and unpatched FeynArts on the same system

If you patched FeynArts for FeynCalc but also want to use the unpatched version (e.g. for FormCalc),
you can do so without any problems. When you issue

    << FeynArts`

Mathematica will load the original FeynArts version from your ```FileNameJoin[{$UserBaseDirectory, "Applications"}]``` directory. The version
patched for FeynCalc resides inside the *$FeynCalcDirectory* directory and is loaded only from FeynCalc. Furthermore, you can also use Thomas Hahn's FeynInstall script to update the original FeynArts, FormCalc and LoopTools packages without worrying that it will damage the patched FeynArts version. Just make sure that you never load patched FeynArts+FeynCalc and unpatched FeynArts+FormCalc in the same Mathematica session.

<a name="technical_fa"/>
## Technical details

The patch is applied by the ```FAPatch``` function. Have a look at the [source code](https://github.com/FeynCalc/feyncalc/blob/master/FeynCalc/Phi/Extras/FAPatch.m) if you want to know how it works.

<a name="fatofc"/>
## Evaluating the output of FeynArts in FeynCalc
In general, the amplitudes produced by FeynArts cannot be directly evaluated by FeynCalc. However, it is always possible to convert the FeynArts output into the form required by FeynCalc.

Here we collect the corresponding replacement rules and explain why they are necessary. We denote the output of `CreateFeynAmp` with `feynAmp` First of all, we use `FCPrepareFAAmp` (needed only for FeynCalc 9.0 or later) to convert some FeynArts functions to their FeynCalc counterparts.  Then, we replace `FAFeynAmpList` by an ordinary `List`. Extracting the third element from each sublist  of this list we finally obtain a list of the amplitudes that correspond to our diagrams.

    feynAmpNext = Map[ReplaceAll[#, FeynAmp[_, _, amp_, ___] :> amp] &, Apply[List, FCPrepareFAAmp[feynAmp]]]

The resulting amplitudes inside `feynAmpNext` are still not ready to be evaluated by FeynCalc. Depending on the process, some or possibly all of the following replacements are necessary.

* As of now, all spinors in FeynCalc are Dirac spinors, while FeynArts e.g. allows also for Majorana spinors.

  `feynAmpNext // ReplaceAll[#, {DiracSpinor -> Spinor}]&`
   
* FeynArts uses `FermionChains` to denote products of Dirac matrices and spinors. In addition to that,
  non-commutative quantities are wrapped by `NonCommutative`. FeynCalc doesn't support this notation but rather separates all non-commutative objects by `.`

  `feynAmpNext // ReplaceAll[#, {FermionChain -> DOT, NonCommutative-> DOT}]&`

* FeynArts splits fermion-fermion-boson vertices into pieces of left- and right-handed chirality. This is sometimes not really needed, for example if we want to compute some unpolarized matrix elements in pure QCD or QED. The following rule undoes this splitting.

  `feynAmpNext // ReplaceAll[#, (a1__ DiracGamma[x_].DiracGamma[6] a2__ + a1__ DiracGamma[x_].DiracGamma[7] a2__) :> a1 DiracGamma[x] a2]&`

* FeynArts uses FourMomentum with an attribute `Incoming`, `Outgoing` or `Internal` to denote external or loop momenta. In FeynCalc these momenta are denoted by arbitrary symbols like `p1`, `k2`, `l`, `q` etc. The following rule is just an example of how the momenta can be named. The user is free to chose any other symbolic names.

    `feynAmpNext // ReplaceAll[#, {FourMomentum[Incoming, 1] -> p1, FourMomentum[Incoming, 2] -> p2, FourMomentum[Outgoing, 1] -> p3, FourMomentum[Outgoing, 2] -> p4, FourMomentum[Internal, 1]-> l}]&`

* In FeynArts all indices have a common head `Index`, while the first argument specifies the type of the index (`Lorentz` for Lorentz indices, `Gluon` for SU(N) adjoint indices, `Colour` for SU(N) fundamental indices). In FeynCalc each index type has its own head (e.g. `LorentzIndex` for Lorentz indices, `SUNIndex` for SU(N) adjoint indices). This rule takes care about the conversion.

  `feynAmpNext // ReplaceAll[#, {Index[Lorentz, x_] :> LorentzIndex[ToExpression["Lor" <> ToString[x]]], Index[Gluon, x_] :> SUNIndex[ToExpression["Glu" <> ToString[x]]], Index[Colour, x_] :> ToExpression["Col" <> ToString[x]]}]&`

* In FeynArts each polarization vector contains an additonal argument that specifies the type of the field it belongs to. FeynCalc doesn't have that but assumes that the user will choose the correct polarization sum when it comes to squaring the matrix element. 

    `feynAmpNext // ReplaceAll[#, {PolarizationVector[_, x_, y_] :> PolarizationVector[x, y], Conjugate[PolarizationVector][_, x_, y_] :> Conjugate[PolarizationVector[x, y]]}]&`

  Note that until the version 9, all polarization vectors in FeynCalc are transverse. In FeynCalc 9 polarization vectors are not transverse by default. Transversality is enforced by setting the option `Transversality` to `True`, e.g.

    `feynAmpNext // ReplaceAll[#, {PolarizationVector[_, x_, y_] :> PolarizationVector[x, y], Conjugate[PolarizationVector][_, x_, y_] :> Conjugate[PolarizationVector[x, y]]}]&`

* In FeynArts summations over indices are indicated by `SumOver`. FeynCalc doesn't need that since double indices are always assumed to be summed over. Special care might be needed when Einstein's convention is not applicable, e.g. because one has to sum over more than two indices.

    `feynAmpNext // ReplaceAll[#, {SumOver[__] :> 1}]&`

* In FeynArts `SUNT[a,i,j]` is used to denote a color matrix in the fundamental representation with the explicit fundamental indices `i` and `j`, i.e. T^a_{ij}. FeynCalc doesn't support handling explicit fundamental indices out of the box, which is why some care is needed here. Furthermore, in FeynCalc `SUNT[a,b,c]` denotes a chain of color matrices in the fundamental representation with the color indices `a`, `b` and `c`, i.e. T^a T^b T^c. To avoid any confusion, it is useful to first introduce a new  object `SUNTE[{a},i,j]` that represents T^a_{ij}

    `feynAmpNext // ReplaceAll[#, {SUNT[a_, i_, j_] :> SUNTE[{SUNIndex[a]}, SUNIndex[i], SUNIndex[j]]}]&`

  Then one can define a simple function `SUNTESimplify` to handle such objects in a consistent way

    `SUNTESimplify[ex_] := ex //. {SUNTE[{x__}, i_, j_] SUNTE[{y__}, j_, k_] :> SUNTE[{x, y}, i, k], 
    SUNDelta[x_, y_] SUNTE[{x_}, a1_, b1_] SUNTE[{y_}, a2_, b2_] :> SUNTE[{x}, a1, b1] SUNTE[{x}, a2, b2], 
    SUNTE[{x__}, i_, i_] :> SUNSimplify[SUNTrace[SUNT[x]], Explicit -> True, SUNNToCACF -> False]};`

 For aesthetic reasons one may also introduce a proper typesetting for `SUNTE`

    `SUNTE /: MakeBoxes[SUNTE[{a__}, b_, c_], TraditionalForm] := SubsuperscriptBox["T", 
   RowBox[{ToBoxes[UnderBar[b]], ToBoxes[UnderBar[c]]}], ToBoxes[{a}, TraditionalForm]];`

    `SUNTE /: MakeBoxes[SUNTE[{a__}, SUNIndex[b_], SUNIndex[c_]], TraditionalForm] := SubsuperscriptBox["T", RowBox[{ToBoxes[UnderBar[b]], ToBoxes[UnderBar[c]]}], ToBoxes[{a}, TraditionalForm]];`

<a name="fa_mirror"/>
## The feynarts-mirror repository

The website of FeynArts doesn't provide a public repository and uses a special versioning system, where the version number is upped only for new features but not for bugfixes. Since the FeynCalc developers are highly interested in maintaining some level of compatibility between FeynCalc and FeynArts, we created a Git repository [here](https://github.com/FeynCalc/feynarts-mirror) on GitHub to monitor the changes between different FeynArts releases. Except for the _Readme.md_ file, the content of that repository should be identical to the content of the most recent FeynArts tarball.

