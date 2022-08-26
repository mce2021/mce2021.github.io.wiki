## MCE2021 Diffraction Viewer meeting
_2022-05-06, time 11 AM NY time_

### Links

* [Google Form: Your Dream Diffraction Viewer](https://docs.google.com/forms/d/1fBKTZPv5fT8fLTtk21nvtM2-nLSF-ga-QtJWzqnNymU/edit) 

### Agenda

[https://github.com/mce2021/mce2021.github.io/wiki/2022-05-06-Diffraction-viewer-meeting-minutes](https://github.com/mce2021/mce2021.github.io/wiki/2022-05-06-Diffraction-viewer-meeting-minutes)

1. Project updates
2. Input layer API
3. If time - implementation of processing plugins


## Transcript

### Project updates

Max Burian, Dectris: Not many news since last meetings, no internal kickoff yet.

David Waterman, STFC: Dials developer, worked with Dials image viewer. Prev Chan-Zuckerberg application for developing web based image viewer, not successful. With David M, plans for Neutron TOF data reduction, make sure GUI developments will be compatible with the new viewer framework.

David Mcdonagh, STFC: Visualization - looking at 3D data, recip lattice viewer is useful, here there is histogram assigned to each pixel. Users require interactivity to tailor the viewer to visualize their data.

Aaron Brewster: Comment on interactivity: They use viewer to overlay processing results onto data to see e.g. if it lines up. But also use viewer for calibration purposes, e.g. beam center, tilt, diff pattern fit.

MFu: Earlier discussion on use cases. Need to cover the use cases. AB: Have a Wiki page on the use cases. MFu: Update: Made Wiki page - [[Use cases|Use cases]]

Daniele de Sanctis: Braggy deployed for users. Bug fixing and feature additions. Positive user feedback. MFu: How much are you and other active projects able to stay compatible

Michel Fodje: Improved streaming from Eiger detector. ZeroMQ for data analysis and visualization, had to change proxying from pull/push to pub/sub system, working well.

Nicholas Devenish, David Aragao: No news, normal "motivational" user feedback.

Graeme Winter: Suggests Something-Something-Python-Something-Napari should become the basis of the image viewer. DavidW did a Dials reciprocal lattice viewer in Napari. Image viewer framework should be the basis. Summary of active projects, not one tool will fit all environments.

Gerard Bricogne, Claus Flensburg: Sustained interest, busy connecting GPL workflow to various beamlines.

Jun Aishima: No news.

Marina Nikolova (via chat):  Currently not doing anything. We are very happy with adxv. One user just commented: "there 2 things that should not change at the beamlines: adxv and coot". Discussion about Coot 1.0 features and feedback.


### Interfaces

MFu mini wrapup from last time: Agreements to start with "low hanging fruit'', use existing standards: NXmx for image descriptions, and metadata. dxtbx was used in Napari Dials viewer as input layer, and for transforming from experiment space to image space and could be a standard, or a template for a standard.

Input layer has to contain some transformations, to cover different detector and experiment configurations, as shown by Aaron in some slides. Question now, when defining APIs between layers of an application, will this be between an image reading layer and a middle layer, and a second API between the middle layer and the frontend, or just between an input plus transformation layer and whatever the frontend is.

Michel Fodje: Suggestion to work on a lean API, concern that NXmx can cause a heavy application.

MFu: Pick up discussion from where we left off last time; contrast to strategy to develop broad NXmx style API and applications implement only parts depending on use case.

Nick Devenish: Agrees that attempt to cover all use cases would lead to a complicated image viewer. Else focus on doing core parts best, but then work is pushed to plugin developers for other use cases.

Herbert Bernstein: Adxv is successful because it adopted all of cbf before it was even final. Able to read images from all new detectors. Obtain future-detector capabilities by supporting all of the specification, while it may not all have to be used immediately.

Max Burian: Just because you support a standard doesn't mean all of the data has to be transferred all of the time. It's just a guideline, can design input layer so it can be used with a minimal input.

Aaron Brewster: dxtbx is a library ([https://dials.github.io/documentation/library_reference/dxtbx/index.html](https://dials.github.io/documentation/library_reference/dxtbx/index.html)) , available via conda, as intermediate layer. Designed to read different image formats. Also has API that simplifies all data to a set of interfaces that allows downstream applications to do universal actions.

AB: dxtbx demo: \
Example: Jungfrau 4M detector with irregular modules. Image display is complicated.

`In [1]: import dxtbx \
In [2]: img = dxtbx.load('r35_max.cbf') \
In [3]: detector = img.get_detector() \
In [4]: panel = detector[0] \
In [5]: print(panel) \
Panel: \
  name: ARRAY_PANEL_0 \
  ... \
  pixel_size:{0.1,0.1} \
  image_size: {192,176} \
  ... \
  origin: {-42.2646,-41.4824,-117.8} \
  distance: 117.827 \
  ... \
`This panel object has all the information to tell you where this image goes. This is the intermediated metadata layer that a downstream application would need to be able to use. If napari or albula had something that said render_image() and took an object that implemented these APIs including something like:


```
In [6]: img.get_raw_data()
<flex array data>
```


just returning numpy arrays, then you have a handshake.

GW: you agree with Herbert - dxtbx underlying data model relies on the imgCIF data model, which is a parent of NXmx.

AB: API simplifies underlying series of transformations

MFo: Final image is displayed on a flat screen that the users interact with - why do you need this level of complexity close to the interface where it is actually displayed? AB: For a single module, there is no complexity. No getting around the complexities of displaying diffraction data on the programmer's side. MFo: The API for the display can be much simpler once all transformations have been applied. AB: This sounds like a request for a get_simple_image() API function.

HB history lesson: E. F. Codd ([https://en.wikipedia.org/wiki/Edgar_F._Codd](https://en.wikipedia.org/wiki/Edgar_F._Codd)), relational databases: For all information you are storing, primary representation of needed data must be represented in minimal normalized form including all detail, else you will have horrible problems later. Therefore retain on the input side a faithful representation of the complexity of the problem, then define internally what is needed for an efficient  representation of the data on the output layer. That way both sides are satisfied. so keep NXmx, CBF, etc data model even if it won't be used immediately, to be ready when it's needed.

ND: Just displaying image is simple, complexity comes from displaying metadata, like reflection shapes or resolution rings. Or consider calibration uses. Difficult to draw the line between simple and complicated image viewer. Depends on use cases.

MFo: Not talking about representation of the data. Thinking about the interface to the viewer - closer to data representation, or closer to the image presentation on the screen.

Gerard Bricogne: How to bring everything into a common virtual plane, i.e. what the data would look like if collected by a perfectly planar detector. For transforming to reciprocal space for initial stab at indexing. This image after all mapping was done would be helpful for evaluating diffraction quality as well.

ND: With viewers using modern technologies, it's getting harder and harder to get things to reliably work over a remote X connection. Should we be giving up this possibility of that for future viewers? Has technical implications for the implementation. GW, ND helping MFu understand: X is going away (e.g. replaced by Wayland). So instead use web applications, or give up on the idea of running this remotely.

Question of X and the future - pick up next meeting.

MFu: Interface discussion: Dials team working on napari based viewer, Dectris working on albula, Braggy, MXDC, how to come up with definitions that make these projects interoperable. How to get to an API that allows this?

AB: Nothing special about the dxtbx implementation, the focus is on the API - get_detector(), get_beam(), … and helper functions get_resolution_at_pixel() . This API has been collectively designed and published by the community. dxtbx can be used as a reference example, and improved.

MFo: Asking for a higher level interface, simplified for visualization. Not as an either-or alternative, but this interface should be defined in addition to a full NXmx/dxtbx interface.

MFu: Understand discussion to be where in the layer view of things (from data storage to display) to define interfaces. Is MFo making a performance, or a code complexity argument?

MFo: Complexity argument. You want to have the complexity at the right level. Don't want all the vectors for an application that just displays the image

GW: You can either displays pixels as rectangular array, and migrate any overlays to correspond to that (e.g. adxv and others do that). Or you can take the approach (AB showed) that the image viewer explains something that looks like the physical world in which the detector sits (i.e. also show imperfections). Physical view vs array view. Users often ask for the array view.

MFu: For a regular detector, the 2 scenarios are almost indistinguishable? So two viewpoint may not be a problem

GW: Not a problem until you look at individual modules. For Pilatus or Eiger, modules come close to sub-pixel precision, but after module exchanges, small deviations can still be detected. But users usually mostly care about learning about the useful resolution of a crystal, i.e. want to see resolution rings. For instrument calibration, e.g. at XFELs, physical view is important. Keep NXmx specification, but hide from users.

MB: "Complexity where needed" - great if written for one beamline. For different beamlines, the right solutions may not be compatible with each other. What simplifications can be made that fit 80-90% of the use cases, and still allow for collaboration? We should aim for the biggest community overlap. Possibility to write specific modules for cases where specific needs require them.

AB: Screen share of previous Jungfrau image, with powder rings overlayed. No way around this complexity for cases like this. The need to draw overlays that take into account the physical geometry of the experiment.

MFu: In search of an API that lets us simply ignore the complexity if we don't need it.

AB: API for a different data file (in chat). \
`det.calib() \
[4:185:388] \
det.image() \
1000x100 \
`Michel's case of a simple use case would be served by the second API function.

MFo: If targeting a numpy array instead of a screen, you could still do all transformations. These transformations could exist outside a viewer before the visualization happens. API for presentation, higher level. MFu: Would you also represent the white space between the modules as pixels? MFo: yes. MFu: Plugins that generate overlays would have to happen upstream? MFo: yes

MFu: Question on which level we should define the interfaces. Need some closer to data input, and also closer to screen rendering. Where these interfaces will be is connected to at which level plugins would connect. How would plugins work? How will plugins be defined. also for different fields? Important also to make maximum use of previous work by other groups.

Agreements: \
NXmx is a standard data model \
dxtbx API would be a good candidate for standard API

* Generated by Sphinx: \
 https://dials.github.io/documentation/library_reference/dxtbx/index.html

AB: Working group can provide recommendations \
White paper can suggest to develop for an API, and suggest that this API will be maintained. \
Suggestion from HB to provide a UML description of the dxtbx API, AB will work with DIALS colleagues on this

Homework: Use cases that have been suggested

GB: Created an automated expert data collection workflow for MX. Peter Keller produced abstract beamline interface captured in a UML diagram. Covers all instrumental actions that a beamline can perform for a scientific experiment. Implemented at P14 at PETRA, ID30B and MASSIF1 at ESRF, and PX2 at SOLEIL. From UML diagrams, can get automatic code generation in a language of choice.

Use cases

* Display frames in (as) real time (as possible) during experiment
  * Including overlays?
* Inspect a dataset after acquisition
  * Browse a series of frames
  * Compare frames
* Show processing results after experiment
* Calibration of beamline, endstation, and detector components

See Wiki page: [[Use cases|Use cases]]