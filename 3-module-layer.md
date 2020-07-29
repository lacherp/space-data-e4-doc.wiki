![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainPageDiagram-ModuleLayer-header.png)

# SUMMARY

- [SUMMARY](#summary)
  - [1. Role of the layer](#1-role-of-the-layer)
  - [2. Module layer plug-in description](#2-module-layer-plug-in-description)
    - [Plug-in package description](#plug-in-package-description)
  - [3. Sequences diagrams](#3-sequences-diagrams)



## 1. Role of the layer
The role of the module layer is to centralize the business code. 
It will be divided into 10 modules. Each of the modules will be composed of a plug-in processing the data of a specific domain.
The purpose here is not to specify the business domain, but simply to describe how a module works.

## 2. Module layer plug-in description
All modules will be composed of a plug-in respecting the following naming rule: com.tas.space.data.module.[module name]

### Plug-in package description
*   com.tas.space.data.module.[module name].domain :
*   com.tas.space.data.module.[module name].application
*   com.tas.space.data.module.[module name].infrastructure


In order to better understand the constitution of the plug-in module packages, we will take as an example the creation of a module named user.
 
plug-in name : com.tas.space.data.module.user
    
* com.tas.space.data.module.user.domain:  
The domain package will be made from an emf .ecore model

![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainPageDiagram-modulelayer-content.png)


* com.tas.space.data.module.user.infrasture:  
By convention, we will use as naming rule for the main class of the package: [Module name]Infra.class  

```java
public class UserInfra 
{
  
  /** store here all module services **/ 
  List<Service> internalservices = new LinkedList<>();

  /** store domain resource in cache **/ 
  Map<String,Object> domainCache = new ...;

  @InitInfra(entry="mainInfra" ,name="USER")
  public boolean mainInfra(IEclipseContext domainContext)
  {
    // create infrastructure repository
    ResourceSet rset= new ResourceSetImpl();
    
    logger.info("Initialize User Infra");
    
    try {

        // module configuration 
        Configuration configuration = domainContext.get("Configuration")
    
        // inject the domain Service Resource to the domainContext
        // Provisioning of the domain resource service for the UserApp class
        domainContext.set(DomainResouce.class,new DomainServiceResouce)


        // Initialize app services ( zero or more than one services can be Injected)
        AppApp service =(AppApp) ContextInjectionFactory.make(UserAppImpl.class, domainContext);
        internalservices.add(service);
 

        return true;
    }catch(InjectionException e) {
      logger.error(e);
    }
    return false;
    
  }
  
  @PreDestroy
  public void dispose()
  {
    // release here all datas resource and uninject 
    // all services here 
      
  }
  
}

public DomainServiceResouce extends Resource {

    public Resource loadDomain(){
            ...
            return resource.get...
    }

    public void saveDomain()
    {
        ...
    }

}

```
NB: The module Configuration interface will be used to define the execution environment of the module, e.g. the path to the resource files of the emf model).  
The @MainInfra annotation will allow the orchestrator to initialize the module after injection of the UserInfra class.

*   com.tas.space.data.module.user.application
    
    The application package will be composed of a class App that will be injected by the infrastructure and will listen to orders to be processed by its own services.
    The classes of services linked to the domain will also be implemented in this package or sub package  
    By convention, we will use as naming rule for the main class of the package: [Module name]AppImpl.class  

```java
        public class UserAppImpl implements UserApp {

            
            @Inject 
            IEclipseContext domainContext;
            
            @Inject
            DomainServiceService dss:

            @PostConstruct
            public void initApp()
            {
                
                // get externals services like gitService, jiraService,..
                // from the context
                GitService gitsrv = domainContext.get(GitService.class);
            
                
                // inject here in the domain resource from package infrastructure 
                domainContext.set("DOMAIN_RS",dss.getResource())
                
                // initialiaze userService with infra
                domainContext.set(UserService.class,new UserServiceImpl());
                
            }
            
            // listen to the AppCommand /getUserByName 
            @Inject
            @Optional
            @Named("/getUserByName")
            public void getUserByName(@Named("P_NAME") name)
            {
                // get the service here
                UserService us = domainContext.get(UserService.class);
                // call the service method
                User userData = us.getUserByName(name);
                //...do anything
                
                // set the command status....
                .....

                // set the command response
                appCmd.getCommandResponse().set(userData);
                
            }
        
        }
         
        /**
        *
        * User Service class 
        *
        */ 
        public class UserServiceImpl implements UserService {

            @Inject
            @Named("DOMAIN_RS") drs;
        

            public User getUserByName(String name){
                      
                User us =  drs.getUsers().filter( u-> u.name.equals(name)).findFirst().orElse(null);  
                 if (...)
                
                return us;
            }

        }

        public interface UserService extends Service{

        }
```

How the module will be known to the orchestrator ?
Simply due to the extension point defined in the plug-in com.tas.space.data.core.extension
take a look at image below:
![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainPageDiagram-modulelayer-extensionpoint.png)


## 3. Sequences diagrams
![](https://github.com/lacherp/space-data-e4-doc/wiki/resources/mainPageDiagram-SequenceModulelayer-initialization.png)

