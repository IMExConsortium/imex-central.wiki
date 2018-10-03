ImexCentral portal is a JAX-WS/Struts 2-based application. It uses Spring 2 framework for object creation and configuration. Additional JSON files are used to store run-time configurable settings. 

## Functional Modules

 * Publication Tracker
    * [wiki:PublicationTracker  Data Structures]
    * [wiki:PublicationTrackerGUI Interactive browser interface]
    * [wiki:PublicationTrackerWS Web Services]
 * [wiki:KeyAssigner Imex Key Assigner]

 * User Interactions
    * [wiki:MailNotifications Mail Notification Module] 

## Library/Module Dependence

Besides standard Java libraries, !ImexCentral utilizes a number of open source frameworks:

  * [http://www.springsource.org Spring 2] - inversion of control ([http://en.wikipedia.org/wiki/Inversion_of_Control IoC]) container, primarily used to manage the lifecycle of !ImexCentral objects
  * [http://struts.apache.org/2.x/index.html Struts 2] - a modular framework for creating Java web applications that utilizes  Model-View-Controller ([http://en.wikipedia.org/wiki/Model-view-controller MVC]) architecture
    * [https://jax-ws-commons.dev.java.net/spring jaxws-spring] -  a [http://struts.apache.org/2.x/index.html Struts 2] extension that provides means for management of [http://en.wikipedia.org/wiki/Java_API_for_XML_Web_Services jax-ws]-based Web Services
    * a number of third party utility modules, including:
       * [http://cwiki.apache.org/WW/json-plugin.html json-plugin] -http://www.json.org/ JSON] format serializer/deserializer
       * [http://tanesha.net/projects/recaptcha4j/ recaptcha4j] - a library providing access to [http://recaptcha.net/ recaptcha] anti-bot service
       

It also reuses a number of modules originally written as parts of the Dip Software project. 
These include:

 * User Management module
 * ACL Control module
 * Menu/Page module
 * Workflow Module
 