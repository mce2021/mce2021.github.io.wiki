# 2021-05-05 Diffraction viewer meeting minutes

## Introductions

-   Marina Nikolova: EMBL HH, adxv, streamed images, users can specify criteria for which images to display (dozor scores, e.g. high spot count, vs latest image. dozor score is default)
-   Daniele de Sanctis and Markus Oskarsson, ESRF: Visualization left to users' taste, used both adxv and abula, MXCuBE3 and remote operation led to web technology developments (braggy). Some use mostly ISPyB pngs with added resolution rings. Also use dozor score to decide which images to display. Low resolution and weak spots need dedicated viewer.
-   Oskar Aurelius, MAX IV: Current use adxv. Most interested in serial crystallography viewers (use dozor score). Viewers to use for masking of shadows in images.
-   Kate Smith, SLS: Use albula, users have several apps open, focus on Jungfrau detector and web based solutions, how to handle HDR data

-   Jun Aishima, NSLS-II: LSDC application uses albula, focus on raster viewing, pyQt apps with interest in web applications and bluesky framework

-   Claus Flensburg and Gerard Bricogne, Global Phasing: GPX2 viewer has dedicated features, e.g. for ellipsoidal spot shapes, interest in a viewer to use alongside autoPROC.

-   Michel Fodje, CLS: MXDC is a single window application, provides live image display, pixel inspection, spot inspection, overloads, spotfinder overlay. The viewer is just a widget. MXLive for post collection viewing, JS based with on the fly png generation, can set lighting settings for PNG.

-   David Aragao, I04 DLS: GDA viewer based on DAWN ([<u>https://dawnsci.org/</u>](https://dawnsci.org/)) ("not very good"), SynchWeb viewer is used a lot, but consider jpg artefacts, adxv run through NX, collaboration between DLS and Australian synchrotron, interested in client server module image server and client requesting specific image, or "merge 1 deg". Looking for common ground, support for different detectors, on- and off-line operation, Dectris?

-   Graeme Winter, DLS: DLS also uses albula, dials image viewer, very specialized, can add processing results, very slow, desktop app. New viewer should be web-based, overlay analysis results, provide flexible color scales

-   Nicholas Devenish, DLS: Serial MX, live hitfinding with dials image viewer, also using adxv

-   Richard Gildea, DLS: Web-based application wanted, server based, remote operation performance

-   Jie Nan, MAX IV: BioMAX, interfacing to albula using albua API, image autoload using albula tools, using Eiger monitor interface, display full image and 2 modules (only on site), interested in analysis results overlay, image viewer with interactivity, feeding into analysis, mask generation for serial MX

-   Aaron Brewster, LBNL: XFEL data science, dials, image viewer, for LCLS, PAL SACLA, EuroXFEL. Interested in performance, HDR data, TB of data, enabling quick paging through images, need metadata display, support different file formats, store setup specifics (like angles)

## Discussion

-   Client/server architecture to allow both web- and local frontends

-   Interfaces and API: Formats, metadata overlay, processing results

-   Highly permissive license. LGPL vs GPL and others

-   Transformations - e.g. configurable feature sharpening, color maps, etc, gamma

-   Possibility to pick existing solution as a basis and have others join the project?

    -   MO, DdS: braggy

    -   MFo: MXDC?

    -   AB: dxtbx, interfaces, image formats?

-   Invite Andrew Arvai from adxv

-   Invite Max Burian from Dectris

## Specifications and info

### Braggy

*Marcus Oscarsson, Daniele de Sanctis (ESRF)*

-   Braggy: [<u>https://github.com/marcus-oscarsson/braggy</u>](https://github.com/marcus-oscarsson/braggy)

-   H5Web

    -   [<u>https://github.com/silx-kit/h5web</u>](https://github.com/silx-kit/h5web)

    -   [<u>https://h5web-docs.panosc.eu/?path=/story/home--page</u>](https://h5web-docs.panosc.eu/?path=/story/home--page)

### **Streamvis**

*Ivan Usov, Kate Mary Louise Smith (PSI)*

-   Streamvis project is a webserver and a collection of apps for visualization of data streams. It is based on bokeh and generally works with zmq streams

-   Stream visualization server: [<u>https://github.com/paulscherrerinstitute/streamvis</u>](https://github.com/paulscherrerinstitute/streamvis)
