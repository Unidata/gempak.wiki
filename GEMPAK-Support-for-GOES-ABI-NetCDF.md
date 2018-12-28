GOES16 and GOES17 ABI products are distributed in NetCDF4 formatted files, and GEMPAK as of release 7.5.1 can now read and display these products in their native formats (it is no longer needed to convert netCDF to McIDAS area format to display in GEMPAK). 

For Full Disk and CONUS sectors, GOES16 and GOES17 ABI products are sent across the Satellite Broadcast Network as tiles, each contributing to a "mosaic" of a full sector scan.  The Unidata Program Center has provided an alternate data feed in which all tiles are "stitched" together (thanks to the program ldm-alchemy). 

## ldmd.conf

To request these stitched images, add the following request line to your ldmd.conf:

    # Unidata ldm-alchemy 
    REQUEST EXP "GOES" lead.unidata.ucar.edu

## pqact.conf

The following pattern action

    EXP     ^/data/ldm/pub/native/satellite/GOES/(.*)/([^/]*)/([^/]*)/([0-9]{8})/GOES(16|17)_([^/]*)_([0-9]{8})_([0-9]{4})(..)_([^/]*).nc4
            FILE    -close  /data/ldm/gempak/images/sat/\1/\2/\3/\3_\7_\8

will create files such as :

    $SAT/GOES16/CONUS/Channel02/Channel02_20181227_1812
    $SAT/GOES16/CONUS/Channel08/Channel08_20181227_1812
    $SAT/GOES16/CONUS/Channel13/Channel13_20181227_1942
    
for each of the 16 ABI channels (here the environmental variable `SAT = /data/ldm/gempak/images/sat/`) and each available sector (e.g. `CONUS` above).

## $GEMTBL/sat/imgtyp.tbl

NetCDF4 ABI files from lead.unidata.ucar.edu contain the satellite ID number **70**, which was previously used for some legacy GOES Sounder products:

    !
    ! netCDF4 GOES16/17 (ldm-alchemy)
    !
    GOES16 CH01 0.47um   VIS           0    255     70      1      1 GRAY
    GOES16 CH02 0.64um   VIS           0    255     70      2      1 GRAY
    GOES16 CH03 0.87um   NIR           0    255     70      4      1 GRAY
    GOES16 CH04 1.38um   NIR           0    255     70      8      1 GRAY
    GOES16 CH05 1.61um   NIR           0    255     70     16      1 GRAY
    GOES16 CH06 2.25um   NIR           0    255     70     32      1 GRAY
    GOES16 CH07 3.9um    SWIR          0    255     70     64      1 GRAY
    GOES16 CH08 6.19um   WV            0    255     70    128      1 wvcimss.tbl
    GOES16 CH09 6.95um   WV            0    255     70    256      1 wvcimss.tbl
    GOES16 CH10 7.34um   WV            0    255     70    512      1 wvcimss.tbl
    GOES16 CH11 8.5um    IR            0    255     70   1024      1 GRAY
    GOES16 CH12 9.61um   IR            0    255     70  2**11      1 GRAY
    GOES16 CH13 10.35um  IR            0    255     70  2**12      1 GRAY
    GOES16 CH14 11.2um   IR            0    255     70  2**13      1 GRAY
    GOES16 CH15 12.3um   IR            0    255     70  2**14      1 GRAY
    GOES16 CH16 13.3um   IR            0    255     70  2**15      1 GRAY

## NMAP2 Display

The above pqact.conf entry will write images to directories in `$SAT`, which are then selectable in **NMAP2 > New Data Source > Image**

![](https://www.unidata.ucar.edu/software/gempak/images/nmap2.png)

### GOES16 Full Disk

![](https://www.unidata.ucar.edu/software/gempak/images/GOES16_FullDisk_Channel08_20181227_1930.gif)

### GOES16 CONUS

![](https://www.unidata.ucar.edu/software/gempak/images/GOES16_CONUS_Channel08_20181227_1942.gif)

### GOES16 PREGI

![](https://www.unidata.ucar.edu/software/gempak/images/GOES16_PRREGI_Channel08_20181227_1930.gif)

### GOES16 Mesoscale-1

![](https://www.unidata.ucar.edu/software/gempak/images/GOES16_Mesoscale-1_Channel08_20181227_1946.gif)

### GOES16 Mesoscale-2

![](https://www.unidata.ucar.edu/software/gempak/images/GOES16_Mesoscale-2_Channel08_20181227_1945.gif)

### GOES17 Full Disk*

![](https://www.unidata.ucar.edu/software/gempak/images/GOES17_FullDisk_Channel08_20181227_1929.gif)

* as seen above there is still a map projection error for GOES17 Full Disk images.

### GOES17 CONUS

![](https://www.unidata.ucar.edu/software/gempak/images/GOES17_CONUS_Channel08_20181227_1950.gif)

### GOES17 AKREGI

![](https://www.unidata.ucar.edu/software/gempak/images/GOES17_AKREGI_Channel08_20181227_1949.gif)

### GOES17 HIREGI

![](https://www.unidata.ucar.edu/software/gempak/images/GOES17_HIREGI_Channel08_20181227_1949.gif)

### GOES17 Mesoscale-1

![](https://www.unidata.ucar.edu/software/gempak/images/GOES17_Mesoscale-1_Channel08_20181227_1955.gif)

### GOES17 Mesoscale-2

![](https://www.unidata.ucar.edu/software/gempak/images/GOES17_Mesoscale-2_Channel08_20181227_1956.gif)
