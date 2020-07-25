

![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainpage-HighLevelHeader.png)


# 1. Main of purpose
The main purpose of this document is not to specify or describe the technical components of third parties such as osgi services or the eclipse injection mechanism, but mainly to describe that they are the technical components on which we will rely to develop the space-data application.The purpose not being to present the functional need.The space-data aplication will be mainly based on the eclipse framework. We will use third party libraries to allow us access to external applications. 


# 2. Organization of the document 
Each layer of the application will be presented on a page with the following sections:
- [x] The role of the layer 
- [x] The technical components that will be used
- [x] Sequence diagram for representing the operation of this layer 
- [x] Schema presenting the main plugins that will be developed
- [x] The functional description of these plug-ins
- [x] Some examples of implementation for a better understanding of mechanisms

# 3. High technical description 

![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainpage-HighLevelContent2.png)

## 3.1. [ UI layer](https://github.com/lacherp/space-data-e4-doc/wiki/5-ui-layer)

    TBD

## 3.2. [ Core layer](https://github.com/lacherp/space-data-e4-doc/wiki/2-core-layer)
The core layer is the hub of the spatial data application. It will carry the information from the IU layer to the module layer. It will mainly define the commands of the application, the implementation and programming of the commands, the starting of the modules and finally the management of the services that will be injected in the module layer.
As shown in the diagram above, the core layer will mainly be composed of an EMF model extended from the Eclipse application model to define user commands, an Eclipse addon command register to store command information for the orchestrator.
We will implement a service allowing the execution of the modules and finally the orchestrator allowing the management and execution of the commands. 

## 3.3. [ Module layer](https://github.com/lacherp/space-data-e4-doc/wiki/3-module-layer)
The module layer will be based on the Domain Driven concept, a business-centric approach to software development through (technical) design models and conceptual models. To integrate this concept in the space-data application based on the eclipse framework, we will implement for each component of the module layer a business EMF model corresponding to the Domain of the concept, an application service model to manipulate the business data and an infrastructure to manage the resources related to the business data.


## 3.4. [ Infrastucture layer](https://github.com/lacherp/space-data-e4-doc/wiki/4-infrastructure-layer)
The infrastructure part will be composed of OSGI services overlaying third party libraries such as git, bitbucket, jira and will be injected in the module layer.

