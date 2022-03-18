|&nbsp;&nbsp;&nbsp;[Home](https://github.com/niall-thurrat/myhub/wiki/Home)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Next Page](https://github.com/niall-thurrat/myhub/wiki/S01-Task-1-Web-App-Architectures)&nbsp;&nbsp;&nbsp;|
<br/><br/>

----

**Table of Contents**
- [Intro](#intro)  
- [Layered architecture](#layered-architecture)  
      - [The pattern](#the-pattern)  
      - [The pros](#the-pros)  
      - [The cons](#the-cons)  
- [Event-driven architecture](#event-driven-architecture)  
      - [The pattern](#the-pattern-1)  
      - [The pros](#the-pros-1)  
      - [The cons](#the-cons-1)  
- [Microkernel (plug-in) architecture](#microkernel--plug-in--architecture)  
      - [The pattern](#the-pattern-2)  
      - [The pros](#the-pros-2)  
      - [The cons](#the-cons-2)  
- [Microservices architecture](#microservices-architecture)  
      - [The pattern](#the-pattern-3)  
      - [The pros](#the-pros-3)  
      - [The cons](#the-cons-3)  
- [Space-based (cloud) architecture](#space-based--cloud--architecture)  
      - [The pattern](#the-pattern-4)  
      - [The pros](#the-pros-4)  
      - [The cons](#the-cons-4)  
- [Reference List](#reference-list)  

<br/>

## Intro
This page gives a summary of the five web application architecture patterns that will be considered during this assignment ([A01](https://github.com/niall-thurrat/myhub/wiki/A01)) for use in the web application to be built for assignment [A02](https://github.com/niall-thurrat/myhub/wiki/A02).
<br/><br/>


## Layered architecture

According to Mark Richards [1, p.1], “the most common [software] architecture pattern is the layered architecture pattern.” He explains that this is probably because it closely matches the traditional IT communication and organizational structures found in most companies, making it a natural choice for most business applications. 

##### The pattern

Richards informs us that components within the layered architecture pattern are organized into horizontal layers, each layer performing a specific role within the application [1, p.1]. Data typically enters the top presentation layer, usually some sort of UI, and works its way down each layer until it reaches the bottom, usually a database. All business logic should be handled in a business layer somewhere in the middle. Layers can be open, meaning that layers on either side of the open layer can directly pass data to each other without using the open layer in the middle. However, layers are usually closed meaning that data must be passed to them so that it can move onward to the next layer.  

##### The pros

Richards specifies ‘ease of development’ as one of the strengths of this architecture [1, p.9]. This is because it is so well known, easy to implement and most companies can easily assign roles to their programmers to work on specific layers in the architecture. Richards also names ‘testability’ as a strength of this architecture [1, p.9]. Peter Wayner [2] agrees and refers to ‘separation of concerns’ as an important aspect of this architecture which leads to, amongst other benefits, good testability, and easy role assignment to team members.

##### The cons

[2] explains that a caveat of this architecture is that it often leads to the architecture sinkhole anti-pattern which slows performance. [1, p.7] further explains that this is when a large percentage of data is passing through layers of the architecture with little or no logic performed.  Also, “source code can turn into a ‘big ball of mud’ if it is unorganized and the modules don’t have clear roles or relationships [2].” This architecture also often results in ‘monolithic deployment’, which means that even “small changes can require a complete redeployment of the application [2].”
<br/><br/>


## Event-driven architecture

This architecture is best used by programs that “spend most of their time waiting for something to happen [2]”. This includes apps that work directly with humans such as UIs, but it is also commonly found in areas like networks [2].

##### The pattern

[1, p.11] describes this architecture as a distributed asynchronous architecture pattern which is made up of highly decoupled, single-purpose event processing components that asynchronously receive and process events. There are 2 main topologies: the mediator topology and the broker topology [1, p.11]. The mediator topology has a central mediator that orchestrates events which is useful when events have multiple steps. The broker topology is used when you want to chain events together without the use of a central mediator which means that each event is typically handled by a single processor [1, p.14-16].

##### The pros

[1, p.18-19] specifies high scalability, performance, ease of deployment and agility as strengths of this architecture. “Scalability is naturally achieved in this pattern through highly independent and decoupled event processors [1, p.19].” High performance is generally achieved through its “ability to perform decoupled asynchronous operations [1, p.19].” It is easy to develop and deploy parts separately due to the decoupled nature of the event-processor components, although broker topology is typically easier to deploy than the mediator topology, “primarily because the event mediator component is somewhat tightly coupled to the event processors [1, p.19].”

##### The cons

[1, p.17-18] highlight one downside to this pattern which is that it “is a relatively complex pattern to implement, primarily due to its asynchronous distributed nature” [1, p.17] as well as “contract creation and the need for more advanced error handling conditions within the code for unresponsive event processors and failed brokers [1, p.19].” Developing a systemwide data structure for events can be complex when the events have very different needs [2]. It is also difficult to test due to its asynchronous nature and a specialized testing client or tool is required to generate events [1, p.19]. 
<br/><br/>


## Microkernel (plug-in) architecture

This architecture is ideal for product-based apps, particularly for products that will release additional features over time and want control over which users get which features [1, p.21].

##### The pattern

[1, p.21] explains that the architecture consists of a core application and additional application feature modules which plug-in to it. The core system traditionally contains only the minimal functionality required to make the system operational. The plug-in modules are stand-alone, independent components that contain specialized processing, additional features, and custom code that is meant to enhance or extend the core system to produce additional business capabilities.

##### The pros

[1, p.25-26] specifies general agility, ease of deployment, testability and performance as strengths of this architecture. Plug-in modules can be developed, deployed and tested in isolation. “The microkernel pattern does not naturally lend itself to high-performance apps but most applications built using the microkernel architecture pattern perform well because you can customize and streamline applications to only include the features you need [1, p.26].”

##### The cons

The main weaknesses of this architecture are that it is difficult to develop and it does not scale well [1, p.26]. 

> The microkernel architecture requires thoughtful design and contract governance, making it rather complex to implement. Contract versioning, internal plug-in registries, plug-in granularity, and the wide choices available for plug-in connectivity all contribute to the complexity involved with implementing this pattern [1, p.26].

Scalability is poor “because most implementations are product based and smaller in size” and are thus implemented as single units [1, p.26].
<br/><br/>


## Microservices architecture

The layered architecture pattern has traditionally been used to build business applications [1, p.7], but people have increasingly become more frustrated with it, “especially as more applications are being deployed to the cloud [3]”. Changes made to small parts of these ‘monolithic’ applications require that the entire monolith be rebuilt and deployed. “Over time it’s often hard to keep a good modular structure … [and] scaling requires scaling of the entire application rather than just those parts that require greater resources [3].” The microservices architecture addresses many of the problem that are associated with monolithic applications [3].

##### The pattern

[3] describes microservice architecture as a style that is “an approach to developing a single application as a suite of small services, each running in its own process and communicating with lightweight mechanisms … These services are built around business capabilities and independently deployable … There is a bare minimum of centralized management of these services, which may be written in different programming languages and use different data storage technologies [3].”  There are several common core concepts discussed by [1, p.27-29] that apply to this pattern. These include: ‘separately deployed units’, ‘service components’ and ‘distributed architecture’. 

##### The pros

‘Separately deployed units’ means that “each component of the microservices architecture is deployed as a separate unit, allowing for easier deployment through an effective and streamlined delivery pipeline, increased scalability, and a high degree of decoupling within your application [1, p.27].” ‘Service components’ “vary in granularity … [and] contain one or more modules that represent either a single-purpose function or an independent portion the app [1, p.27-28].” ‘Distributed architecture’ means that “all the components within the architecture are fully decoupled from one other and accessed through some sort of remote access protocol [1, p.28].” These concepts help this architecture to achieve good agility, ease of deployment, testability, scalability and ease of development [1, p.34-35]. 

##### The cons

Weaknesses of this pattern include low performance [1, p.35] and certain difficulties in development. While some apps can use this pattern and perform very well, in general performance is low because services are distributed [1, p.35]. It is also very important to find the right level of granularity for the microservices. If they are too fine grained then service orchestration requirements may make the pattern overly complex and expensive, while making services too course grained may lose the pattern’s benefits, e.g. ease of deployment, scalability, testability and loose coupling [1, p.32].
<br/><br/>


## Space-based (cloud) architecture

According to [1, p.38]: 

> The space-based architecture pattern is specifically designed to address and solve scalability and concurrency issues. Solving the extreme and variable scalability issue architecturally is often a better approach than trying to scale out a database or retrofit caching technologies into a non-scalable architecture.

##### The pattern

This pattern achieves high scalability by removing the central database and using in-memory data grids instead [1, p.38]. “Application data is kept in-memory and replicated among all the active processing units. Processing units can be dynamically started up and shut down as user load increases and decreases [1, p.38]”, thereby providing near-infinite scalability within the application. “There are two primary components within this architecture pattern: a processing unit and virtualized middleware [1, p.38].” The processing-unit component contains the application components, including web-based components as well as backend business logic. The virtualized-middleware component contains components that control, amongst other things, data synchronization, request handling and process-unit deployment [1, p.38-39].

##### The pros

According to [1, p.43-44), the strengths of this architecture include good scalability, performance and overall agility. High scalability is mainly achieved because “there is little or no dependency on a centralized database [1, p.44].” “High performance is achieved through the in-memory data access and caching mechanisms build into this pattern [1, p.44].” Applications “created using this pattern generally respond well to coding changes due to their small size and the dynamic nature of the pattern [1, p.43].”

##### The cons

One weakness of this pattern is that it is difficult to develop [1, p.44]. Sophisticated caching and in-memory data grid products make this pattern complex to develop … [and] special care must be taken to make sure nothing in the source code impacts performance and scalability [1, p.44].” Testability can also be difficult as “achieving very high user loads in a test environment to test scalability is both expensive and time consuming [1, p.44].”
<br/><br/>

## Reference List

[1]&nbsp;&nbsp;&nbsp;	M. Richards, Software Architecture Patterns. Sebastopol, CA: O’Reilly Media Inc., 2015. 

[2]&nbsp;&nbsp;&nbsp;	P. Wayner, “The top 5 software architecture patterns: How to make the right choice,” techbeacon.com, Apr. 11, 2016. [Online]. Available: https://techbeacon.com/app-dev-testing/top-5-software-architecture-patterns-how-make-right-choice. [Accessed Feb. 4, 2021]. 

[3]&nbsp;&nbsp;&nbsp;	J. Lewis and M. Fowler, “Microservices: a definition of this new architectural term,” martinfowler.com, Mar. 25, 2014. [Online]. Available: https://www.martinfowler.com/articles/microservices.html. [Accessed Feb. 4, 2021].


<br/><br/>
|&nbsp;&nbsp;&nbsp;[Home](https://github.com/niall-thurrat/myhub/wiki/Home)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Next Page](https://github.com/niall-thurrat/myhub/wiki/S01-Task-1-Web-App-Architectures)&nbsp;&nbsp;&nbsp;|