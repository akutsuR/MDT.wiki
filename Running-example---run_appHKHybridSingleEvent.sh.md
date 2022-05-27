This script is located at `$MDT/example/run_appHKHybridSingleEvent.sh`. It runs appHKHybridSingleEvent that is one of the pre-existing applications. This applicaion take the standard WCSim output file as its input and deigitize the true hits (photoelectrons) saved in the input, and apply almost all the same trigger algorithm as WCSim's NDigiHits algorithm. The results are saved in an output ROOT file with the same format as the input file. By editing parameter file, several parameters, which can be varied in WCSim, can be varied. For example, dark rate and TTS of PMT can be varied. Note that this application assumes the Hyper-K hybrid geometry. <br/>
<br/>
The below is an example to run this script.<br/>
1. > cd MDT <br/>
2. > Open `envMDT.sh`, and set `**ROOT**` and `**WCSIMDIR**` properly<br/>
3. > `bash compile.sh` <br/>
4. > Open `$MDT/parameter/MDTParamenter_Hybrid.txt`, and set `****PAT_TO_MDT****` <br/>
5. > In the .txt file, make sure that your # B&L PMTs (# 3-inch PMTs) are the same as `NumOfTubes_BoxandLine20inchHQE` (`NumOfTubes_PMT3inchR14374`). If not, set these variables to yours. Accordingly, set `MaxTubeID_BoxandLine20inchHQE` and `MaxTubeID_PMT3inchR14374` properly.
6. > Open `$MDT/example/run_appHKHybridSingleEvent.sh`, and set `line 12, 23, 26` properly <br/>
7. > Then, run the script <br/>