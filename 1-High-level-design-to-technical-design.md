

![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainpage-HighLevelHeader.png)


# 1. Main of purpose
The main purpose of this document is not to specify or describe the technical components of third parties such as osgi services or the eclipse injection mechanism, but mainly to describe that they are the technical components on which we will rely to develop the space-data application.The purpose not being to present the functional need.The space-data aplication will be mainly based on the eclipse framework. We will use third party libraries to allow us access to external applications. 


# 2. Organization of the document 
Each layer of the application will be presented on a page with the following sections:
- [x] The role of the layer 
- [x] The technical components that will be used
- [x] A sequence diagram showing the inputs and outputs of the layer 
- [x] Schema presenting the main plugins that will be developed
- [x] The functional description of these plug-ins
- [x] Some examples of implementation for a better understanding of mechanisms

# 3. High technical description 

![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainpage-HighLevelContent.png)

## 3.1. [ UI layer](https://github.com/lacherp/space-data-e4-doc/wiki/5-ui-layer)

    TBD

## 3.2. [ Command controler layer](https://github.com/lacherp/space-data-e4-doc/wiki/2-command-controler-layer)
The Control command part is the core of the space-data application. It will transport information from the UI layer to the module layer. It will mainly define the commands of the application, the implementation and scheduling of the commands, the starting of the modules and finally the management of the services injectable to the modules.

## 3.3. [ Module layer](https://github.com/lacherp/space-data-e4-doc/wiki/3-module-layer)

## 3.4. [ Infrastucture layer](https://github.com/lacherp/space-data-e4-doc/wiki/4-infrastructure-layer)
The infrastructure part will be composed of OSGI services overlaying third party libraries such as git, bitbucket, jira and will be injected in the module layer.

