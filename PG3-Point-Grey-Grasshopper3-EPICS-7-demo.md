# test the new PointGrey EPICS7 IOC for yourself

    ssh -Y user2bmb@lyra
    bash
    cd ~/ioc/2bmbPG3
    source ./epics7_environment.sh


## IOC is running

    ./2bmbPG3.sh status

responds with something like this:

    2bmbPG3 is running (pid=15709) in a screen session (pid=15707)

if not running, then start it with

    ./2bmbPG3.sh start

## start caQtDM GUI

    ./start_caQtDM

The GUI has two buttons:

* **controls (CA)** - screen full of control parameters
* **image (CA)** - screen to view image and simple control parameters

  Note:  *Always* check the `Auto:` checkbox on the image screen.
  It will autoscale the image intensity for you.
  Also, Need to acquire a few images before the image plugin
  delivers a viewable frame.

  Press **Start** and the camera will collect a frame (more,
  depending how the controls are configured).  Watch the frame counter
  and the frame rate to verify images are arriving.
  
  From the plugins screen, you can see that the `cam1`, `image1`, & 
  `PVA1` plugins are enabled.  All the others (including HDF1)
  are disabled.

## EPICS 7 command line tools

There is only one PV available from the EPICS 7 interface  That PV 
is the image (`2bmbPG3:Pva1:Image`) and all its metadata.

First, find out which EPICS 7 IOCs are available (use that 
long hexadecimal ID without the trailing comma, this ID will change
every time the IOC reboots):

    user2bmb@lyra ~/ioc/2bmbPG3 $ pvlist
    GUID 0xCBCFF15A000000008B61D139, version 1: tcp@[164.54.113.99:5075]

Next, ask the IOC what PVs it provides:

    user2bmb@lyra ~/ioc/2bmbPG3 $ pvlist 0xCBCFF15A000000008B61D139
    2bmbPG3:Pva1:Image

Good.  That's our PG3 detector image PV.
Next, ask the PV to describe itself:

    user2bmb@lyra ~/ioc/2bmbPG3 $ pvinfo 2bmbPG3:Pva1:Image
    CHANNEL  : 2bmbPG3:Pva1:Image
    STATE    : CONNECTED
    ADDRESS  : 164.54.113.99:5075
    epics:nt/NTNDArray:1.0
        union value
            boolean[] booleanValue
            byte[] byteValue
            short[] shortValue
            int[] intValue
            long[] longValue
            ubyte[] ubyteValue
            ushort[] ushortValue
            uint[] uintValue
            ulong[] ulongValue
            float[] floatValue
            double[] doubleValue
        codec_t codec
            string name
            any parameters
        long compressedSize
        long uncompressedSize
        dimension_t[] dimension
            dimension_t
                int size
                int offset
                int fullSize
                int binning
                boolean reverse
        int uniqueId
        time_t dataTimeStamp
            long secondsPastEpoch
            int nanoseconds
            int userTag
        epics:nt/NTAttribute:1.0[] attribute
            epics:nt/NTAttribute:1.0
                string name
                any value
                string descriptor
                int sourceType
                string source
        string descriptor
        alarm_t alarm
            int severity
            int status
            string message
        time_t timeStamp
            long secondsPastEpoch
            int nanoseconds
            int userTag
        display_t display
            double limitLow
            double limitHigh
            string description
            string format
            string units


If you want a *lot* of output, you could get the PV's contents 
but we won't show that here.

## Python image viewing tool (thanks: Sinisa Veseli & Tom Fors):

    user2bmb@lyra ~/ioc/2bmbPG3 $ which pvaVideo.py
    /home/beams/USER2BMB/bin/pvaVideo.py
    user2bmb@lyra ~/ioc/2bmbPG3 $ pvaVideo.py 2bmbPG3:Pva1:Image &

## BlueSky session with the PG3 detector only

A simple ipython profile was created to show a simple BlueSky  
configuration for the PG3 detector.

### configuration in ipython:

see file: [`25-PG3-grasshopper.py`](https://github.com/APS-2BM-MIC/ipython-user2bmb/blob/master/profile_pg3_only/startup/25-PG3-grasshopper.py#L8)

    class MyPointGreyDetector(SingleTrigger, AreaDetector):
        """PointGrey Grasshopper3 detector as used by 2-BM-B tomography"""
        
        cam = ADComponent(PointGreyDetectorCam, "cam1:")
        image = ADComponent(ImagePlugin, "image1:")
        hdf1 = ADComponent(HDF5Plugin, "HDF1:")

    pg3_det = MyPointGreyDetector("2bmbPG3:",  name="pg3_det")

### session

Start our session:

    user2bmb@lyra ~/ioc/2bmbPG3 $ use_bluesky.sh pg3_only
    BlueSky executable path: /home/beams/USER2BMB/Apps/BlueSky/bin
    Python 3.6.5 :: Anaconda, Inc.
    conda 4.5.2
    pip 9.0.1 from /home/beams/USER2BMB/Apps/BlueSky/lib/python3.6/site-packages (python 3.6)
    starting ipython with profile: pg3_only
    Python 3.6.5 |Anaconda, Inc.| (default, Apr 29 2018, 16:14:56) 
    Type 'copyright', 'credits' or 'license' for more information
    IPython 6.2.1 -- An enhanced Interactive Python. Type '?' for help.

    IPython profile: pg3_only
    /home/beams8/USER2BMB/.ipython/profile_pg3_only/startup/00-0-checks.py
    BlueSky version: 1.1.0
    Ophyd version: 1.0.0
    /home/beams8/USER2BMB/.ipython/profile_pg3_only/startup/00-startup.py
    Loading metadata history from /home/beams/USER2BMB/.config/bluesky/bluesky_history.db
    /home/beams8/USER2BMB/.ipython/profile_pg3_only/startup/01-databroker.py
    /home/beams8/USER2BMB/.ipython/profile_pg3_only/startup/02-pyepics.py
    /home/beams8/USER2BMB/.ipython/profile_pg3_only/startup/10-imports.py
    /home/beams8/USER2BMB/.ipython/profile_pg3_only/startup/20-signals.py
    /home/beams8/USER2BMB/.ipython/profile_pg3_only/startup/24-areadetector-names.py
    /home/beams8/USER2BMB/.ipython/profile_pg3_only/startup/25-PG3-grasshopper.py
    /home/beams8/USER2BMB/.ipython/profile_pg3_only/startup/60-metadata.py
    Metadata dictionary:
    RE.md['APS_BlueSky_tools_VERSION'] = 0.0.19+5.g943bbe1
    RE.md['BLUESKY_VERSION'] = 1.1.0
    RE.md['EPICS_APP'] = /net/s2dserv/xorApps/epics/synApps_5_6/ioc/2bmb
    RE.md['EPICS_AR_PORT'] = 7002
    RE.md['EPICS_CA_MAX_ARRAY_BYTES'] = 100000000
    RE.md['EPICS_EXTENSIONS'] = /APSshare/epics/extensions
    RE.md['EPICS_HOST_ARCH'] = linux-x86_64
    RE.md['OPHYD_VERSION'] = 1.0.0
    RE.md['SESSION_STARTED'] = 2018-05-08 13:17:07.840930
    RE.md['USER2BMB_ROOT_DIR'] = /local/user2bmb
    RE.md['beamline_id'] = 2-BM tomography
    RE.md['login_id'] = user2bmb@lyra.xray.aps.anl.gov
    RE.md['pid'] = 21262
    RE.md['proposal_id'] = 57878
    RE.md['scan_id'] = 51

Show a summary of the PG3 object:

    In [1]: pg3_det.summary()
    data keys (* hints)
    -------------------

    read attrs
    ----------

    config keys
    -----------
    pg3_det_cam_acquire_period
    pg3_det_cam_acquire_time
    pg3_det_cam_image_mode
    pg3_det_cam_manufacturer
    pg3_det_cam_model
    pg3_det_cam_num_exposures
    pg3_det_cam_trigger_mode

    configuration attrs
    ----------
    cam                  PointGreyDetectorCam('pg3_det_cam')

    Unused attrs
    ------------
    configuration_names  ArrayAttributeSignal('pg3_det_configuration_names')
    image                ImagePlugin         ('pg3_det_image')
    hdf1                 HDF5Plugin          ('pg3_det_hdf1')

This summary shows that `pg3_det` is configured to use these 
area detector plugins:

* `cam` : basic operation of the area detector
* `image` : the (Channel Access) image plugin
* `hdf1` : the HDF5 file writer plugin

Note: Even though the `HDF1` plugin is disabled on the GUI screens,
BlueSky will temporarily enable it for its own image acquisition 
sequences, then disable it after.  *Take note* of
the file path in the `HDF5` plugin screen.  HDF5 files will be written 
there when using the camera from BlueSky.

### Acquire one (1) image from BlueSky

Using the RunEngine and the Bluesky `count()` plan with the PG3 detector,

    RE(bp.count([pg3_det]))

### Acquire three (3) images from BlueSky

    RE(bp.count([pg3_det], num=3))

What was the name of the last file written?

    In [3]: pg3_det.hdf1.full_file_name.value
    Out[3]: '/local/data/tests/test_prj_014.h5'

### quit BlueSky

    In [51]: exit
    End of BlueSky console session - press return
    user2bmb@lyra ~/ioc/2bmbPG3 $ 

Yes, you need to press [Return] twice to exit from the `use_bluesky` 
starter.  (That is useful when the `use_bluesky` was started from
a temporary terminal window.  Gives you a chance to copy any console 
output *before* the temporary window is closed by after the 
next [Return].)

