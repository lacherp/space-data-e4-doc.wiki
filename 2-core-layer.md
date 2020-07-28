![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainPageDiagram-CoreLayer-header.png)

# SUMMARY

* [1. Role of the layer](#1-role-of-the-layer)
* [2. Core layer plugins descriptions](#2-core-layer-plugins-descriptions)
* [3. Sequences diagrams](#3-sequences-diagrams)
* [4. How to](#4-how-to)


## 1. Role of the layer
The core layer will be based on the eclipse application model for the definition of commands and the injection dependency mechanism for the transport of business data.
The core layer will be based on the eclipse application model for the definition of commands and the injection dependency mechanism for the transport of business data. This layer will also be divided into 3 layers as shown in the plugin dependency diagram below.
*  Interface layer :
Interface layer will be composed of plugins exposing service interfaces necessary to the functioning of the ui layer or will expose eclipse extensions to allow the module layer to contribute to it. In eclipse, a basic rule for building modular software systems is to avoid tight coupling between components. If components are tightly integrated, it becomes difficult to assemble the pieces into different configurations or to replace a component with a different implementation without causing a ripple of changes across the system.
Loose coupling in Eclipse is achieved partially through the mechanism of extensions and extension points. The simplest metaphor for describing extensions and extension points is electrical outlets. The outlet, or socket, is the extension point; the plug, or light bulb that connects to it, the extension. As with electric outlets, extension points come in a wide variety of shapes and sizes, and only the extensions that are designed for that particular extension point will fit.

*  Domain layer:
The domain layer will be mainly composed of emf plug-in modelling the commands of the spatial data application by extending the emf model of the eclipse framework. There will also be a plug-in to store  a commands registry  injected in the eclipse context.

*   application layer:




## 2. Core layer plugins descriptions

![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainPageDiagram-Corelayer-content1.png)

*   ### com.tas.space.data.e4.core.api : 

*   ### com.tas.space.data.e4.core.annotation : 

*   ### com.tas.space.data.e4.core.extension : 

*   ### com.tas.space.data.e4.core.model : 

*   ### com.tas.space.data.e4.core.command : 

*   ### com.tas.space.data.e4.core.orchestrator : 

## 3. Sequences diagrams
In this section will discover the different operating sequences of the core layer.

## 4. How to


























