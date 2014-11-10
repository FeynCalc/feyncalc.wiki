## Stable version

### Automatic installation

* Run the following instruction in a Kernel or Notebook session of Mathematica

    ``` Import["http://www.feyncalc.org/install.m"] ```


### Manual installation

* Go to the [release](https://github.com/FeynCalc/feyncalc/releases) section
and download the most recent *Release_X_X_X_X.zip* file (currently it is [Release_8_2_0_0.zip](https://github.com/FeynCalc/feyncalc/archive/Release-8_2_0_0.zip) ).

* Copy the *feyncalc-Release-X_X_X_X* directory from the zip file to the *Applications* directory inside ```$UserBaseDirectory```  (evaluate ```FileNameJoin[{$UserBaseDirectory, "Applications"}]``` in Mathematica).
Finally, rename *feyncalc-Release-X_X_X_X* to *HighEnergyPhysics*.

## Development version

**Please note that despite thorough testing the development version may contain bugs and incomplete or untested features!**

### Automatic installation

* Run the following instruction in a Kernel or Notebook session of Mathematica

    ``` Import["http://users.ph.tum.de/ga57tah/feyncalc/FeynCalcInstallNightly.m"] ```

  The FeynCalc version behind this link gets updated automatically every day at 23 'o clock Central European
  Time (UTC+1).

### Manual installation

* Klick on the **Download ZIP** button in the right sidebar of the [main page](https://github.com/FeynCalc/feyncalc).

* Copy the *FeynCalc* directory from the zip file to the *Applications* directory inside ```$UserBaseDirectory```  (evaluate ```FileNameJoin[{$UserBaseDirectory, "Applications"}]``` in Mathematica).
Finally, rename *FeynCalc* to *HighEnergyPhysics*.

### Manual installation with Git on Linux

The following way of installing FeynCalc on Linux is the most useful one if you are working on the source code or just want to try out every new feature from the repository.

* Switch to the directory where Mathematica keeps its packages

    `cd ~/.Mathematica/Applications`

* Clone the repository

    `git clone https://github.com/FeynCalc/feyncalc.git`

* Create a symlink to _HighEnergyPhysics_

    `ln -s feyncalc/FeynCalc HighEnergyPhysics`

* Create another symlink to prevent PHI from failing to load because of the non-standard FeynCalc directory

    `cd feyncalc`

    `ln -s FeynCalc HighEnergyPhysics`

## Loading FeynCalc
* To load FeynCalc run

    ```<<HighEnergyPhysics`FeynCalc` ```

* If you want to use FeynCalc with FeynArts, you need to [patch FeynArts](https://github.com/FeynCalc/feyncalc/wiki/FeynArts) first.


## Legacy

* Old FeynCalc versions are avaialbe [here](http://www.feyncalc.org/download/). Please note that the old versions will most
likely not work with the recent releases of Mathematica. **We do not offer any support for the old versions.**
