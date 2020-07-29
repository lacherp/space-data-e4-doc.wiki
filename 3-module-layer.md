![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainPageDiagram-ModuleLayer-header.png)

# SUMMARY

* [1. Role of the layer](#1-role-of-the-layer)
* [2. Module layer plug-in description](#2-module-layer-plug-in-description)
* [3. Sequences diagrams](#3-sequences-diagrams)
* [4. How to](#4-how-to)



## 1. Role of the layer
The role of the module layer is to centralize the business code. 
It will be divided into 10 modules. Each of the modules will be composed of a plug-in processing the data of a specific domain.
The purpose here is not to specify the business domain, but simply to describe how a module works.

## 2. Module layer plug-in description
All modules will be composed of a plug-in respecting the following naming rule: com.tas.space.data.module.[module name]
### Plug-in package descrpition
*   com.tas.space.data.module.[module name].domain :
*   com.tas.space.data.module.[module name].application
*   com.tas.space.data.module.[module name].infrastructure


In order to better understand the constitution of the plug-in module packages, we will take as an example the creation of a module named user.
 
plug-in name : com.tas.space.data.module.user
    
    *   com.tas.space.data.module.user.domain :
        The domain package will be made from an emf .ecore model
![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainPageDiagram-modulelayer-content.png)




    *   com.tas.space.data.module.user.infrasture



    *   com.tas.space.data.module.user.application
    
        The application package will be composed of a class App that will be injected by the infrastructure and will listen to orders to be processed by its own services.
        The classes of services linked to the domain will also be implemented in this package or sub package. 
      
        ```java
        public class UserAppImpl implements UserApp {

            
            @Inject 
            IEclipseContext domainContext;
            
            @Inject
            DomainResousceService rss:

            @PostConstruct
            public void initApp()
            {
                
                // get externals services like gitService, jiraService,..
                // from the context
                GitService gitsrv = domainContext.get(GitService.class);
            
                
                // inject here in the domain resource from package infrastructure 
                domainContext.set("DOMAIN_RS",rss.getResource())
                
                // initialiaze userService with infra
                domainContext.set(UserService.class,new UserServiceImpl());
                
            }
            
            // listen to the AppCommand /getUserByName
            @Inject
            @Optional
            @Named("/getUserByName")
            public void getUserByName(AppCommand appCmd)
            {
                // get the service here
                UserService us = domainContext.get(UserService.class);
                // call the service method
                User userData = us.getUser(ppCmd.sparameter("P_NAME"));
                //...do anything
                
                // set the command status....
                .....

                // set the command response
                appCmd.getCommandResponse().set(userData);
                
                
            }
        
        }
         
         
        public class UserServiceImpl implements UserService {

            @Inject
            @Named("DOMAIN_RS") drs;
        

            public User getUserByName(String name){
                      
                User us =  drs.getUsers().filter( u-> u.name.equals(name)).findFirst().orElse(null);  
                 if (...)
                
                return us;
            }

        }
        ```



## 3. Sequences diagrams
