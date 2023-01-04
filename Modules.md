## CEMAC WRF modules

To use available cemac modules please run:

`. /nobackup/cemac/cemac.sh`

or add the following lines to your `.bashrc`

```bash
if [[ $- =~ "i" ]]; then
    if [ -r /nobackup/cemac/cemac.sh ] ; then
	. /nobackup/cemac/cemac.sh
    fi
fi

```

WRFv3 and WRFv4 are available to load as stand alone modules via:

`module load WRF/4.2` 

this will allow the user to run prebuilt `wrf.exe` `real.exe` and preprocessing tools etc. Copies of WRF source code, run directories and WPS files can be found in `/nobackup/WRF/`

a number of tools can also be loaded

* wrfconda - an anaconda environment containing python libraries such as wrf-python 
* ncl
* ncview
* nco
* cdo

a full list of available modules can be found by running `module av`
