ImexCentral portal is a JAX-WS/Struts 2-based application. It uses Spring 2 framework for object creation and configuration. Additional JSON files are used to store run-time configurable settings. 

## Functional Modules

 * Publication Tracker
    * [[Data Structures|PublicationTracker:DataStructures]]
    * [[User Interface| PublicationTracker:GUI]]
    * [[WebServices|PublicationTracker:WebServices]]
 * [[Key Assigner|Imex Key Assigner]]

 * User Interactions
    * [[Watch List|WatchList]]
    * [[Mail Notifications|MailNotifications]] 

## Library/Module Dependence

Besides standard Java libraries, _ImexCentral_ utilizes a number of open source frameworks:

  * [Spring 2](http://www.springsource.org) - inversion of control ([http://en.wikipedia.org/wiki/Inversion_of_Control IoC]) container, primarily used to manage the lifecycle of _ImexCentral_ objects
  * [Struts 2](http://struts.apache.org/2.x/index.html) - a modular framework for creating Java web applications that utilizes  Model-View-Controller [MVC]([http://en.wikipedia.org/wiki/Model-view-controller) architecture
  * [Apache CXF](https://cxf.apache.org/) -  a framework that provides means for management of [JAX-WS](https://en.wikipedia.org/wiki/Java_API_for_XML_Web_Services)- and [JAX-RS](https://en.wikipedia.org/wiki/Java_API_for_RESTful_Web_Services)-based Web Services
  * [org.json](https://www.JSON.org/) - [JSON](https://www.json.org/) format serializer/deserializer framework
       
and a number of third party, open-source utility modules.

_ImexCentral_  also reuses several modules originally written as parts of the software supporting the DIP Database. 
These include:

 * User Management module
 * ACL Control module
 * Menu/Page module
 * Workflow Module
 
Access to _ImexCentral_  accounts is protected by [recaptcha](https://developers.google.com/recaptcha) anti-bot service.

