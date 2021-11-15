# Meetings
* [[2021-05-05 Diffraction viewer meeting minutes|2021-05-05-Diffraction-viewer-meeting-minutes]]
* [[2021-09-27 Diffraction viewer meeting minutes|2021-09-27-Diffraction-viewer-meeting-minutes]]
* 2021-11
  * [[2021-11 Diffraction viewer meeting agenda|2021-11-Diffraction-viewer-meeting-agenda]]
  * [MCE2021 Working groups meeting 2021-11 - plan the date](https://docs.google.com/document/d/1MkQnlxiAE7639ffQjJ8nWO0l9WvuCNqh8wHc_0Vbr6w/edit#)

# Features suggestions
* [[Diffraction viewer feature suggestions|Diffraction viewer feature suggestions]]

# Existing viewer applications

Authors please add to your tool:
#### Interfaces and standards used/wanted
* 

If you want to give feedback to one of the others' tools, please add this section (your name in brackets?)
#### Other developers likes / comments
* 

## adxv
* [Adxv - A program to display X-Ray diffraction images](https://www.scripps.edu/tainer/arvai/adxv.html)
* Facilities: MAX IV, EMBL-HH, DLS, ANSTO (Aussie sync)
#### Interfaces and standards used/wanted
* (DLS) using server/client model to send update to ADXV to follow next image & browse through dataset
 ** ADXV viewer is the server and we would benefit that the viewer be the client instead (connecting to a single server). To overcome this we modified the ADXV launcher to launch both a python daemon (that inside has a client to the ADXV API) and the ADXV viewer server
#### Other developers likes / comments
* Live follow diffraction
* Show a thick slice (e.g. 1 degree) oscillation
* Zoom / See counts (e.g. for beamstop alignment)


## albula
* [Albula software](https://www.dectris.com/products/albula-software/)
* Facilities: SLS, MAX IV, PETRA P11, NSLS-II
#### Interfaces and standards used/wanted
* 
#### Other developers likes / comments
* 

## braggy
* <https://github.com/marcus-oscarsson/braggy>
* H5Web
  * <https://github.com/silx-kit/h5web>
  * <https://h5web-docs.panosc.eu/?path=/story/home--page>
* Facilities: ESRF
#### Interfaces and standards used/wanted
What we currently are using and what other also would benefit from is:
* Standardized structure for image header data: We convert cbf and HDF5 header/meta data to what we call a Braggy header (this header is for the moment quite limited to our application)
* An abstraction that provides a common way to browse "container formats" like the HDF5. We consider the file system itself as being a "container format". Like this we provide a abstraction that gives us the possibility to browse data from HDF5 files or the filesystem.
* An abstraction that gives us the data on a common format once a file or HDF5 "entry" have been selected.
* A functionality that gives us the possibility to listen to changes on the filesystem so that we can provide a follow mode. We need this feature to be compatible with NFS which makes things a bit complicated/limited on the technical side.
* We are still experimenting with compression but our aim is to transfer data with LZ4 and bit-shuffle today its only LZ77 (gzip). So a module and abstraction providing compression would perhaps be useful.
This is basically the abstractions that we are using today. We render everything with OpenGL (WebGL) so we try to transfer the data in a format (32 bit Float sent as 4 tuples of unsigned int's) that is as close as possible to format we use for rendering, that is perhaps a simplification that can be made in general.







#### Other developers likes / comments
* I will definitely use it to interactively introspect HDF5 files in the future.  However, it appears at first glance to be too generic to be usable in the context of a live beamline data acquisition visualization use-case (Michel Fodje). 

## BluIce integrated viewers
* Facilities: GM/CA, SSRL
#### Interfaces and standards used/wanted
* 
#### Other developers likes / comments
* 

## dials.image_viewer
* <https://dials.github.io/>
* <https://dials.github.io/documentation/programs/dials_image_viewer.html>
* Facility: Diamond
#### Interfaces and standards used/wanted
* 
#### Other developers likes / comments
* 

## MXDC
* Facilities: CLS, PLS-II (Korea)
#### Interfaces and standards used/wanted
* The key feature we aimed for is having a viewer embedded within the data acquisition software so that users do not have to deal with a plethora of windows in order to visualize experiments live
* We developed a separate standalone data input library (https://pypi.org/project/mxio/) for reading diffraction image datasets and headers. It currently supports Dectris HDF5, NXmx, cbf, mini-cbf, SMV and Marccd TIFF formats. 

#### Other developers likes / comments
* 

## napari image viewer
* [napari.org]<https://napari.org/community/team.html>
* ".. a fast, interactive, multi-dimensional image viewer for Python.. designed for browsing, annotating, and analyzing large multi-dimensional images."
#### Interfaces and standards used/wanted
* 
#### Other developers likes / comments
* Very nice features as an image visualization component/widget for Qt-based GUI applications. Unfortunately, our ecosystem is GTK based therefore it won't be useful for us if used. However, it could serve as an example of how to organize the APIs for the data that is visualized. (Michel Fodje)

## Global Phasing GPX2
* <https://www.globalphasing.com/autoproc/manual/simcal_predict_gpx2.html#gpx2>
#### Interfaces and standards used/wanted
* 
#### Other developers likes / comments
* 

## Streamvis
* Stream visualization server
* <https://github.com/paulscherrerinstitute/streamvis>
* Facilities: SLS
#### Interfaces and standards used/wanted
* 
#### Other developers likes / comments
* 

## Difrata
* Facility: Astex Pharmaceuticals
* Web wrapper for ADXV. Requests frames to a RESTful API and receives base64 frames. Supports H5 and CBF. 
* Support requests directly to ISPyB
#### Interfaces and standards used/wanted
* 
#### Other developers likes / comments
* 

