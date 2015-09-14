# Introduction

Bacter is a [BEAST 2](http://www.beast2.org/) package dedicated to performing
inference of bacterial sequence data.  In general, it allows for joint
inference of the Ancestral Recombination Graph (ARG), recombination rates,
tract lengths, substitution rate and population dynamics.  Exactly what may be
inferred from a given data set depends heavily on the size of the data set, and
the rates of recombination and mutation for the population under study, and the
sampling procedure.

# Software requirements

In order to use Bacter and complete this tutorial the following software must
be installed:

* BEAST 2 version 2.3 or later. [http://www.beast2.org/](http://www.beast2.org/)
* Tracer version 1.6 or later. [http://tree.bio.ed.ac.uk/software/tracer/](http://tree.bio.ed.ac.uk/software/tracer/)
* A recent version of [Mozilla Firefox](http://www.mozilla.org/firefox) or [Google Chrome](http://www.google.com/chrome).

# Installation

Bacter is easily installed via the BEAUti package manager.  To do this, run
BEAUti and select "Manage Packages" from the File menu:

[[images/beauti.png]]

Then, ensure the "bacter" package is highlighted before pressing the
"Install/Upgrade" button:

[[images/package_manager.png]]

That's it!  Bacter is now installed.  It is a good idea to restart BEAUti at
this point.

# Setting up an analysis

Once BEAUti is open, the first thing that must be done is to switch to the
Bacter template.  To do this, open the file menu and from the Template submenu
select "Bacter".

[[images/template.png]]

Once the appropriate template is set, we can load our sequence data.  In this tutorial
we will be performing an inference based on simulated data that is distributed with
Bacter.  To load this data, first change BEAUti's working directory to that of the
installed bacter package by selecting File->Set working dir->bacter.  (This step is
**only** useful when loading data/XMLs distributed with packages.)

[[images/setwd.png]]

Then, select File->Add Alignment, navigate to the `examples/` subdirectory and
select the file `simulated_data.fasta`.
