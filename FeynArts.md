## Table of Contents
* [What is FeynArts?](#what)
* [Using FeynArts with FeynCalc](#fa_plus_fc)
* [Patching FeynArts for FeynCalc](#patching_fa)
* [Using patched and unpatched FeynArts on the same system](#using_fa)
* [Technical details](#technical_fa)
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

<a name="fa_mirror"/>
## The feynarts-mirror repository

The website of FeynArts doesn't provide a public repository and uses a special versioning system, where the version number is upped only for new features but not for bugfixes. Since the FeynCalc developers are highly interested in maintaining some level of compatibility between FeynCalc and FeynArts, we created a Git repository [here](https://github.com/FeynCalc/feynarts-mirror) on GitHub to monitor the changes between different FeynArts releases. Except for the _Readme.md_ file, the content of that repository should be identical to the content of the most recent FeynArts tarball.





