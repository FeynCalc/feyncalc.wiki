## Current state

* As of now, the most recent stable version of FeynCalc is [FeynCalc 8.2](https://github.com/FeynCalc/feyncalc/archive/Release-8_2_0_0.zip). We are actively
    working on the next version of FeynCalc. You can follow the devloplment progress via the [repository history](https://github.com/FeynCalc/feyncalc/commits/master).

## Stable version

* To obtain the latest **stable** version of FeynCalc go to the [release](https://github.com/FeynCalc/feyncalc/releases) section
and download the most recent *Release_X_X_X_X.zip* file (currently it is [Release_8_2_0_0.zip](https://github.com/FeynCalc/feyncalc/archive/Release-8_2_0_0.zip) ).

* Copy the *feyncalc-Release-X_X_X_X* directory from the zip file in the directory to which *$UserAddOnsDirectory* is set (evaluate *$UserAddOnsDirectory* in Mathematica). Finally, rename *feyncalc-Release-X_X_X_X* to *HighEnergyPhysics*.

* Start Mathematica.
* Choose 'Rebuild Help Index' from the 'Help' menu.
* Type

    ```<<HighEnergyPhysics`FeynCalc` ```

    open the help browser and try out some of the examples.

## Development version

* To obtain the latest **development** version of FeynCalc use git to clone
the public FeynCalc repository

    `git clone https://github.com/FeynCalc/feyncalc.git`

* If you don't know how to use git, just klick on the **Download ZIP** button in the right sidebar of the [main page](https://github.com/FeynCalc/feyncalc).

* Copy the *FeynCalc* directory from the zip file to the *Applications* directory inside ```$UserBaseDirectory```  (evaluate ```FileNameJoin[{$UserBaseDirectory, "Applications"}]``` in Mathematica).
Finally, rename *FeynCalc* to *HighEnergyPhysics*.

* Please note that the development version may contain bugs and incomplete or untested features.

## Legacy

* Old FeynCalc versions are avaialbe [here](http://www.feyncalc.org/download/). Please note that the old versions will most
likely not work with the recent releases of Mathematica. **We do not offer any support for the old versions.**
