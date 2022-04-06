March 2nd at 11am NY time.

## Agenda

[https://github.com/mce2021/mce2021.github.io/wiki/2022-03-02-Diffraction-viewer-meeting-minutes](https://github.com/mce2021/mce2021.github.io/wiki/2022-03-02-Diffraction-viewer-meeting-minutes)



* Project updates
    * Graeme Winter, Nick Devenish: napari-viewer
    * Max Burian: Albula 2.0 plans
* What can this working group deliver? These can be interface definitions between modules/layers as we discussed, or a library of transforms and connections to processing packages. Or a minimal viewer?
* What effort is everyone able to contribute? This can include projects that are already planned but might become compatible to others by using a common interface.

In the last meeting we discussed how a layer model could work. Today's focus is on the interface between an input layer and application/rendering layer.


## Minutes / transcript


### Nick Devenish: napari-viewer

Nick Devenish: Presentation of napari-based image viewer using dxtbx, the DIALS image reading component, as backend. Many format classes for reading images, can be installed through conda forge. Napari community has been very welcoming and responsive.

Michel Fodje: Performance, compared to dials image viewer?

ND: faster, partly bc not much transforming before pushing image on screen, but e.g. contrast changes much faster by using shader buffers and the GPU.. Some caching makes back-and-forth quick, zooming is fast.

MFo: Contrast setting can be difficult for displaying first image? Does napari help?

ND: has auto contrast buttons, may need to be taught to ignore e.g. module gaps. By default, napari has many image viewer functions enabled.

Aaron Brewster: Code lines to go from zero to having an image on screen:


```
    # conda create -n test1 python=3.9
    # conda activate test1
    # conda install -c conda-forge cctbx dxtbx
    # python
    from matplotlib import pyplot as plt
    import dxtbx
    img = dxtbx.load('test.cbf')
    plt.imshow(img.get_raw_data().as_numpy_array())
    plt.show()
```


Martin Fuchs: Summary from Graeme's tests - Happy with napari. There were questions about the dxtbx performance? ND: Using flumpy to convert flex arrays to numpy arrays has made a great difference. This way one can keep the dxtbx strengths of supporting many image formats, and having all metadata available to the viewer.


### Max Burian: Albula 2.0 plans

Planning albula 2.0 for 1 year, project has a roadmap, starting now. Planned first version in summer / fall 2022. Will proceed with core development, have python API, interested in input from this group.

Albula 2.0 will be open source. Plan to use Rust ([https://www.rust-lang.org/](https://www.rust-lang.org/)) programming framework for reliability and stability. Feedback?

MFo: How easy is interfacing? MB: Easy with C, with python, it depends on the wrapper, which will be provided.

ND: Likes Rust. Wonders about popularity in programmer circles. MB: Plugin libraries can be in python.

MFo: Targeting OS community would be easier with python.

MFu: What is the plan to work with the OS community? MB: albula needs to cater to many different science fields. Will provide plugin interfaces, and sees most collaboration through this - extending functionality.

Herbert Bernstein: Coordinate with well-shared projects - phenix, ccp4, dials. Hook into this environment, work with an easy to collaborate and established community. Core language is not that important.

MB: Plan to define good interface and wrapper, this would be a great contribution from this group.

Gerard Bricogne: Can software development speed keep up with the speed with which new detectors come to market? MB: Sourcing long lived hardware components, new detector every 5 years, software updates every 6 months.

Justyna Wojdyla: What will albula 2.0 deliver? MB: First ver will be like v1.0, focused on efficient code and performance. Next depends on this working group's and the community's input. Extending plugin functionality is likely. JW: Code exchange? MB: Could be an external plugin repository. ND: Will you use the Rust Crates system? MB: Core version from Dectris, clear interface for plugins.


### MFu: Mini summary - choice of programming language not an important point. Want well defined interfaces between components. This forum can make a valuable contribution by defining good interfaces.


### What can this working group deliver?


### MFu: Minimum viable product has been shown by the Diamond group - dxtbx + napari image viewer.

Focus now on deciding which interfaces should be developed

Previous discussions about layer model: Clear need to define interface between input layer and and rest of application. Finding good interface between "transformation-layer" and "visualization layer" is more difficult, greatly depends on use case..

Which are the active projects driving the developments? Albula has to make decisions now, dials image viewer replacement using napari is ongoing and active here, Braggy is driven by ESRF beamlines requirements. Many facilities in ongoing development

What interface definitions should we focus on? The low hanging fruit for the working group seems to be the import layer, and the interface for processing plugins.

Gerard Bricogne: How much overlap is there between MX and other fields in their requirements for an image viewer? How much core functionality is shared between fields, vs a field-specific middle layer?

MB: MX is more advanced in having a complete description of the metadata in the gold standard. Every field wants to have a look at their images, MX wants to go a step further and put this into context. Therefore, albula working for MX will cover most other fields. Interface layer between data chunk and rendering part to provide image data and metadata. 

AB: There is a middle layer and there are underlying formats. Separate these conversations.

There is the gold standard (Bernstein et al. 2020, IUCrJ [https://doi.org/10.1107/S2052252520008672](https://doi.org/10.1107/S2052252520008672)) - NeXus format for specification of data and metadata for diffraction images. It is a good standard for an accurate description of diffraction experiments.

The difficult part is reading this data back. For a complicated experiment setup, abstract all this information into a programming language, API, that can then be used by SW developers.

AB Slides:



* Crystallographic models: Beam, detector model, scan/gonio, crystal model
* Experimental models: Mix these models into experiments, e.g. multiples scans around same axis, serial experiment, ..
* Convert to API, use this "middle layer" to write downstream applications

MFu, AB Q&A: Those models are the interfaces. I can take a library, point it at an HDF5 file for a Dectris detector image, and with 5 models for detectors, beam, crystal, etc, work with these to create an image layer for a viewer. Examples - where is the detector in 3D space, where is px 0,0 in 3D space, where is the beam intersection on detector to draw beam center. Turn experiment metadata into a universal model, e.g. of a detector. The API defines those common methods to use those models. Use UML style documentation ([https://www.uml.org/](https://www.uml.org/)) to describe this API.

MFo: Consider a subset of the available metadata, or maybe a transformation of what was just described for an image viewer. The context of what the user is looking at can be defined narrowly, and the metadata required to display that is a reduced set of the full experiment description. So a subset of NXmx can be used in the context of an image viewer.

AB: Want the API be able to give simple answers to questions that are complicated in their representation, so you can ask the more complicated questions if you need to. 

AB and HB: Use UML! Ensures the definitions can be used by everybody.

MB: Metadata layer - albula 2 will use filewriter system, committed to NXmx format ([https://manual.nexusformat.org/classes/applications/NXmx.html](https://manual.nexusformat.org/classes/applications/NXmx.html)). If e.g. interface layer provides data in a structure (e.g.  JSON) that contains attributes and classes defined in NXmx system, this would be processable by albula. Using these already established standards would get us far with low effort, low hanging fruit.

For image data, it's more tricky - passing 3600 16M images as numpy array is not a smart move. Consider virtual data sets, dask arrays. This is a more technical discussion.

MFu: Metadata discussion seems to be fairly clear. How about Graeme's "it has to be numpy arrays" from previous meetings? What does it mean in the context of the Rust discussion?

ND: It meant "if it's python it has to be numpy arrays". They're a python map to the structured set of data in memory. Whatever the underlying system, if it's vaguely representable in C or Fortran ordering, then you can wrap numpy on top of it.

AB: Numpy is the de facto standard for moving crystallographic data around. Many programmers with that background. For user uptake, you can have interfaces that quickly transform data into numpy arrays.

MB: Where do you draw the definition of a processing layer in terms of batch processing or single image processing? For single image, numpy array is clear choice. For batch processing, numpy at the low level, but more efficient way for processing image sets.

AB: Working with a huge amount of pixels in memory, numpy not ideal, but for moving images between programs, it's a good choice. Numpy array provide memory pointers. The ability to be proficient in another programming language will always be there.

MFo: For more than one image - what is the use case for a image viewer? Quick back and forth?

MB: E.g. pre-rendering of neighboring images. Also had requests for Z-stack processing, e.g. integration, over a region of interest. Would require loading of all images. If it should be numpy, this would be a good guideline to where the interface layer should be - at the single image level, not the image chunk level.

MFo: Agreed, multiple images could be closer to the display layer, likely in the same application. Input layer should be closer to the single image.

MFu: Could numpy arrays be used for interface definition?

AB: Numpy arrays would only get us halfways there. Array shape would need to be described by corresponding object model. The detector model, the API, could determine which array axis points along the fast or the slow dimension; 4D array data would need description of dimensions (e.g. panel array). Describe where the data is in space to transform it for display. Example: CSPAD data shape as it comes off the disk: N images, 64 panels, 185x192 pixels. Object layer is needed to relate positions and directions of the "weird" data. Object API needs to not only describe vectors in space, but map those vectors to pixels that were recorded.

ND: Can't preprocess how you project the panels. If you are not at the one extreme of the 2D immutable array detector, without the described model at the interface layer, you would take a lot of control away.

HB: Computers are slow and will remain slow compared to the ever faster detectors. Cannot work with full images most of the time. Therefore we need to work with panels or slices and keep the hooks that describe these. Interface layer has to do what Aaron is describing.

GB: Consider a diffraction image viewer in the context of a dataset. Metadata for that dataset, and processing parameters, spot shape characteristics. What display mechanism to show spot shapes, etc.

MFu: Very different use cases - show single image fast, show processing results later, ..

ND: To define an interface that supports this - where does the line get drawn? Some people need a lot of complicated metadata with their experiment. Does that mean without all this data it's useless? Or can one compromise somewhere in the middle? Do we need to design for the maximally complicated use case? Aim somewhere in the middle.

GB: some have nicely aligned detectors, others have unclear positions of complicated detectors. To go beyond visual representation, want to detect spots and index them to lift them into reciprocal space, into a common reciprocal space frame. As soon as we want to make use of them, have to go into 3D rec space. Need all the instrument specifications to do this. Image by itself is too simple.

MFu: How can we formulate the task in a way that it can be built up from low to higher complexity without excluding anything more complex?

MFo: Dealing with a single image does not mean to exclude complex modeling of experiment. Separation of concerns. Once concern is mapping 2D pixel map to 2D display. Other, lower level, concern is complex detector and experiment geometry mapping to a 2D surface. Solving one concern at the appropriate level makes it easier to tackle the other one.

MB: 2 groups of scientists - one wants to evaluate images, other wants to evaluate data. These 2 cases lead to different requirements. GB: Separation of concerns - make them as compatible as possible.

MFu: Compile all information that is available. Develop homework, minimum viable interface definition.

 MFo: What inputs are we talking about? Inputs for display or for analysis? MFu: Beamline scientist viewpoint. Experiment description, metadata, images

ND: Should we try to agree now, or individually determine "minimum viable"? MFu: Focus on the not-so-well-defined parts for the homework

First draft compilation of ingredients for a minimum viable interface, as input for API definitions.



* Metadata: Gold standard
* Image frames
    * numpy arrays
    * Image wedges
    * Scans
* Downstream processing, overlays
    * Types of overlays, dep on use cases
        * Beam center
        * Resolution rings
        * Found spots
        * Some defined (e.g. beam center), some derived (e.g. spots)
        * Justyna Wojdyla: plans to do this in real time
    * Pixel/memory space vs lab space vs picture space
        * Flat precise detectors, multi-panel detectors, special geometry detectors
        * AB: API to do the conversions and mappings would be useful. OpenGL.
    * These processes live in the middle layer
* Complicated vs simple detector geometries
* AB: A complicated API can be made simple through documentation
* MFo: Should the mapping for complex detector geometries happen in the input layer?