Two of the most convenient resources for downloading archival astronomical images across most of the sky are from the Sloan Digital Sky Survey (SDSS) and the Legacy Survey, which includes all the data from the Dark Energy Survey (DES).  Since SDSS observed from New Mexico and DES observed from Chile, SDSS has better coverage of the Northern Hemisphere and DES has better coverage from the Southern Hemisphere, however they both observed over 14,000 square degrees in the same $griz$-bands that we use on SEO and both cover many of our favorite objects to observe with SEO.  

Go to either the https://www.legacysurvey.org/ or https://skyserver.sdss.org/dr19 for more general information about each survey.  Below are examples of how you get cutouts or download data from either.

# SDSS

## Get a JPG

An example downloading a 2048 by 2048 pixel image at native 0.4 arcsec per pixel resolution of SDSS around M64, the Black Eye Galaxy.

https://skyserver.sdss.org/dr19/SkyServerWS/ImgCutout/getjpeg?ra=194.1823\&dec=21.6830\&width=2048\&height=2048\&scale=0.4

## Download fits cutout

``` 
# Using astroquery
from astroquery.sdss import SDSS
from astropy.coordinates import SkyCoord
import astropy.units as u
from astropy.io import fits

coord  = SkyCoord(ra=187.7059*u.deg, dec=12.3911*u.deg, frame='icrs')
fields = SDSS.query_region(coord, radius=0.02*u.deg, data_release=17)

# check this returns something before proceeding
print(fields)   

# download fits images into an array
imgs = SDSS.get_images(coordinates=coord, band=['g', 'r', 'i'], radius=0.02*u.deg)

# Print to fits files on your computer
for hdulist in imgs:
    band   = hdulist[0].header['FILTER']
    outfile = f'M87_sdss_{band}.fits'
    hdulist.writeto(outfile, overwrite=True)
    print(f'Saved: {outfile}')

``` 

# Legacy Survey

## Get a JPG

An example downloading a 2048 by 2048 pixel image at native 0.262 arcsec per pixel resolution of the Legacy Survey around M87, a giant elliptical galaxy in the Virgo cluster. 

\url{https://www.legacysurvey.org/viewer/jpeg-cutout?ra=187.7059\&dec=12.3911\&width=2048\&height=2048\&pixscale=0.262\&layer=ls-dr10}

## Download fits cutout

\url{https://www.legacysurvey.org/viewer/fits-cutout?ra=187.7059\&dec=12.3911\&width=1024\&height=1024\&pixscale=0.262\&layer=ls-dr10\&bands=gri}
