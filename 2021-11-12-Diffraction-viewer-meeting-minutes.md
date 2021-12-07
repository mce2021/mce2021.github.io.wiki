# MCE2021 Diffraction Viewer meeting
_2021-11, time 11 AM NY time_

## Links
* [Date planner](https://docs.google.com/spreadsheets/d/1nIBj68MjZCE77Txp-Fb-ZVppZappbyY0vCDZR0iGu7Y/edit#gid=0)
* [Google Form: Your Dream Diffraction Viewer](https://docs.google.com/forms/d/1fBKTZPv5fT8fLTtk21nvtM2-nLSF-ga-QtJWzqnNymU/edit) 
* [Meeting audio](https://brookhavenlab-my.sharepoint.com/:v:/g/personal/mfuchs_bnl_gov/ESp_LU4jNvtNkKfhIzIhEDoBWYXLp5WUg5O9yGP-UmqNUw?e=Pm8C4A)

## Agenda

[https://github.com/mce2021/mce2021.github.io/wiki/2021-11-Diffraction-viewer-meeting-agenda](https://github.com/mce2021/mce2021.github.io/wiki/2021-11-Diffraction-viewer-meeting-agenda)

* A modular diffraction viewer
    * What are the modules? E.g. import / transformation / rendering
    * What are the interfaces?
    * Other standards?
    * Which components of the existing applications could become a module?
* Feature collection
    * [https://github.com/mce2021/mce2021.github.io/wiki/Diffraction-viewer-feature-suggestions](https://github.com/mce2021/mce2021.github.io/wiki/Diffraction-viewer-feature-suggestions)
    * Prepare a form for a wider survey
* Your suggestions

## Notes

### A modular diffraction viewer

Martin Fuchs, agenda and summary from last meeting: Try to work out a modular approach to collaborate on a diffraction viewer. Michel's suggestion for modules / layers was an import layer, a transport / transformation layer, and a rendering layer. Can we agree on a layer model? And can we work towards interfaces? Are there standards we should use? Do existing applications have components that already would work as a layer / module? Second "half" of the meeting to compile a feature list to be passed around in a survey.

Michel Fodje on layer concept

* Different use cases / expectations  - Display images during data analysis, display images during data acquisition at the beamline, difficult to achieve in one tool
* Input layer: input are diffraction images or streams. Output is header information or metadata, and image arrays. Metadata formats could be JSON or MessagePack. Array standards TBD
* Application / analysis layer: Work with data from input layer, introspection of metadata, visualization, data analysis, file format conversion. Could use information from the input layer, or input from external software. Has to generate structured, standardized output to the display layer - arrays, overlays, images (tiff, png, …), annotations.
* Display layer would just display what was provided by the application layer. Is it for desktop or for web, ....

Herbert Bernstein - Programmer's view of a framework: There is a lower level set of decisions to make, before we can get to the layers: OO vs procedural? Will we have an internal standard database? If these are decided, things become easier. E.g. database import/export. Transformations would transform one db object into another. Rendering becomes an aspect of export. The OO model makes this easier, while the code would be simpler in a procedural application. Compare to Pymol, successful using OO. Consider an internal database in one format.

MFo: Not thinking about one application, but about services that communicate with each other. Potentially developed in different languages.

Peter Keller: Visualization and display - think beyond the simple case of an image as a 2D display of information. Consider the reciprocal space view of staraniso, e.g. with curved detector surface projected into it. Would be nice to facilitate going beyond rectangular 2D image display.

MFu: Mini summary. Input layer may be more straightforward, several input modules for different detectors, delivering numpy arrays? Or a database format HB just mentioned? How easy would it be to define the input to the display layer?

Graeme Winter: Import layer - instead of a bunch of modules, have a specification and have the input layer present a view of the data coming from the beamline. Read data from whatever the local format is, and present it to the viewer as standardized as possible. Read any data, and provide API to it, close to NXMX, or imageCIF, which is strongly documented. Standardized view of data incl the metadata. Metadata could also come from plugins.

MFo: Different request types from the input layer - Array data, all images that belong to a set, full dataset, vs just one image,  vs just a header, vs just part of a header. This is facilitated by separating the application layer from the input layer.

Aaron Brewster: Import step needs to be able to distinguish between a metadata read and a pixel read. Idea is that a metadata read is fast and returns a bunch of vectors where objects are in space, beam or time information, provide access to pixels but not read them. Q: What is the transformation layer?

MFo: Transformation/application layer should account for all the differences in what we're trying to do. For processing, read images, process them, and generate overlays like spot profiles to display with the images. This application could be a separate project. Two interfaces needed to this layer - how to get info from the files, and how to present info to the viewer. Whatever happens between those two interfaces is the application layer.

GW: Concrete implementation - What we're rendering is a sequence of bitmaps and vectors. Transformation layer is generating those vectors and bitmaps in a device agnostic manner. Could have a plugin to read processing results from XDS or DIALS to render those standardized vectors and bitmaps.

Need 3rd interface to the transformation layer to read information from processing packages. Need ability to add plugins for that, to not be hard coded to one application. Plugin would receive file location and return e.g. vectors.

MFu: We're finding more input channels - image data, metadata, and now processing results.

Attempt to map to our different use cases. Example from our beamline - feed triggers from DAQ program (LSDC) to albula, telling it which images to display. With the new application, we now need an input layer to read images from disk, to some numpy arrays, have preloaded metadata about beam center etc, in transformation layer add e.g. resolution rings, eventually output to our GUI framework, PyQt in our case. This represents one implementation of a diffraction viewer for viewing during data collection. If we have fast processing results, we could add these.

Different application, e.g. Astex example looking at images during post processing - viewing after collection, display more processing results, view quickly possibly with lower resolution.

MFo: Independence of development projects is important. Careful not to interrupt existing projects with different funding and time scales. Consider migration options to allow projects to adapt to new standards over time. 

MFu: Try to use as many existing interfaces as there already are. This info could be added to the existing projects listed in the Github wiki. Describe the interfaces between the layers as much as your project can be mapped onto this picture.

How much are people boxed in already? Can the existing applications adapt to this layer scheme without breaking the application?

AB: Personally - reprogramming large chunks is on the table

GW: Agree for the case of DIALS. 

G was at Napari user meeting. Looks like a really good platform for basic image viewing. Quick answers to tricky questions. Good idea to pick applications developed elsewhere, as in not at one specific synchrotron.

Marcus Hanwell: Could help with top level layers. Question on where the divisions would be made and who develops what? Top level view vs minutiae. NSLS-II data science group could do a lot of work on the vis side of things. Focus on top level, loading 8/16/32 bit data, using openGL to apply colormaps etc, using Napari, VTK (Visualization ToolKit [https://vtk.org/](https://vtk.org/)) or similar, add annotations, stream to C++ or Python layer. Some low level decision to be made to achieve performance. How fast would one need to be? This type of work requires clear interface definition.

How to define back-and-forth (callbacks?) like click events?

MFu: We want to find and use contributors' strengths and have them contribute those components

HB: Speed matters! Where are the bottlenecks? Current and future data rates require every possible optimization. Minimize IO times? Minimize transformations?

AB: dxtbx (dials/dxtbx: Diffraction Experiment Toolbox, [https://github.com/dials/dxtbx](https://github.com/dials/dxtbx)): Strengths - On the import side it is a universal file reader. Read cbf, hdf5, smv, tiff, XFEL data types. Question may be speed.

GW and AB: dxtbx is a very good solution, but generates flex, not numpy arrays. Dials can convert between them without copying, so order 1 fast. Could dxtbx be turned into a numpy producer, that could also convert that to flex? Stay close to scipy, avoid close dependency on cctbx. Achieve something that is a standalone public API that could be used in DIALS and also independent. dx2 was planned for this. This approach would conserve domain knowledge.

MFu: Cross compatibility between modules?

AB: dxtbx creates internal JSON format that is not a standard in the larger community. To generate standard metadata might take more work. But dxtbx can already present things in an OO way using an API.

HB: Having a more modularized dxtbx is great and we should accept that kind offer. Any diffraction viewer should be able to handle any images that come through dxtbx.

GW: It will be Python! Not negotiable, haha. dxtbx data model is pretty good. Build pythonic structure which represents that data model. dxtbx adopted image CIF coord system and assumptions, we should keep that. dxtbx data model to describe beamlines.

HB: Since this is Python, it's OO and thereby interoperable to other OO languages. Strong vote for accepting dx2 for the input layer.

MFo: Likes dxtbx as first interface, we should accept it as first layer.

MFo, GW and AB: How to handle streams? Streams need to be consumed. But - this is not a problem of this layer - a higher level application could hand lower frequency images to input layer. An example of what is needed - datasets which are updating in real time, new data appears on disk. Feature request for an input channel No 4 - changing data (high on AB's list).

Max Burian: Albula v2. Had similar discussion with similar conclusions, possibly slightly different segmentation, but there is some flexibility. Dectris would like to see which structure the community suggests, and find out how they could contribute. Would like to have clear interfaces.

MFu: we want something that will also appeal to other techniques. There is a large MX focus, but we would like to be able to collaborate with non-MX communities, like other synchrotron groups.

MB: MX is more structured than other applications

MFo: To go across techniques, lower layers will likely differ, the interface to display layer is easier.

Gustavo Lima: Their use is more downstream, and their applications has mostly frontend requirements. If the numpy array is transformed on the backend and somehow transferred to the frontend, this is more than enough. User modifications can be done in frontend. Will be a JS library? Server side - AJAX calls, ...

MFu: Client/server? Qt, web, …? There should be flexibility.

Richard Gildea: Desktop and web - there is a need for both. For a desktop application, one would need a very good reason not to use Napari. Web base application to integrate in Synchweb, … etc

MFu: Think from both sides - what would we do if we started fresh? And what existing applications and their interfaces can we find that we can use or should be compatible to? What work would be needed to line up existing applications with the diffraction viewer scheme? We need reliable interfaces to enable contributors to work on their module without constantly having to talk to other groups.

MFo: It's best to decide as late as possible. Get to know the details by trying things out. Produce code and try things out (rapid prototyping)? Think about picking first components and try to make them work together. E.g. dxtbx for input, Napari for visualization, what would be a good first candidate for a transport layer? Write a quick transport layer. Just to see what works.

GW: Suggests to try and write a few of those prototypes until the next meeting. G would offer to contribute one based on dxtbx and Napari (?) 

GL: Make option to use compression for long term storage, subsampling, e.g. Synchweb is doing sth like that. (MFu - would this be an export from the transformation layer?)

Transport layer export to rendering: pixels and vectors

HB: Use a format that doesn't require transformations between input and rendering or else the format would be infinitely slow.

AB: Agreed, transformation layer should not write pixels to disk.

HB: There needs to be a decision on what the data layout for rendering is.

MHa: BNL new project "Tiled": Python server to stream files on disk, access binary streams, expose Databroker data using a RESTful API but it can also work on a directory filled with files such as TIFFs, HDFs, etc. Developing GUIs for looking at these. Diffraction is one application. Live mode to poll what are latest files is possible. It abstracts away difference between files and acquired data in Databroker. Pure python data server that does binary numpy arrays with APIs for slicing, IO, etc. Backend technology for and ends on the web space and the desktop space. Strong client-server distinction where this is the server piece. NSLS-II will use more client-server.

MFo: Client / server and single application are not mutually exclusive

MHa: Dask

Marcus Oscarsson on Braggy (by mail)

What we currently are using and what other also would benefit from is:

* Standardized structure for image header data: We convert cbf and HDF5 header/meta data to what we call a Braggy header (this header is for the moment quite limited to our application)
* An abstraction that provides a common way to browse "container formats" like the HDF5. We consider the file system itself as being a "container format". Like this we provide a abstraction that gives us the possibility to browse data from HDF5 files or the filesystem.
* An abstraction that gives us the data on a common format once a file or HDF5 "entry" have been selected.
* A functionality that gives us the possibility to listen to changes on the filesystem so that we can provide a follow mode. We need this feature to be compatible with NFS which makes things a bit complicated/limited on the technical side.
* We are still experimenting with compression but our aim is to transfer data with LZ4 and bit-shuffle today its only LZ77 (gzip). So a module and abstraction providing compression would perhaps be useful. This is basically the abstractions that we are using today. We render everything with OpenGL (WebGL) so we try to transfer the data in a format (32 bit Float sent as 4 tuples of unsigned int's) that is as close as possible to format we use for rendering, that is perhaps a simplification that can be made in general.


#### Summary

Input layer

* dxtbx
* MFo: MXIO on pypi hdf5 cbf smv and tiff. Does not handle streams (streams are in another library). Would be happy to use dxtbx
* Albula 2: Focused on the Filewriter 2 system, would focus on Dectris specific formats. TBD whether an albula input layer could be provided to use with either translation and display layers.
* ESRF
    * h5web [https://github.com/silx-kit/h5web](https://github.com/silx-kit/h5web)
    * fabIO? [https://github.com/silx-kit/fabio](https://github.com/silx-kit/fabio) - CBF and Eiger formats.
* Please add ..

Interface, transport, application layers

* AB: Dials internal JSON layer. Description of metadata, vectors for detector and beam, pointer to pixels
    * NX reflections - Bragg reflection data, detector metadata and processing results
    * mmCIF as archival format, also used as transport between programs
    * One can use the in-memory dxtbx Python objects as a transportation mechanism to a rendering layer 
* Dectris waits for input from this discussion for albula 2
    * 30 Hz, no need to be faster
* MFo
    * Will be very application dependent
    * For applications - define what is handed over
* GB
    * Modest field of vision. Display frame by frame description ellipsoids, as pure annotation work. Generated by a simulation program, raytracing according to instrumentation metadata. Use case: viewing analysis results.
* Peter Keller
    * People don't look at images like they used to. Find ways to display more informative input to users. Re-instate data as a first class citizen
* MFo: When collecting at, say, 5ms, present merged frames

Vis/Rendering



* Desktop and web versions.
* Interactivity or separation between transport and display layer depends on use case
    * MFo: Mouse-over events to see pixel intensity, or Zooming will this happen within the widget or in the middle layer?
    * MH: there is not a lot of interesting stuff you can do if you hand over just images
    * There could be a movie player that just gets the images and e.g. uses graphics card
    * Line profile, background subtractions
* Data handover vs full API
* Napari is a candidate, how performant can it be?
* Braggy rendering layer?


### Features list

[https://github.com/mce2021/mce2021.github.io/wiki/Diffraction-viewer-feature-suggestions](https://github.com/mce2021/mce2021.github.io/wiki/Diffraction-viewer-feature-suggestions)

* Compile good use cases with easy to understand names
    * High speed real time viewer
    * Interface to be used during processing 
    * Post processing, post data collection interface

### Next meeting

Try for 4 weeks until next meeting to have a meet before Xmas.

Homework
* Complete features list
* Where does your project fit into a 3 layer scheme?
* Client/server discussion