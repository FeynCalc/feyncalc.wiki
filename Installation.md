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

## Stable version <a name="stable_version"/>

Stable version is the latest official release of FeynCalc. We don't have fixed development cycles so that the stable version is released just when it's ready. The code of the stable version is located in the [hotfix-stable](https://github.com/FeynCalc/feyncalc/tree/hotfix-stable) branch of our main repository. Since FeynCalc 9, all the bugs that are discovered in the latest stable version will be fixed in that branch. When you install FeynCalc using the automatic installer (see [Automatic installation](#st_automatic_installation)) you will automatically receive all the current fixes. Note that the stable branch will not contain any new features until the next stable release.

### Automatic installation <a name="st_automatic_installation"/>

* Run the following instruction in a Kernel or Notebook session of Mathematica

    ```Mathematica 
    Import["https://raw.githubusercontent.com/FeynCalc/feyncalc/master/install.m"]
    InstallFeynCalc[]
    ```

  If the above code fails with `URLFetch::invhttp: SSL connect error` (e.g. on Mathematica 9 under OS X), try

    ```Mathematica
    ImportString[URLFetch["https://raw.githubusercontent.com/FeynCalc/feyncalc/master/install.m"]]
    InstallFeynCalc[]
    ```
  Mathematica 10 and 11 on some Linux systems may fail with `FetchURL::conopen` due to conflicts with the more recent versions of `libcurl`. In such cases you can use the following [workaround](https://mathematica.stackexchange.com/questions/10717/import-file-from-ftp-site) with `JLink` (requires Java installed on your system)

    ```Mathematica
    Needs["JLink`"]
    InstallJava[]
    httpGet[url_String] := 
    JavaBlock@Module[{http, get},
    http = JavaNew["org.apache.commons.httpclient.HttpClient"];
    get = JavaNew["org.apache.commons.httpclient.methods.GetMethod",
      url]; http@executeMethod[get]; get@getResponseBodyAsString[]];
    ImportString[httpGet["https://raw.githubusercontent.com/FeynCalc/feyncalc/master/install.m"]]
    InstallFeynCalc[]
    ```

### Manual installation <a name="st_manual_installation"/>

* Sometimes firewalls or other network issues prevent automatic installer from running properly. In this case it is still possible to install FeynCalc offline, i.e. using files downloaded by hand and without internet access.
* To do so, you need to download the following 3 files:

  * https://github.com/FeynCalc/feyncalc/archive/hotfix-stable.zip
  * https://github.com/FeynCalc/feynarts-mirror/archive/master.zip
  * https://github.com/FeynCalc/feyncalc/raw/master/install.m

* Put these files to the same folder. In the following I assume that it is `"/home/vs/Downloads"` which will be of course different on your system. Then open Mathematica and run

    ```Mathematica
    (*Change myPath accordingly! *)
    myPath = "/home/vs/Downloads";
    $PathToFCArc = FileNameJoin[{myPath,"feyncalc-hotfix-stable.zip"}];
    $PathToFAArc = FileNameJoin[{myPath,"feynarts-mirror-master.zip"}];
    Get[FileNameJoin[{myPath,"install.m"}]]
    InstallFeynCalc[]
    ```

* This should install FeynCalc and patched FeynArts on your system even when no internet connection is available.

## Development version <a name="development_version"/>

Development version is the content of the master branch in the [Git repository](https://github.com/FeynCalc/feyncalc) of FeynCalc. It contains all the fixes and new features that were implemented since the last stable release. In the development process we use a growing number of [unit tests](https://github.com/FeynCalc/feyncalc/tree/master/Tests) to ensure that the changes in the code do not break existing behavior or introduce new bugs. **However, despite thorough testing the development version may still contain bugs and incomplete or untested features.**

**You can greatly help FeynCalc developers by testing the development version and reporting issues with it!**


### Automatic installation <a name="dev_automatic_installation"/>

* Run the following instruction in a Notebook session of Mathematica

    ```Mathematica 
    Import["https://raw.githubusercontent.com/FeynCalc/feyncalc/master/install.m"]
    InstallFeynCalc[InstallFeynCalcDevelopmentVersion -> True]
    ```

  The FeynCalc version behind this link is the latest development snapshot from the official repository. 

  If the above code fails with `URLFetch::invhttp: SSL connect error` (e.g. on Mathematica 9 under OS X), try

    ```Mathematica 
    ImportString[URLFetch["https://raw.githubusercontent.com/FeynCalc/feyncalc/master/install.m"]]
    InstallFeynCalc[InstallFeynCalcDevelopmentVersion -> True]
    ```
  Mathematica 10 and 11 on some Linux systems may fail with `FetchURL::conopen` due to conflicts with the more recent versions of `libcurl`. In such cases you can use the following [workaround](https://mathematica.stackexchange.com/questions/10717/import-file-from-ftp-site) with `JLink` (requires Java installed on your system)

    ```Mathematica
    Needs["JLink`"]
    InstallJava[]
    httpGet[url_String] := 
    JavaBlock@Module[{http, get},
    http = JavaNew["org.apache.commons.httpclient.HttpClient"];
    get = JavaNew["org.apache.commons.httpclient.methods.GetMethod",
      url]; http@executeMethod[get]; get@getResponseBodyAsString[]];
    ImportString[httpGet["https://raw.githubusercontent.com/FeynCalc/feyncalc/master/install.m"]]
    InstallFeynCalc[InstallFeynCalcDevelopmentVersion -> True]
    ```

### Manual installation <a name="dev_manual_installation"/>
* Manual installation is meant only for very special purposes. As an ordinary user, you should always go with the automatic installation.
* Download [this](https://github.com/FeynCalc/feyncalc/archive/master.zip) zip file.

* Copy the *FeynCalc* directory from *feyncalc-master* in the zip file to the *Applications* directory inside ```$UserBaseDirectory```  (evaluate ```FileNameJoin[{$UserBaseDirectory, "Applications"}]``` in Mathematica).
* Inside *FeynCalc* directory, rename the *DocOutput* directory to *Documentation*
* To use the documentation with Mathematica 8 and 9, you need to disable the warning that appears when you open notebooks that were created with a newer version of Mathematica. This can be done with

  ```Mathematica
  SetOptions[$FrontEnd, MessageOptions -> {"InsufficientVersionWarning" -> False}]
  ```


### Manual installation with Git on Linux <a name="dev_manual_installation_with_git_on_linux"/>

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


## Loading FeynCalc <a name="loading_feyncalc"/>
* To load FeynCalc 9 or newer run

    ```Mathematica
    <<FeynCalc`
    ```


## Old versions <a name="old_versions"/>

* Old FeynCalc versions are avaialbe on the [Releases](https://github.com/FeynCalc/feyncalc/releases) page. Please note that the old versions most likely will not work with the recent releases of Mathematica. **We do not offer any support for the old versions.**
