Often, we want to _co-add_ images to create an image with higher signal-to-noise. Combining images can be done with [swarp](https://www.astromatic.net/software/swarp/):

```
# Install
sudo apt-get install swarp   # Linux
brew install swarp            # Mac

# Run on a set of images
SWarp img1.fits img2.fits img3.fits \
  -IMAGEOUT_NAME coadd.fits \
  -WEIGHTOUT_NAME coadd.weight.fits \
  -COMBINE_TYPE WEIGHTED \
  -SUBTRACT_BACK Y
```

Note: You should only coadd images that you know are calibrated and aligned to WCS coordinates.  If not, you first need to add the astrometric solution to the image headers, e.g., which you can do by running astrometry.net 

By default, swarp will perform a median-coadd, i.e. a given output pixel is the median of the input pixels. Consult the [manual](https://raw.githubusercontent.com/astromatic/swarp/legacy_doc/prevdoc/swarp.pdf) if you would like to change this. Also note that if you have created a bad pixel map, swarp can use this when co-adding (i.e. ignore pixels with zero weight in the combination).

You will probably want to run Source Extractor on the combined image. For best results, you need to tell Source Extractor the effective exposure of each pixel, which you can do with the weight map that swarp created (by default, coadd.weight.fits). For example, the call to source extractor would be:

```
# Linux
sudo apt-get install source-extractor

# Mac
brew install source-extractor

# Conda (most reliable cross-platform)
conda install -c conda-forge astromatic-source-extractor

source-extractor coadd.fits \
  -c default.sex \
  -DETECT_THRESH 2.0 \
  -DETECT_MINAREA 5 \
  -MAG_ZEROPOINT 25.0 \
  -CATALOG_NAME output.cat \
  -CHECKIMAGE_TYPE SEGMENTATION \
  -CHECKIMAGE_NAME segment.fits

```