# MCE2021 Diff Viewer working group 2021-09-27

## Agenda

* Presentations
* Discussion
    * Use cases and MVP
    * Specs and architecture
    * Existing proj vs from scratch
* Work plan

## Presentations

* adxv, Andrew
* albula, Max
* [Braggy, Marcus](https://brookhavenlab-my.sharepoint.com/:b:/g/personal/mfuchs_bnl_gov/EXeParU4MKFHjf6qbzBMVokBdxM7lb3uKFPSUguvYbbvOA?e=pigg93)
* Dials, Richard
* Astex difrata, Gustavo
* gpx2, Gerard
* Napari, Graeme
* streamvis, Ivan
* MXDC, Michel

## Discussion

Recording available from [BNL Onedrive](https://brookhavenlab-my.sharepoint.com/:v:/g/personal/mfuchs_bnl_gov/EWnXBdnBzllGtDdWWzcjNf0BfUdnUjkIPyVfhSHQ4xpf5Q?e=YjEcaa)



* Use cases - from remote daq at BL to data browsing afterwards to data processing interface
* What is a Minimum Viable Product?
* Michel: Open to use library, cannot use Qt native app
* Gerard: Consider instrument-derived metadata, standardization; connection to HDRMX
* Graeme
    * avoid overlap with HDRMX tasks, have this as a long term goal
    * Since there are many different DAQ applications, focus on modularization
* Beamline metadata needs to be available to the viewer, be correct, it's the job of the BLS
* Tool should have crystallography specific features, but be open to all disciplines. Find common grounds between application cases
* Modularization, architecture
    * Common set of shared  libraries
    * Web app vs desktop app
* Michel: 3 components in the application
    * Recognize and read images and associated metadata
    * Generate arrays that will be displayed
    * Display component
* Daniele: Use cases, tools needed
    * Visualisation of results on the fly
    * Facilitate life of remote users
    * Hit finding in serial MX
    * Direct summation of images
* Required features
    * Can there be a smallest number of tools that cover all use cases? Maybe not one, but 2?
    * Common ground can be empty set
    * Standard API
    * Start from list of functionalities of existing packages, look for overlaps
* Martin: try to summarize tools' main focus
    * ESRF: Beamline driven, need web interface
    * PSI: Performance, throughput for XFEL app, close to hardware, modular
    * Dectris: Application to go with the detectors, user needs, open source orientation
    * adxv: Interest in user requirements, interest in ease of use. What is a new application delivering? Consider a library
    * MXDC, MXLive: Cover live viewing and post DAQ browsing
    * GPh: Display as much crystallographic information with the images, as early as possible
    * Dials: Viewer v.20 wanted, display processing results
    * Astex: Browse collected data
* Herbert
    * PyMol as a learning experience. Adopt modularity, plugin mechanism. Make an oversight non-fatal.
    * Target user communities. E.g. beamline scientists. Through modules, broaden audience
* Michel
    * Modules - define communication, then benefit from shared components
    * Image reading library
    * dxtbx ties into that project
* Gerard
    * hard to untie images from the detector (curved (I23), modules at angle (XFEL) )
    * Need representation of detector geometry
* Michel
    * Transformation to happen on the library level directly after reading
* Max: albula plugin plans
    * Different communities (MX, SAXS, …)
    * Shared base version, extend through plugins
    * Visualization tool and rendering tool are 2 different pair of shoes, in particular in performance requirements
* Graeme
    * We want something like dxtbx without being tied into dxtbx
    * Can adopt its coordinate system
    * Can we agree on numpy arrays
    * Display to users
* Ivan
    * Define protocol, not implementation. Easier to agree on
    * Avoid diverging branches
* Marcus O, Daniele
    * Interested in collaboration, willing to share
    * MIT license
    * How to govern this collaboration here, how to avoid divergences
    * Decision should be made that there is a collaborations, what would be the terms to join
    * Braggy should replace adxv/albula for some limited use cases - complete MXCuBE3 user experience, performant across the web
    * Would need more formal collaboration, complicated governance
    * Official collaboration with Braggy may be overkill, consider something informal
    * How to work with limited resources?
    * Image display is very specific, but interested in set of tools/libraries/backend for handling reading of header data etc
    * Support modular approach
    * Let's work towards a crystallographic image visualization
* Gerard
    * How well is everyone aware of others' softwares?
    * Can you comment on which components you like a lot in others' codes
    * What is a desirable implementation of a desirable feature?
* Martin
    * Integration with data acquisition tools
    * What contributions would each of the projects benefit from 
* Graeme
    * Need to keep this flyweight like a github repo
    * No management committees, etc - difficult to arrange with home institution
    * Compact statement of a starting point: Python API, backend survey, array format, coordinate system.
    * Separate web view from underlying expensive crystallographic layer
    * Keep it pragmatic
* Gerard
    * 1986 EEC workshop - survey, leading to building on top of Jim Pflugraths madness program, leading to d*trek
    * Can we do a mutual cross examination
* Graeme
    * Does someone have a good starting point?
    * albula, adxv, braggy, streamvis, MXDC
* Michel
    * If we describe the interfaces, we don't need one tool
    * Then each of use can work in our ecosystems, and community can pick components
    * Licensing needs to be permissible enough
* Martin: Which APIs need to be defined?
* Michel, Graeme
    * Reading diffraction data in a standard way
    * Python/Numpy arrays
    * Metadata issue: Find mapping from image formats (imgCIF, NXmx, ..) into Numpy array
    * Representation not of just images, but of datasets
* Daniele, Michel, Graeme
    * Should also cover live representation, Ivan's mention of zmq
    * If interface is clear, image viewer can handle streams or file datasets
* Gerard, Michel, Gerard
    * Also support complex instruments, e.g. P12M, CS-PAD
    * Transformation onto flat display, when to apply corrections? Back end vs front end
    * Overlay data would get modified

## Homework

1. What interfaces do the developers use, where do they want standardization?
2. Survey to beamline scientists, what features do they use / need? Set of questions to go in a survey - Features, essential tools to integrate, which software should a viewer connect to ?
3. What do developers like in others' tools? Where do they see others' tools as a basis for development?

## Work plan

* Next meeting in ~4 weeks?
* Please send slides
* ACA standardization session