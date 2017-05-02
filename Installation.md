## Installing Ledger

The simplest way to install Ledger 3 is probably through [Homebrew](http://mxcl.github.com/homebrew/):

    brew install ledger --HEAD

The `--HEAD` option is required to install version 3.x.

## Getting TextMate

TextMate 2 is an open-source text-editor for OS X. Pre-built binaries for OS X Lion or later can be obtained at https://github.com/textmate/textmate/downloads.

## Installing the Ledger bundle

Open the Terminal and type:

    cd ~/Library/Application\ Support/
    mkdir -p Avian/Bundles
    cd Avian/Bundles
    git clone git@github.com:lifepillar/Ledger.tmbundle.git

Re-open TextMate. To make sure that the `ledger`executable can be found, go to TextMate > Preferences > Variables and add `/usr/local/bin` to the PATH variable.

## (Optional) Installing R and ggplot2

The Ledger bundle provides integration with the powerful statistical software [R](http://www.r-project.org). To install R, you may download a pre-built package from the R web site, or use [Homebrew](http://mxcl.github.com/homebrew/) or [MacPorts](http://www.macports.org). To install R with Homebrew:

    brew install R

To install R with MacPorts:

    sudo port install R

After R is installed, open a session with:

    r --vanilla

and install the [ggplot2](http://ggplot2.org) library by typing

    install.packages("ggplot2")

Then you may quit R:

    q()

The `r` executable must be accessible by TextMate. You may need to properly set the PATH environment variable in TextMate > Preferences > Variables.