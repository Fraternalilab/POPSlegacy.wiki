# Download, Install, Servers

## Download
You may download the latest release here:
* [Download latest POPS* release](https://github.com/Fraternalilab/POPS/releases/latest)

## Install
POPS* comes with INSTALL instructions. Briefly, you need to have the GNU Make program installed
and run these instructions on the command line:
```
tar -zxvf pops-?.?.?.tar.gz  (replace the '?'s with the version numbering)
cd pops-?.?.?
./configure
make
make install  (as root user)
```
The *make* command creates the *pops* program (binary file) src/pops.
The *make install* command copies that file to /usr/local/bin, which is not strictly needed,
but convenient to have it in the default path of executables.

There are many more configuration options like MPI parallelisation, please consult the INSTALL file.

## Cite
Run the command
```
pops --cite
```
for a list of citations related to the POPS* program and servers.

POPS* releases are linked to Zenodo and can be cited via their DOI:
* [POPS* v1.8.0 DOI](https://zenodo.org/record/55408)

## Servers
* [POPS* webserver](https://mathbio.crick.ac.uk/wiki/POPS)
* [POPSCOMP webserver](https://mathbio.crick.ac.uk/wiki/POPSCOMP)
