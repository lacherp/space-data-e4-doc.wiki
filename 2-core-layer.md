![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainPageDiagram-CoreLayer-header.png)

# SUMMARY

* [1. Role of the layer](#1-role-of-the-layer)
* [2. Core layer plug-ins descriptions](#2-core-layer-plug-ins-descriptions)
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
The application layer will be the central core of the communication between the ui and module layers. It will mainly contain the plug-in allowing to start all the modules, receive commands from the ui layer and send them to the module layer services.
In the future, a spy plugin could be implemented to trace commands.



## 2. Core layer plug-ins descriptions

![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainPageDiagram-Corelayer-content1.png)

*   ### com.tas.space.data.e4.core.api : 
    This plug-in will expose the command sending service interface from the ui layer as well as the internal service interfaces implemented by the com.tas.space.data.core.orchestrator plug-in. 

*   ### com.tas.space.data.e4.core.annotation : 
    This plug-in will allow the module to define the entry point of the infrastructure, to allow its initialization.
    ```java
        @Documented
        @Retention(RUNTIME)
        @Target(METHOD)
        public @interface InitInfra
        {
            String name() default "";

            String entry() default "mainInfra";
        }
    ```
    This @InfraMain annotation will therefore be used in the infrastructure class of the module. The declaration of the infrastructure class will be done by the eclipse extensions mechanism.

*   ### com.tas.space.data.e4.core.extension : 
    This plug-in will allow the module to contribute to the extension by entering the name of the infrastructure class with its own initialization entry point.
    It will also allow the declaration of the services supported by the module and the command listening points .
    Note: The command listening points will be defined by the name of the service method to invoke. 

  ![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainPageDiagram-Corelayer-content2.png)


*   ### com.tas.space.data.e4.core.model : 

![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/spdcommandDiagram1.png)

![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/appcommandDiagram3.png)

This AppCommand is defined for any modules with mapping model

![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mappingDiagram1.png)

*   ### com.tas.space.data.e4.core.command : 
     this plug-in, a CommandRegistry addon will allow to store all the commands defined in the space data application with the mapping of module commands. The command sending service will also be implemented in this plugin.

*   ### com.tas.space.data.e4.core.orchestrator : 
    This plug-in, will consist of different services:
    *   An addon for loading ui commands and modules commands throught the eclipse application model and the command mapping model.
    *   A module infrastructure loading service
    *   A command routing service:


## 3. Sequences diagrams
In this section will discover the different operating sequences of the core layer.

![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainPageDiagram-SequanceCorelayer-initialization1.png)


![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainPageDiagram-SequanceCorelayer-sendcommand.png)

## 4. How to
In this section we will see how to design a command in the space-data application and it will be child's play.

























