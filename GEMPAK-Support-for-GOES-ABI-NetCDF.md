GOES16 and GOES17 ABI products are distributed in NetCDF4 formatted files, and GEMPAK as of release 7.5.1 can now read and display these products in their native formats (it is no longer needed to convert netCDF to McIDAS area format to display in GEMPAK). 

For Full Disk and CONUS sectors, GOES16 and GOES17 ABI products are sent across the Satellite Broadcast Network as tiles, each contributing to a "mosaic" of a full sector scan.  The Unidata Program Center has provided an alternate data feed in which all tiles are "stitched" together (thanks to the program ldm-alchemy). 

## ldmd.conf

To request these stitched images, add the following request line to your ldmd.conf:

    # Unidata ldm-alchemy 
    REQUEST NIMAGE "GOES" lead.unidata.ucar.edu

## pqact.conf

The following pattern action

    EXP     ^/data/ldm/pub/native/satellite/GOES/(.*)/([^/]*)/([^/]*)/([0-9]{8})/GOES(16|17)_([^/]*)_([0-9]{8})_([0-9]{4})(..)_([^/]*).nc4
            FILE    -close  /data/ldm/gempak/images/sat/\1/\2/\3/\3_\7_\8

will create files such as :

    $SAT/GOES16/CONUS/Channel02/Channel02_20181227_1812
    $SAT/GOES16/CONUS/Channel08/Channel08_20181227_1812
    $SAT/GOES16/CONUS/Channel13/Channel13_20181227_1942
    
for each of the 16 ABI channels (here the environmental variable `SAT = /data/ldm/gempak/images/sat/`) and each available sector (e.g. `CONUS` above).

## NMAP2 Display

The above pqact.conf entry will write images to directories in `$SAT`, which are then selectable in **NMAP2 > New Data Source > Image**

![](https://www.unidata.ucar.edu/software/gempak/images/nmap2.png)

### GOES16 Full Disk

![](https://www.unidata.ucar.edu/software/gempak/images/GOES16_FullDisk_Channel08_20181227_1930.gif)

### GOES16 CONUS

![](https://www.unidata.ucar.edu/software/gempak/images/GOES16_CONUS_Channel08_20181227_1942.gif)

### GOES16 PRREGI

![](https://www.unidata.ucar.edu/software/gempak/images/GOES16_PRREGI_Channel08_20181227_1930.gif)

### GOES16 Mesoscale-1

![](https://www.unidata.ucar.edu/software/gempak/images/GOES16_Mesoscale-1_Channel08_20181227_1946.gif)

### GOES16 Mesoscale-2

![](https://www.unidata.ucar.edu/software/gempak/images/GOES16_Mesoscale-2_Channel08_20181227_1945.gif)

### GOES17 Full Disk*

![](https://www.unidata.ucar.edu/software/gempak/images/GOES17_FullDisk_Channel08_20181227_1929.gif?1)

* as seen above there is still a map projection error for GOES17 Full Disk images.

### GOES17 CONUS

![](https://www.unidata.ucar.edu/software/gempak/images/GOES17_CONUS_Channel08_20181227_1945.gif)

### GOES17 AKREGI

![](https://www.unidata.ucar.edu/software/gempak/images/GOES17_AKREGI_Channel08_20181227_1939.gif)

### GOES17 HIREGI

![](https://www.unidata.ucar.edu/software/gempak/images/GOES17_HIREGI_Channel08_20181227_1939.gif)

### GOES17 Mesoscale-1

![](https://www.unidata.ucar.edu/software/gempak/images/GOES17_Mesoscale-1_Channel08_20181227_1954.gif)

### GOES17 Mesoscale-2

![](https://www.unidata.ucar.edu/software/gempak/images/GOES17_Mesoscale-2_Channel08_20181227_1955.gif)
