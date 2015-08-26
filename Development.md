# Introduction

If you are using FeynCalc in your research activities on a regular basis, sooner or later you will encounter situations, where FeynCalc is missing something that you need. Provided that you have some knowledge in Mathematica programming, you can in principle extend FeynCalc with whatever you want, where the only limits are your skills and the amount of time you want to invest into it.

Here we collect some tips and recommendations for extending/modifying FeynCalc

# Unit tests

To improve the code quality of FeynCalc and avoid new bugs or regressions we employ a large number of [unit tests](https://en.wikipedia.org/wiki/Unit_testing). The tests are written using Mathematica's native framework `MUnit` and can be found in the [Tests](https://github.com/FeynCalc/feyncalc/tree/master/Tests) directory of the FeynCalc repository

The unit tests are useful not only for the developers. If you are modifying the source code of FeynCalc for your own needs or using FeynCalc together with other packages on the same kernel, it might be useful to check if FeynCalc is still working properly. This can be done by running the test suite and analyzing the results.

## Running unit tests

### Prerequisites

* Download the [latest](https://github.com/FeynCalc/feyncalc/archive/master.zip) development snapshot and extract it to some directory, say `FC-github`

### With Wolfram Workbench

If you have access (see [this](https://mathematica.stackexchange.com/questions/18183/how-to-install-the-wolfram-workbench-plugin-into-eclipse-kepler)) to Wolfram Workbench (WWB), you can run unit tests from there. For this you first need to add FeynCalc as a project to WWB.

* Open WWB and go to `File` -> `New` -> `Project ...`
* In the Wizard select `Wolfram` -> `Application Project` and click `Next`
* Enter `FeynCalc` as `Project Name` and uncheck `Use default location`. Instead, click on `Browse...` and specify the location to the `FC-github` directory. Finally, click `Finish` 
* Now, in the `Package Explorer` you can open the `FeynCalc` project and go to the `Tests` directory
* Click on `MUnitTestSuite.mt` with the right mouse button and select `Run as` -> `1 Wolfram Language Test`
* If WWB is configured correctly, the `Wolfram Unit Tester` tab will appear, showing you the results of the tests.
* If the tests are not running, this might be because WWB cannot find Mathematica kernel. Go to `Window` -> `Preferences` -> `Wolfram` and check that `Configured installations` points to the location where you have Mathematica installed.
* Notice that WWB 2.x doesn't work with Mathematica 10.x and above, so you need to make sure that it will use the kernel of Mathematica 9.x or older. WWB 3.x (at least the current beta version) on the contrary requires the kernel of version 10.x and will not run unit tests with the 9.x kernel.

### With Mathematica 10

Mathematica 10.x has the MUnit package officially included so that you can run MUnit tests even if you don't have Wolfram Workbench

* Load MUnit package via ``<< MUnit` ``

* Assign the full path to the `FC-github` directory to the variable
  `FCdir`, e.g. (for Linux) via `FCdir = "/home/vs/Downloads/FCgithub"` 
  
* Generate the list of test files with

```

testfiles = 
  ToFileName[{FCgithub}, #] & /@ (Map[
     FileNameJoin[{#[[Length[#] - 2]], #[[Length[#] - 
           1]], #[[Length[#]]]}] &, 
     FileNameSplit /@ 
      FileNames["*.mt", FileNameJoin[{FCgithub, "Tests", "*"}]]]);


```

* Run the tests using 

```
TestRun[#, Loggers -> {VerbosePrintLogger[], NotebookLogger[]}] & /@ testfiles
``` 

* You can also run separate test files in the same manner

* Note that some tests (especially those involving typesetting) might not run correctly in the Mathematica front end. For such cases it is really better to use Wolfram Workbench.

# Modifying the source code

In general, it is not a very good idea to modify the source code of FeynCalc directly, since this may give you a lot of troubles when updating to a newer version. Also, there is a fair chance to break existing functionality which might lead to erroneous results. However, for some deep modifications this might be sometimes necessary. 

Still, if you think that the feature that you want to implement could be useful also for other people, it won't harm to publish your request on the mailing list. 


* The source code of FeynCalc is located in the `$FeynCalcDirectory` directory. The package is loaded via the `FeynCalc.m` file.
* In `FeynCalc.m` there is a code snippet that starts with `boostrappingList = ...`. This is where different parts of the FeynCalc package are loaded. Those parts are contained in different directories inside `$FeynCalcDirectory` (e.g. `Shared`, `NonCommAlgebra`, `Lorentz`) depending on their purpose. Every .m file from those directories is loaded into Mathematica.

# Add-ons

The upcoming FeynCalc 9.0 (which is still in development, but is stable enough to be used already now) features a new add-on system. The purpose of add-ons is to extend FeynCalc with new features without the need to modify FeynCalc itself.

The add-ons are placed in the directory `AddOns` inside 
`$FeynCalcDirectory`. They are loaded in the same fashion
as regular FeynCalc objects and functions and live in the context ``FeynCalc`NameOfTheAddon` ``.

A toy add-on [FVProjection](https://github.com/FeynCalc/feyncalc/tree/master/FeynCalc/AddOns/FVProjection) that represents a minimal working example is shipped together with FeynCalc. You can use its source code as a template for writing your own addons. The general structure of the main .m file (e.g. `MyAddon.m`) for an add-on looks like

```

Foo::usage=
"Description of Foo";

Bar::usage=
"Description of Bar";

$MyAddonVersion::usage=
"$MyAddonVersion is the string that represents the version of MyAddon";

$MyAddonDirectory::usage=
"$MyAddonDirectory is the string that represents the full path to the MyAddon directory";

Begin["`Package`"]
End[]

$MyAddonVersion="1.0.0";

$MyAddonDirectory =
ToFileName[{$FeynCalcDirectory, "AddOns", "MyAddon"}];

Begin["`MyAddon`Private`"];

Foo[x_,y_]:= Pair[Momentum[x],Momentum[y]];
Bar[x_,y_]:= DiracGamma[LorentzIndex[x]].DiracGamma[Momentum[y]];

(* Print startup message *)
If[ Global`$FeynCalcStartupMessages =!= False,
	Print[Style["MyAddon ", "Text", Bold], Style[$MyAddonVersion <> " loaded.", "Text"]]
];


End[]

```

# Packages that use FeynCalc

Writing packages that depend on FeynCalc 8.x or older is a tricky business, because of the mess with different contexts that are present in the code. In particular, one has to specify the full context for each FeynCalc object used in the package.

Starting with FeynCalc 9.0, all those issues have been resolved so that one can easily write something like

```
BeginPackage["FeynHelpers`",{"FeynCalc`"}]

MySP::usage=
"Description of MySP";

Begin["`Private`"];

MySP[a_,b_]:= FCI[SP[a,b]];

End[]
EndPackage[]

```

# Package or add-on?

The decision, whether you want to write an add-on or a separate package that requires FeynCalc should be made depending on your working style.
* If you use FeynCalc as your primary tool for doing computations, an add-on would be the best way to add things that you're missing. 
* If for you FeynCalc is only a part of a bigger framework, then a package that combines different tools (including FeynCalc) would probably be a better idea. 








