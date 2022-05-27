This script is located at `$MDT/example/run_appHKHybridSingleEvent.sh`. It runs appHKHybridSingleEvent that is one of the pre-existing applications. This applicaion take the standard WCSim output file as its input and deigitize the true hits (photoelectrons) saved in the input, and apply almost all the same trigger algorithm as WCSim's NDigiHits algorithm. The results are saved in an output ROOT file with the same format as the input file. By editing parameter file, several parameters, which can be varied in WCSim, can be varied. For example, dark rate and TTS of PMT can be varied. <br/>
<br/>
The below is an example to run this script.
> `cd MDT`<br/>
> Open envMDT.sh, and set **ROOT** and **WCSIMDIR** properly 
> bash compile.sh
> Open $MDT/parameter/MDTParamenter_Hybrid.txt, and set ****PAT_TO_MDT**
> `make clean`<br/>
> `make all`<br/>
Compilation of applications, which use MDT and WCSim, can be done as follows:<br/>
>`source YOU_CERN_ROOT/bin/thisroot.sh`<br/>
>`export WCSIMDIR=YOUR_WCSIM`<br/>
>`export LD_LIBRARY_PATH=${WCSIMDIR}:$LD_LIBRARY_PATH`<br/>
>`export LD_LIBRARY_PATH=${MDTROOT}:$LD_LIBRARY_PATH`<br/>
>`export WCRDROOT=$MDTROOT/app/utilities/WCRootData`<br/>
>`export LD_LIBRARY_PATH=${WCRDROOT}:$LD_LIBRARY_PATH`<br/>
