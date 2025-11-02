![fosforo logo](https://github.com/jmcastelo/fosforo/blob/master/icons/logo.png)

# Welcome to the **fósforo** wiki!

On these pages you will find information related to **fósforo** and its original source of inspiration: _video_ _feedback_.

## What is video feedback?

Imagine you had a video camera and a television, connected in such a way that the television displays what the camera is capturing. If you pointed the camera directly to the television, what would the television display? Actually you would have built a video feedback loop. Depending on parameters like the camera zoom, different kind of images would result. For instance, you could see a television containing a smaller television, containing in turn another television, and so on...

A video feedback loop is a system that processes images iteratively. Given an initial image displayed on the television, the camera captures it and modifies it adjusting things like its brightness, contrast or colors. Then the signal is transferred to the television, which can modify it in turn. Once the signal is converted into an image and the pixels on the screen are displaying it, a single iteration has happened and the process repeats.

## What is **fósforo**?

It is an interactive tool to simulate video feedback. It does not restrict itself to two image processing elements (camera and television), but tries to be more flexible by giving the user the possibility to select operations and connect them as the user wants. An operation can be thought of as a kind of image filter, which processes an input image and produces a modified output image. These operations are represented by _nodes_ in a graph. The connections are represented by the _edges_ of the graph and are unidirectional. Multiple inputs and outputs to a node are possible.

So the image-processing flow runs through the graph from node to node, each input image being processed in each node before the output image is passed to the next one. Each graph of connected nodes represents a unique video feedback system and the user can configure it as desired, adding image operations and connecting them between each other, possibly forming loops.

## Current state of the project

**Fósforo** is yet in a premature alpha version, so it is being actively developed. You are encouraged to try it! At the moment you must clone its repository or download it, and compile it yourself to be able to play with it. Pre-compiled binaries ready to be run will be released in the future.

## Technical data

**Fósforo** is written in C++. We have used the [Qt6](https://doc.qt.io/) libraries for the GUI and [libremidi](https://github.com/celtera/libremidi) for the MIDI interaction. As for the image-processing part, we use [OpenGL](https://wikis.khronos.org/opengl/) and its [GLSL](https://wikis.khronos.org/opengl/OpenGL_Shading_Language) language to code each operation.

## Bibliography and links

"Gödel, Escher, Bach: an Eternal Golden Braid", Douglas R. Hofstadter.

## License

This software is open source and available under the GPLv3 License.