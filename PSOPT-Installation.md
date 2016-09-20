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
  sudo apt -y install g++ gfortran f2c libf2c2-dev libblas-dev libopenblas-dev libatlas-base-dev liblapack-dev
  ```

  *This list is shorter than the original list as I have removed the installation of the package that will be installed regardless by installing the &#42;-dev package*

1. `cd` into the directory where you want to use as the root of this installation. For example, it's `$HOME/psopt_root` for me. From this point onward, this directory will be denoted as `/path/to/instlroot`

1. Install `Ipopt`

  1. Download, extract and remove `Ipopt-3.12.6.tgz` (latest at writing of this wiki)
    ``` bash
    wget http://www.coin-or.org/download/source/Ipopt/Ipopt-3.12.6.tgz &&
    tar xvf Ipopt-3.12.6.tgz &&
    rm Ipopt-3.12.6.tgz
    ```

  1. Download third party libraries
    ``` bash
    cd Ipopt-3.12.6/ThirdParty/Metis &&
    ./get.Metis &&
    cd ../Mumps &&
    ./get.Mumps &&
    cd ../../
    ```

  1. Configure `Ipopt` (Noted that the current working directory is `/path/to/instlroot/Ipopt-3.12.6`)
    ``` bash
    ./configure --enable-static coin_skip_warn_cxxflags=yes --prefix=/path/to/instlroot/Ipopt
    ```

  1. Install
    ``` bash
    make && make install
    ```

  1. Link to system library (Noted that the target has to be in absolute path or broken links are created)
    ``` bash
    mv /path/to/instlroot/Ipopt/lib/pkgconfig /path/to/instlroot/Ipopt/pkgconfig &&
    sudo ln -s /path/to/instlroot/Ipopt/lib/* /usr/lib/ &&
    mv /path/to/instlroot/Ipopt/pkgconfig /path/to/instlroot/Ipopt/lib/pkgconfig &&
    sudo ln -s /path/to/instlroot/Ipopt/lib/pkgconfig/* /usr/lib/pkgconfig/ &&
    sudo ln -s /path/to/instlroot/Ipopt/include/* /usr/include/
    ```

  1. Change working directory back to `/path/to/instlroot`
    ``` bash
    cd ../
    ```

1. Install `ColPack`

  1. Download, extract and remove `ColPack-1.0.9.tar.gz`
    ``` bash
    wget http://cscapes.cs.purdue.edu/download/ColPack/ColPack-1.0.9.tar.gz &&
    tar xvf ColPack-1.0.9.tar.gz &&
    rm ColPack-1.0.9.tar.gz
    ```

  1. Configure `ColPack`
    ``` bash
    cd ColPack-1.0.9 &&
    ./configure --prefix=/path/to/instlroot/ColPack
    ```

  1. Install
    ``` bash
    make && make install
    ```

  1. Link to system library (Noted that the target has to be in absolute path or broken links are created)
    ``` bash
    sudo ln -s /path/to/instlroot/ColPack/lib/* /usr/lib/ &&
    sudo ln -s /path/to/instlroot/ColPack/include/* /usr/include/
    ```

  1. Change working directory back to `/path/to/instlroot`
    ``` bash
    cd ../
    ```

1. Install `ADOL-C`

  1. Download, extract and remove `ADOL-C-2.6.2.tgz` (latest at writing of this wiki)
    ``` bash
    wget http://www.coin-or.org/download/source/ADOL-C/ADOL-C-2.6.2.tgz &&
    tar xvf ADOL-C-2.6.2.tgz &&
    rm ADOL-C-2.6.2.tgz
    ```

  1. Configure `ADOL-C`
    ``` bash
    cd ADOL-C-2.6.2 &&
    ./configure --enable-sparse --prefix=/path/to/instlroot/adolc
    ```

  1. Install
    ``` bash
    make && make install
    ```

  1. Link to system library (Noted that the target has to be in absolute path or broken links are created)
    ``` bash
    sudo ln -s /path/to/instlroot/adolc/lib64/*.a /usr/lib/ &&
    sudo ln -s /path/to/instlroot/adolc/lib64/pkgconfig/* /usr/lib/pkgconfig/ &&
    sudo ln -s /path/to/instlroot/adolc/include/* /usr/include/
    ```

  1. Change working directory back to `/path/to/instlroot`
    ``` bash
    cd ../
    ```

1. Install `PDFlib-Lite` ** untested **

  1. Download, extract and remove `PDFlib-Lite-7.0.5p3.tar.gz` (latest at writing of this wiki)
    ``` bash
    wget http://www.pdflib.com/binaries/PDFlib/705/PDFlib-Lite-7.0.5p3.tar.gz
    tar xvf PDFlib-Lite-7.0.5p3.tar.gz
    rm PDFlib-Lite-7.0.5p3.tar.gz
    ```

  1. Configure `PDFlib-Lite`
    ``` bash
    cd PDFlib-Lite-7.0.5p3 &&
    ./configure --prefix=/path/to/instlroot/PDFlib-Lite
    ```

  1. Install
    ``` bash
    make && make install
    ```

  1. Link to system library (Noted that the target has to be in absolute path or broken links are created)
    ** Check folders **
    ``` bash
    sudo ln -s /path/to/instlroot/PDFlib-Lite/lib64/*.a /usr/lib/ &&
    sudo ln -s /path/to/instlroot/PDFlib-Lite/lib64/pkgconfig/* /usr/lib/pkgconfig/ &&
    sudo ln -s /path/to/instlroot/PDFlib-Lite/include/* /usr/include/
    ```

  1. Change working directory back to `/path/to/instlroot`
    ``` bash
    cd ../
    ```

1. Install `gnuplot` ** not tested **

  1. Download, extract and remove `gnuplot.tar.gz` (not latest but due to compatibility with `PSOPT` codes)
    ``` bash
    wget http://sourceforge.net/projects/gnuplot/files/gnuplot/4.2.2/gnuplot-4.2.2.tar.gz/download
    mv download gnuplot.tar.gz
    tar xvf gnuplot.tar.gz
    rm gnuplot.tar.gz
    ```

  1. Install dependencies
    ``` bash
    sudo apt install libx11-dev libxt-dev libgd2-xpm-dev libreadline6-dev
    ```

  1. Configure `gnuplot-4.2.2`
    ``` bash
    cd gnuplot-4.2.2
    ./configure -with-readline=gnu -without-tutorial --prefix=/path/to/instlroot/gnuplot
    ```

  1. Install
    ``` bash
    make && make install
    ```

  1. Link to system library (Noted that the target has to be in absolute path or broken links are created)
    ** Check folders **
    ``` bash
    sudo ln -s /path/to/instlroot/gnuplot/lib/*.a /usr/lib/ &&
    sudo ln -s /path/to/instlroot/gnuplot/lib/pkgconfig/* /usr/lib/pkgconfig/ &&
    sudo ln -s /path/to/instlroot/gnuplot/include/* /usr/include/
    ```

  1. Change working directory back to `/path/to/instlroot`
    ``` bash
    cd ../
    ```

1. Install `SuiteSparse`

  1. Download and extract `SuiteSparse-4.5.3` (latest at writing of this wiki)
    ``` bash
    wget http://faculty.cse.tamu.edu/davis/SuiteSparse/SuiteSparse-4.5.3.tar.gz &&
    tar xvf SuiteSparse-4.5.3.tar.gz &&
    rm SuiteSparse-4.5.3.tar.gz
    ```

  1. Install
    ``` bash
    cd SuiteSparse-4.5.3
    make && make all
    ```

  1. Link to system library (Noted that the target has to be in absolute path or broken links are created)

  1. Change working directory back to `/path/to/instlroot`
    ``` bash
    cd ../
    ```

1. Install `lusol`

  1. Clone or download and unzip `lusol` (latest at writing of this wiki)
    ``` bash
    wget https://github.com/nwh/lusol/archive/master.zip &&
    unzip master.zip &&
    mv lusol-master lusol &&
    rm master.zip
    ```
    or
    ``` bash
    git clone https://github.com/nwh/lusol
    ```

  1. Install
    ``` bash
    cd lusol
    make && make all
    ```

  1. Link to system library (Noted that the target has to be in absolute path or broken links are created)

  1. Change working directory back to `/path/to/instlroot`
    ``` bash
    cd ../
    ```

1. Update shared library cache ** not tested **
  ``` bash
  sudo ldconfig
  ```

1. Install `PSOPT`

  1. Clone or download and unzip `PSOPT`

    ``` bash
    wget https://github.com/PSOPT/psopt/archive/master.zip &&
    unzip master.zip &&
    mv psopt-master psopt
    rm master.zip
    ```
    or
    ``` bash
    git clone https://github.com/PSOPT/psopt.git
    ```

  1. Change working directory to `psopt`
    ``` bash
    cd psopt
    ```

  1. Edit `Makefile` to set installation directory

    1. `psopt/Makefile`

        line `2`: `USERHOME = /path/to/instlroot`

        delete line `9` to `14`


  1. Install
    ``` bash
    make all
    ```
