
## Sterile adapter for S/Si

To use a S/Si tool with the dVRK Classic PSM, one need to use a modified Classic sterile adapter.  The modifications are a bit challenging so you should probably try to get some modified sterile adapters directly from ISI:
* Side grooves need to be deepen
* Ends of side grooves need to be cut to allow for a large tool
* Bottom lip needs to be removed
* Middle bar needs to be shaven but not too much otherwise the matting wheels might fall

<a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/tools/serile-adapter-S-Si-tools.jpg"><img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/tools/serile-adapter-S-Si-tools.jpg" width="350"></a>

**Note:** these mechanical modifications are on top of the [electric modification](/jhu-dvrk/sawIntuitiveResearchKit/wiki/Hardware#12-sterile-adapter) that requires to short two pins on the back of the sterile adapter.

## Tool parameters

As far a we can tell the only parameter that needs to change between a Classic and a S/Si tool is the shaft length.  See for example the files `share/tool/LARGE_NEEDLE_DRIVER_400006.json` and `share/tool/LARGE_NEEDLE_DRIVER_420006.json`.  For the first joint, DH:
* Classic: `"D":  0.4162` (i.e. 41.62 cm)
* S/Si: `"D":  0.4670` (i.e. 46.7 cm, 5.08 cm longer)
