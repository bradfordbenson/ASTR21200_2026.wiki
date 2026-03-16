# Unix, Linux, Mac OS X

Most astronomical software is run on some variant of Unix. On a Mac, you can access the underlying "X" system through the Terminal (under Utilities) or X11 (or [XQuartz](https://www.xquartz.org/)). Any Unix/Linux system comes with powerful command line tools. A cheat-sheet for the most common Unix commands can be found [here](https://files.fosswire.com/2007/08/fwunixref.pdf).

### bash

The bash shell (your default command line environment on many systems) is in itself a pretty powerful programming language. A description is found here:
http://www.tldp.org/LDP/abs/html/ .
Instructions for how to set up bash on the computers in the Lab, and useful examples for the class, are found [here](https://github.com/anjavdl/PHY517_AST443/wiki/Bash-set-up,-scripts,-and-loops).

# Programming

### python

Python is becoming ubiquitous in astronomy (and many other fields!). Many astro packages have been written for, or ported to, python. The easiest way to install python is via the anaconda platform:
https://www.continuum.io/downloads
The python package [astropy](https://www.astropy.org/) contains many functions useful for astronomy, including working with astronomical images in fits format, and is included in anaconda by default. If you are using a different platform, make sure to install astropy.
A helpful feature of python is that a lot of documentation is available on the web.

### github

github is a platform for code repositories, which makes it easy for multiple people to work on one piece of software, while keeping track of changes and version. In addition, it comes with wiki pages for documentation, and "issues" for discussion threads. Code can be accessed via command-line, in the browser, or apps.
https://github.com/
Here is a starter tutorial video:
https://www.youtube.com/watch?v=2g9lsbJBPEs
along with a "Getting Started" repository:
https://github.com/drphilmarshall/GettingStarted

# Astronomy Software

### ds9

Versatile tool for viewing fits files (images).
http://ds9.si.edu/site/Home.html

### Source Extractor

Source Extractor is used to extract object catalogs from astronomical images.
http://www.astromatic.net/software/sextractor
http://astroa.physics.metu.edu.tr/MANUALS/sextractor/Guide2source_extractor.pdf
The website http://www.astromatic.net/ also hosts many other useful astronomy software packages.

### topcat

Helpful for interactive viewing of large catalogs, including in fits or VOTable format. Can interface with ds9 via the samp protocol.
http://www.star.bris.ac.uk/~mbt/topcat/

### IRAF

Iraf used to be THE software package for astronomy. It has lots of features, but is quite cumbersome to work with.
http://iraf.noao.edu/
Most (all?) iraf packages have been ported to python via pyraf. Pyraf has now also been deprecated.

### HEASoft and FTOOLS

NASA's High Energy Astrophysics Science Archive Research Center ([HEASARC](https://heasarc.gsfc.nasa.gov/)) maintains many tools and packages for working with FITS files. We will work with the [FTOOLS](https://heasarc.gsfc.nasa.gov/lheasoft/ftools/) suite, and in particular the [ftpixcalc](https://heasarc.gsfc.nasa.gov/lheasoft/ftools/headas/ftpixcalc.html)ftpixcalc task.

### IDL

IDL used to be the other standard software package in astronomy. Quite powerful, but also quite expensive. http://www.idlcoyote.com/
The Math SINC site has IDL licenses that can be used for this lab.

# Useful Web-based Astronomy Tools

### astrometry.net

Input an image of the sky, and astrometry.net will tell you exactly what part of the sky it is showing. If given an input FITS image, it will return a FITS image with the correct astrometric header, so that pixel coordinates are mapped to (R.A., Dec.) coordinates. astrometry.net can also be installed locally on your computer.
http://astrometry.net/

### StarAlt

Web tool to help plan observations.
http://catserver.ing.iac.es/staralt/index.php