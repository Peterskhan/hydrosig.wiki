To start using Hydrosig, you first need to get the source code of the library. You can download the sources either by using Github, Git Bash, or the direct links below. After you have the sources, you need to proceed to the installation phase, which is also discussed below.

## Using Github
To download the source code with Github, navigate to the [main page](https://github.com/Peterskhan/hydrosig). At the upper right hand corner, click the green _"Clone or download"_ button to bring down the menu. You have the options to clone the repository or download the contents in a compressed (.zip) file. If you want to clone to your Github Desktop client, click the _"Open in Github Desktop"_ button. If you want to download only the compressed files, click the _"Download ZIP"_ button.

## Using Git Bash
If you prefer using Git Bash, you can clone the repository to your computer using it's terminal. Firstly, open up the bash prompt, navigate to the directory where you want to clone Hydrosig and create an empty repository by using _git init_. Then you can simply clone the repository with _git clone_. If you do everything right, the prompt should look something like this:
```
Gyulai Péter@peter-PC MINGW64 /d/test
$ git init
Initialized empty Git repository in D:/test/.git/

Gyulai Péter@peter-PC MINGW64 /d/test (master)
$ git clone https://github.com/Peterskhan/hydrosig.git
Cloning into 'hydrosig'...
remote: Counting objects: 188, done.
remote: Compressing objects: 100% (84/84), done.
remote: Total 188 (delta 57), reused 0 (delta 0), pack-reused 103
Receiving objects: 100% (188/188), 110.41 KiB | 205.00 KiB/s, done.
Resolving deltas: 100% (125/125), done.
Checking connectivity... done.
```

## Direct links
You can download the branch containing latest release, or the branch that is under active development phase, in a ZIP archive format using the direct links below:

_(Note that at this point, only the master branch exists, release branch will be created when I get more familiar with git branches. The release link currently does not work, but the development branch also contains the stable code intended to be released)_
- [Download the latest release](https://github.com/Peterskhan/hydrosig/archive/release.zip)
- [Download the developement branch](https://github.com/Peterskhan/hydrosig/archive/master.zip)

## Installation
Installing Hydrosig is a very easy process, all you need to do, is to include _hydrosig.h_ into your application. Altough it is not absolutely necessary, you can move or copy the downloaded files next to your application's sources, to keep everything organized. Assuming that Hydrosig files are located in the "/deps" directory, next to your application's sources, you can simply type in the following to use the library:
```c++
#include "deps/hydrosig.h"
```
Otherwise, you have to specify either the full or the relative path to Hydrosig files for your compiler.
