**This instruction to install PSOPT is tested on a fresh installation of Xubuntu 16.04.1 64-bits in VirtualBox.**

***

## PSOPT Library

The PSOPT library source codes are obtained from https://github.com/PSOPT/psopt (commit: [88f9c](https://github.com/PSOPT/psopt/commit/88f9c2f9f91538ea6bb355b485e93bbdee7ffbcd))

***

## Motivation

The installation instructions are based on the installation script provided in the [PSOPT](https://github.com/PSOPT/psopt) repository. The aim of this instruction set is to contain the installed dependencies under the same directory.

***

## [Xubuntu](https://xubuntu.org/)

Xubuntu 16.04.1 amd64 ISO file can be downloaded from [here](http://www.mirrorservice.org/sites/cdimage.ubuntu.com/cdimage/xubuntu/releases/16.04/release/xubuntu-16.04.1-desktop-amd64.iso)

***

## Instructions

1. Install dependencies

  ``` bash
  sudo apt -y install g++ gfortran

  f2c libf2c2-dev libf2c2 libblas-dev libopenblas-base libopenblas-dev libblas3 libatlas-base-dev liblapack-dev liblapack3
  ```

  *This list is shorter than the original list as I have removed the installation of the package that will be installed regardless by installing the `&#42;-dev` package*

1. Go to the directory where you want to use as the root of this installation. For example, it's `$HOME/psopt_root` for me. From this point onward, this directory will be referred to as `/path/to/instlroot`

1. Clone or download and unzip `PSOPT`

  ``` bash
  wget https://github.com/PSOPT/psopt/archive/master.zip
  unzip master.zip psopt
  mv psopt-master psopt
  rm master.zip
  ```
  or
  ``` bash
  git clone https://github.com/PSOPT/psopt.git
  ```

1. `cd psopt`

1.
