# Getting started

## What is OpenFX ? 

OpenFX is a C programming language protocol designed to enable a host application and a plug-in (a shared library) to establish a communication in order to extend functionalities of the application. One of the reason it has been designed is for different vendors and software editors to share a common low-level protocol.
It has been primarily developed to enable developers to extend an imaging software with 2D image processing plug-ins, but the protocol is generic enough to be extended to any other type of application, such as audio processing, etc...
The protocol is cross-platform and should work with most existing operating systems.

## Who is maintaining OpenFX ? 

OpenFX is controlled by an association of software editors and open-source organizations. The main web-page is [http://openeffects.org](http://openeffects.org). Modifications and enhancements to OpenFX are reviewed by all members before being integrated to the common standard.

## Where can I find a plug-in programming guide?

 A good documentation has been written by Bruno Nicoletti [here](https://github.com/ofxa/openfx/blob/master/Guide/Doc/ofxProgrammingGuide.adoc)

## Where can I find a host programming guide? 

There is none at the moment, but an example implementation can be found on the official [Github repository](http://github.com/ofxa/openfx/tree/master/HostSupport/examples) of the OpenFX association

## How to I submit modifications to the OpenFX standard?

See the wiki entry [here](https://github.com/ofxa/openfx/wiki/Extending-OpenFX-Guidelines)

# Plug-in developer tips



# Host developer tips

## Suite struct declaration 

On the host application side if a function is unsupported in a suite, set it to NULL instead of adding the function pointer. 
A plug-in being used in such host may want to know before calling the actual function whether the function actually does something or if it is unimplemented, for example to hide some parameters or exclude some functionalities.
E.g:

      struct OfxTimeLineSuiteV1 gTimelineSuite = {
        TimeLineGetTime,
        NULL /*TimeLineGotoTime*/,
        TimeLineGetBounds
      };
		  
