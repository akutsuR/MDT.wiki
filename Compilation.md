The below shows how to compile the core part
> `git clone https://github.com/akutsuR/MDT.git`<br/>
> `cd MDT`<br/>
> `export MDTROOT=$PWD`<br/>
> `cd cpp`<br/>
> `make clean`<br/>
> `make all`<br/>
Compilation of applications, which use MDT and WCSim, can be done as follows:<br/>
>`source YOU_CERN_ROOT/bin/thisroot.sh`<br/>
>`export WCSIMDIR=YOUR_WCSIM`<br/>
>`export LD_LIBRARY_PATH=${WCSIMDIR}:$LD_LIBRARY_PATH`<br/>
>`export LD_LIBRARY_PATH=${MDTROOT}:$LD_LIBRARY_PATH`<br/>
>`export WCRDROOT=$MDTROOT/app/utilities/WCRootData`<br/>
>`export LD_LIBRARY_PATH=${WCRDROOT}:$LD_LIBRARY_PATH`<br/>
