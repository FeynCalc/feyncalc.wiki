## Table of Contents
* [Stable Version](#stable_version)
  * [Automatic installation](#st_automatic_installation)
  * [Manual installation](#st_manual_installation)
* [Development Version](#development_version)
  * [Automatic installation](#dev_automatic_installation)
  * [Manual installation](#dev_manual_installation)
  * [Manual installation with Git on Linux](#dev_manual_installation_with_git_on_linux)
* [Loading FeynCalc Version](#loading_feyncalc)
* [Old versions](#old_versions)

***

<a name="stable_version"/>
## Stable version

Stable version is the latest official release of FeynCalc. We don't have fixed development cycles so that the stable version is released just when it's ready. The code of the stable version is located in the [hotfix-stable](https://github.com/FeynCalc/feyncalc/tree/hotfix-stable) branch of our main repository. Since FeynCalc 9, all the bugs that are discovered in the latest stable version will be fixed in that branch. When you install FeynCalc using the automatic installer (see [Automatic installation](#st_automatic_installation)) you will automatically receive all the current fixes. Note that the stable branch will not contain any new features until the next stable release.

<a name="st_automatic_installation"/>
### Automatic installation

* Run the following instruction in a Kernel or Notebook session of Mathematica

    ``` 
    Import["https://raw.githubusercontent.com/FeynCalc/feyncalc/master/install.m"]
    InstallFeynCalc[]
    ```

  If the above code fails with `URLFetch::invhttp: SSL connect error` (e.g. on Mathematica 9 under OS X), try

    ``` 
    ImportString[URLFetch["https://raw.githubusercontent.com/FeynCalc/feyncalc/master/install.m"]]
    InstallFeynCalc[]
    ```

<a name="st_manual_installation"/>
### Manual installation

* Manual installation is meant only for very special purposes. As an ordinary user, you should always go with the automatic installation.
* Warning! The zip file on the releases page doesn't include bug fixes for bugs that were discovered after the release. It is therefore highly recommended to use the automatic installer to ensure that you benefit from the latest patches. Of course, if you know how to use git, you can also checkout the [hotfix-stable](https://github.com/FeynCalc/feyncalc/tree/hotfix-stable) branch of the repository yourself. The instruction for doing this is almost the same 
as in [Manual installation with Git on Linux](#dev_manual_installation_with_git_on_linux).

* Go to the [release](https://github.com/FeynCalc/feyncalc/releases) section
and download the most recent *Release_X_X_X_X.zip* file.


* Copy the *FeynCalc* directory from *feyncalc-Release-x_x_x_x* in the zip file to the *Applications* directory inside ```$UserBaseDirectory```  (evaluate ```FileNameJoin[{$UserBaseDirectory, "Applications"}]``` in Mathematica).
* Inside *FeynCalc* directory, rename the *DocOutput* directory to *Documentation*
* To use the documentation with Mathematica 8 and 9, you need to disable the warning that appears when you open notebooks that were created with a newer version of Mathematica. This can be done with

  ```
  SetOptions[$FrontEnd, MessageOptions -> {"InsufficientVersionWarning" -> False}]
  ```


<a name="development_version"/>
## Development version

Development version is the content of the master branch in the [Git repository](https://github.com/FeynCalc/feyncalc) of FeynCalc. It contains all the fixes and new features that were implemented since the last stable release. In the development process we use a growing number of [unit tests](https://github.com/FeynCalc/feyncalc/tree/master/Tests) to ensure that the changes in the code do not break existing behavior or introduce new bugs. **However, despite thorough testing the development version may still contain bugs and incomplete or untested features.**

**You can greatly help FeynCalc developers by testing the development version and reporting issues with it!**


<a name="dev_automatic_installation"/>
### Automatic installation

* Run the following instruction in a Notebook session of Mathematica

    ``` 
    Import["https://raw.githubusercontent.com/FeynCalc/feyncalc/master/install.m"]
    InstallFeynCalc[InstallFeynCalcDevelopmentVersion -> True]
    ```

  The FeynCalc version behind this link is the latest development snapshot from the official repository. 

  If the above code fails with `URLFetch::invhttp: SSL connect error` (e.g. on Mathematica 9 under OS X), try

    ``` 
    ImportString[URLFetch["https://raw.githubusercontent.com/FeynCalc/feyncalc/master/install.m"]]
    InstallFeynCalc[InstallFeynCalcDevelopmentVersion -> True]
    ```

<a name="dev_manual_installation"/>
### Manual installation
* Manual installation is meant only for very special purposes. As an ordinary user, you should always go with the automatic installation.
* Download [this](https://github.com/FeynCalc/feyncalc/archive/master.zip) zip file.

* Copy the *FeynCalc* directory from *feyncalc-master* in the zip file to the *Applications* directory inside ```$UserBaseDirectory```  (evaluate ```FileNameJoin[{$UserBaseDirectory, "Applications"}]``` in Mathematica).
* Inside *FeynCalc* directory, rename the *DocOutput* directory to *Documentation*
* To use the documentation with Mathematica 8 and 9, you need to disable the warning that appears when you open notebooks that were created with a newer version of Mathematica. This can be done with

  ```
  SetOptions[$FrontEnd, MessageOptions -> {"InsufficientVersionWarning" -> False}]
  ```

<a name="dev_manual_installation_with_git_on_linux"/>
### Manual installation with Git on Linux

The following way of installing FeynCalc on Linux is the most useful one if you are working on the source code or just want to try out every new feature from the repository.

* Switch to the directory where Mathematica keeps its packages

    `cd ~/.Mathematica/Applications`

* Clone the repository

    `git clone https://github.com/FeynCalc/feyncalc.git`

* Create a symlink to _FeynCalc_

    `ln -s feyncalc/FeynCalc FeynCalc`

* Activate the documentation

    `./feyncalc/use_documentation.sh`

* As long as you don't edit the source code yourself, you should always be able to update to the latest revision via
    ``` 
    cd ~/.Mathematica/Applications/FeynCalc
    git pull origin master
    ```

<a name="loading_feyncalc"/>
## Loading FeynCalc
* To load FeynCalc 9 or newer run

    ```
    <<FeynCalc`
    ```

<a name="old_versions"/>
## Old versions

* Old FeynCalc versions are avaialbe on the [Releases](https://github.com/FeynCalc/feyncalc/releases) page. Please note that the old versions most likely will not work with the recent releases of Mathematica. **We do not offer any support for the old versions.**
