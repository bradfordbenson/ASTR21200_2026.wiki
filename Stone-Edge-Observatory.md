#  Stone Edge Observatory (SEO)

**Table of Contents**

* [Stone Edge Observatory](#stone-edge-observatory)
* [SEO Observing Calendar](#seo-observing-calendar)
* [Downloading Data from SEO](#downloading-data-from-seo)
* [Reducing SEO Data](#reducing-seo-data)

This is THE main telescope you will use in this course. Information on the telescope is at
[Stone Edge Observatory](https://sites.google.com/a/starsatyerkes.net/yerkesprojects/tools/telescope-upgrades/stone-edge-observatory): 

This page has links to all public pages including links to telescope information, data access and tutorials. You can find many of these links directly on the [Stars Server](https://stars.uchicago.edu/). We also have quick tutorials on using the [SEO Queue](https://drive.google.com/file/d/1pWLwPDZ95uVbh-JK2Xly51SlvHkxiV-I/view?usp=drive_link) instructions and for real time observing on [SEO Slack](https://stoneedgeobservatory.slack.com/) the [Hitchhiker's Guide to SEO Observing](https://voices.uchicago.edu/stoneedgeobservatory/2023/06/12/a-hitchhikers-guide-to-seo-observing-by-katya-gozman/) or the shorter [SEO Slack guide](https://drive.google.com/file/d/1wYpaBjvPU214CSRJ8SVY_FXJQYpMt8Hz/view?usp=drive_link).

Additional information on the SEO telescope, the CCD camera (Proline PL230) and the CMOS camera (SBIG Aluma AC4040) can be found on the [SEO FAQ page](https://voices.uchicago.edu/stoneedgeobservatory/faq/).

## SEO Observing Calendar

To add the SEO calendar to your own calendar, use this link! https://calendar.google.com/calendar/u/0/r?cid=vembf65n57a0k0a2iqe7k453lo@group.calendar.google.com or view the calendar on the [SEO Events page](https://voices.uchicago.edu/stoneedgeobservatory/events).

## Downloading Data from SEO

Most of the data is on the [Stars Server](https://stars.uchicago.edu/). Information on the file organization on the stars server is on the Project page under [Guide to the Stars Server](https://sites.google.com/a/starsatyerkes.net/yerkesprojects/tools/campus-server/guide-to-the-stars-server).

### Access through STARS FITS Viewer / Direct Download of Images

The Stoneedge Observatory telescope data is available:
* For **Live** observations: This is where you find files observed with on the Slack channels Itzamna / Ixchel.
  * On the FITS viewer under [stars.uchicago.edu/fitsview26](http://stars.uchicago.edu/fitsview26). There is a FITS viewer for each year for which there's data such as [stars.uchicago.edu/fitsview25](https://stars.uchicago.edu/fitsview25)
  * As raw and reduced files under [stars.uchicago.edu/images/StoneEdge/0.5meter](http://stars.uchicago.edu/images/StoneEdge/0.5meter/)
    * The data is stored under /data/images/StoneEdge/0.5meter/Year/Date/Observation/File.fits.
    * The filename format is object_filter_exposureTime_binning_date_time_observer_telescope_fileNumber_reductionStatus.fits
* For **Queue** observations:
  * On the FITS viewer under [stars.uchicago.edu/queue](http://stars.uchicago.edu/queue)
  * As raw files under [stars.uchicago.edu/images/queue](http://stars.uchicago.edu/images/queue/)
  * If you log in (see information above) under /data/images/queue/username/observation/File.fits
* Download entire folders:
  * Use WGET as described in [Guide to the Stars Server -> Remote Access / File Transfer](https://sites.google.com/a/starsatyerkes.net/yerkesprojects/tools/campus-server/guide-to-the-stars-server).
  * From python use [SEO UChicago > Pipeline > DataDownload.ipynb](https://drive.google.com/file/d/1PXDaOjAe5TLqUqrWNtlWcVNzUQEIS78s/view?usp=sharing): Open the ipynp with google colab or download it to your computer and run it there.
<!--  * [Info on Observations](https://stars.uchicago.edu/images/Temp/Users/al/get_info/) has graphs on objects / bands and data quality for each night. -->

Look at the [Guide to the Stars Server](https://sites.google.com/a/starsatyerkes.net/yerkesprojects/tools/campus-server/guide-to-the-stars-server) for more information on STARS and the FITS Viewer.

### Access to data from Unix terminal
You have FTP and WGET access to STARS. You can find details on using this interface at [Guide to the Stars Server -> Remote Access / File Transfer](https://sites.google.com/a/starsatyerkes.net/yerkesprojects/tools/campus-server/guide-to-the-stars-server#h.p_ID_185). See information below where on the server to find the data.

### Access through FTP Clients
You can use [Cyberduck](https://cyberduck.io/download/) (Mac) or [WinSCP](https://winscp.net/eng/index.php) (Windows) to access the files via FTP. It's anonymous loging and you can only download files, not upload files to Stars.

* For **Queue** observations:
  * On the FITS viewer under [stars.uchicago.edu/queue](http://stars.uchicago.edu/queue)
  * As raw files under [stars.uchicago.edu/images/queue](http://stars.uchicago.edu/images/queue/)
  * If you log in (see information above) under /data/images/queue/username/observation/File.fits

## Reducing SEO Data

The SEO data is automatically reduced using the [SEO Image Pipeline](https://sites.google.com/a/starsatyerkes.net/yerkesprojects/projects/image-pipeline). Additional information on the pipeline and how to run it is in the [Pipeline User Manual](https://sites.google.com/a/starsatyerkes.net/yerkesprojects/projects/image-pipeline/pipe-development).

You can run the pipeline on your computer or get an account on [StarBase](https://sites.google.com/a/starsatyerkes.net/yerkesprojects/tools/campus-server/stars-mirror-starsbase). Colab notebooks on how to run the pipeline are on the UChicago SEO google drive at [SEO UChicago > PipeLine](https://drive.google.com/drive/u/0/folders/1O4HBbrZMIDb1l7XCH5ewJ8AVubsyh6rr)