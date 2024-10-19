moved to https://dvrk.readthedocs.io

# Hardware based pipeline

The hardware based pipeline is the simplest solution and likely the cheapest.  It is based on off-the-shelf converters that can be placed between the CCUs and the monitors.  The main drawback is that one can not modify nor process the videos coming from the CCUs before displaying on the HRSV monitors.

![Hardware based video pipeline](/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/video/video-pipeline-hardware.png)

You will need some standard cables as well as a pair of video converters (one for the left video and one for the right video):
 * S-Video to VGA, one could use: --- find suggestion from community
 * SDI to VGA, one could use: --- find suggestion from community

# Software based pipeline

If you need to process the video inputs (e.g. camera calibration, filtering, 3D reconstruction...) or modify the videos being displayed (camera distortion compensation, overlays, messages...) you will need to put a PC in the middle of the video pipeline.   In this case, the main 3 "components" on the PC are:
 * Frame grabbers
 * Software
 * Video output (most likely a graphic card with 2 extra outputs)

![Software based video pipeline](/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/video/video-pipeline-software.png)
