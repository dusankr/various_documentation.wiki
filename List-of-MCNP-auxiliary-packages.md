[Return to the main page](home)

# Table of content


# TODO list
- [x] add a list of interesting packages
- [x] add new packages by GitHub/GitLab research
- [ ] write basic description, how to install/use them (tricky parts like HDF5 install/compilation)
- [ ] our packages...

# List of the MCNP packages

1. MCNPtools
    - MCNPTools is a C++ software library that is bound to Python via the Simplified Wrapper and Interface Generator (SWIG) library. Thus, it can be incorporated into C++ and/or Python applications, and bindings to other languages can also be created using a common approach. In addition, MCNPTools includes several utility programs to perform common tasks when interacting with the MCNP® code.
    - [GitHub link](https://github.com/sellitforcache/MCNPtools)

2. Numjuggler
    - [GitHub link](https://github.com/inr-kit/numjuggler)
    - command line tool to rename cells, surfaces, materials and universes in MCNP input files. [See docs](https://numjuggler.readthedocs.io)
    - more details in [Numjuggler chapter](#numjuggler-commands-description)

3. MatMCNP
    - [GitHub link](https://github.com/sandialabs/MatMCNP)
    - A utility code for generating material cards for MCNP
    - created by Sandia Labs

4. PyNE
    - PyNE is a suite of tools to aid in computational nuclear science & engineering. PyNE seeks to provide native implementations of common nuclear algorithms, as well as Python bindings and I/O support for other industry standard nuclear codes.
    - not only for MCNP, supports different codes like Fluka, Serpent, NJOY, ALARA, ORIGEN, PARTISN
    - different data formats: ACE, ENDF, ENDFS, CCCC, Binary, PTrack to HDF5, Reaction Data, Nuclear Data Generation
    - in MCNP work with mesh tally, cross-section module (plotting, point-wise to a group, interpolation, access to ENDF), work with materials
    - Official webpage of the [Nuclear Engineering Toolkit](https://pyne.io/pyapi/index.html)
    - [GitHub link](https://github.com/pyne/pyne)
    - [List of modules](http://pyne.io/py-modindex.html)
    - [Readme](https://github.com/pyne/pyne#pyne-the-nuclear-engineering-toolkit)
    - [Installation](http://pyne.io/install/index.html)
    - supported platforms:
        - Ubuntu (built and tested 18.04, 20.04), MacOS
        - Python 3.6, 3.7, and 3.8
        - WLS in WindowsOS

5. MC-tools
    - [GitHub link](https://github.com/kbat/mc-tools)
    - Some Monte Carlo tools for MCNP, MCNPX, PHITS and FLUKA

6. NJOY 2016 & 2021
    - [GitHub link v2016](https://github.com/njoy/NJOY2016)
    - [GitHub link v2021](https://github.com/njoy/NJOY2021)

7. CombLayer
    - MCNP(X) project builder using C++ 
    - The object of this program is to produce highly parametric space-filling geometry models described by quadratic surfaces. The models are primarily used to build MCNPX models for nuclear simulation, but it can be quickly adapted for any other such geometry-type problem.  
    - The program has its own internal tracking system, which allows simple validation, variance reduction to be done, and property checking. The current built has models that cover the ISIS neutron facility, the ESS, and others.
    - Contributions, comments and bug issues welcome. Please see the documents section for an introduction to the program philosophy and usage.
    - [GitHub link](https://github.com/SAnsell/CombLayer)

8. DCHAIN Tools
    - Python module for parsing and post-processing output from the DCHAIN-PHITS code
    - [GitHub link](https://github.com/Lindt8/DCHAIN-Tools)

9. MCNPX_visualizer
    - [GitHub link](https://github.com/svanmaer/MCNPX_visualizer)
    - A visualizer based on POVRAY to create visualizations of MCNPX input files without the need for MCNPX (created by Nick Michiels.)

<!--
MCNP-data-reduction-tool (MCNPydE)
    - [GitHub link](https://github.com/megatharun/MCNP-data-reduction-tool)
    - [SourceForge link](https://sourceforge.net/projects/mcnpyde/)
    - MCNPydE is a Python library for extracting data from the MCNP output file. It requires Python, Matplotlib
and Numpy. It is a data reduction tool for MCNP output for ease of results analysis and viewing.

# Other useful SW
- [Frendy](https://www.oecd-nea.org/jcms/pl_77651/an-introduction-to-nuclear-data-processing-with-frendy)
-->

## Numjuggler commands description
- developed by INR-KIT to deal with big MCNP geometries (e.g. ITER reactor)
- tested on Linux with Python 2.7 and 3.7 (tested on macOS and Windows by Dusan Kral)
- possible to install in "conda environment" with proper libraries (tested by Dusan Kral)
- necessary packages "six" and "pathlib2" (possible to install from Conda repositories)
- known bugs and limits:
  - "MPHYS" card is recognized as a material card
  - only a few modules have proper description (some modules are described in `main.py`file)
  - cell parameter can be read only from cell card block
  - most data cards are ignored with exception for cells and surfaces in tally card
  - material numbers are ignored in tally multiplier
  - cell and surface numbers are ignored in source card
- in-built help command `> numjuggler -h <command-argument>`
- install command `>pip install numjuggler`

Nummjuggler is command prompt tool, typical command looks like this:
```
numjuggler --mode <...> [args] inp > inp.new
```
- possible additional argument `--debug` can be used in all modes. In this mode is created log messages. Basic command is changed to `--debug.numjuggler`.
- some modes are using `--map <file>`, more details in next subsections

### renum
- `renum` is the basic mode and is used to rename cells, surfaces, materials, transformations and universes
- has several options:
  - cell `-c <exp>`
  - surface `-s <exp>`
  - material `-m <exp>`
  - transformation `-t <exp>`
  - universe `-u <exp>`
  - map file `--map` for any object
- arguments:
  - `<N>` integer value added to all cells/surfaces/etc.
  - `<i>` renumber elements from 1 to ...
- example (number 10 is added to all cells in `input` file and the output is saved to `ìnput.new` file):
```
numjuggler --mode renum -c 10 input > input.new
```

### info
- this mode makes an analysis of `input` file and creates a `map` file
- the first two columns specify cells/surfaces/etc. and a range of used values
- the third column shows how many numbers are in the current range
- the last column shows how many numbers left unused
- example:
```
numjuggler --mode info input > info.txt
```

### cdens
- this mode works only with `map` file and change density of selected cells
- mostly used for handling weight window mesh
- example:
```
numjuggler --mode cdens --map <file> inp > inp.new
```
- `map` file example:
```
c 1 -- 10: 0.01  # density of cell range is multiplied by 0.01
c 12: 0.1        # similar, but only for one cell
m 5: 1e-3        # density of all cells filled with material 5 is multiplied by 1e-3
c 1 --10: 0.01 {:7.3f}  # same as first line but final number is formated according to {} definition .format() command must be used
```

### nogq2
- some CAD SW can export 3D geometry to MCNP format, but some objects are created by GQ card and this is problematic
- `nogq2` identifies GQ surfaces representing cylinders and replace them with C/X, C/Y or C/Z surfaces with respective transformations
- surfaces are added to surface card block and transformations to data card block
- original GQ surfaces are commented
- optional arguments:
  - `-t N  # N specifies first transformation number or 1`
  - `-c    # comment original surf. if value = 0 than GQ surf. is deleted`

### merge
- `merge` mode combine two inputs into single file
- example:
```
numjuggler --mode merge -m inp2 inp1 > new_input
```
- title is taken from `inp1` if exists
- in each block of code is first `inp1` part and `inp2` part follows
- important note: this mode does not affect cells/surfaces/etc. numbers!

### map file format
- `--map` is not a mode but optional choice
- arguments:
  - `c/s/m/u/t` (cell/surface/material/universe/transformation)
  - `[range]` one number or range of numbers
  - `[+-]D` integer, optionally signed

- map file example with description:
```
c 1 -- 100: +10 # in cells 1-100 is added 10 (increment)
c 200: 250      # cell number 200 is replaced with 250
c: 1000         # all other cell numbers are incremented by 1000
u 0: 10         # universe 0 is renamed to 10
```
- running:
```
> numjuggler --map map.txt inp1 > inp
```

### Other modules (description available through `> numjuggler --help/-h` command)
- without proper description
- **remh** `> numjuggler --mode remh` replace cell complement operators `#` with current geometry description?!
- **uexp** `> numjuggler --mode uexp` add u=0 to real-world cells,
- **wrap** `> numjuggler --mode wrap inp2 > inp3` ensure all lines shorter 80 chars,
- **rems** `> numjuggler --mode rems i1 > c1` remove extra spaces from original input.
- **remc**
- **remrp**
- **minfo**
- **split**
- **mdupl**
- **matan**
- **sdupl**
- **msimp**
- **extr**
- **nogq**
- **count**
- **nofill**
- **matinfo**
- **uinfo**
- **impinfo**
- **fillempty**
- **sinfo**
- **vsource**
- **tallies**
- **addgeom**
- **remu**
- **zrotate**
- **annotate**
- **getc**
- **mnew**
- **combinec**


[Return to the main page](home)