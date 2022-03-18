|&nbsp;&nbsp;&nbsp;[Home](https://github.com/niall-thurrat/myhub/wiki/Home)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Previous Page](https://github.com/niall-thurrat/myhub/wiki/S01-Task-1-Web-App-Architectures)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Next Page](https://github.com/niall-thurrat/myhub/wiki/S02-Task-1-Server-side-Web-App)&nbsp;&nbsp;&nbsp;|
<br/><br/>

----

**Table of Contents**  
- [Intro](#intro)  
- [Layered Architecture](#layered-architecture)  
  * [How it might look](#how-it-might-look)  
  * [The pros](#the-pros)  
  * [The cons](#the-cons)  
  * [Other Considerations](#other-considerations)  
- [Event-Driven Architecture](#event-driven-architecture)  
  * [How it might look](#how-it-might-look-1)  
  * [The pros](#the-pros-1)  
  * [The cons](#the-cons-1)  
- [Microkernel Architecture](#microkernel-architecture)  
  * [The cons](#the-cons-2)  
- [Microservices Architecture](#microservices-architecture)  
  * [The pros](#the-pros-2)  
  * [The cons](#the-cons-3)  
  * [Other considerations](#other-considerations)  
- [Space-based Architecture](#space-based-architecture)  
  * [The pros](#the-pros-3)  
  * [The cons](#the-cons-4)  
- [Final Selection](#final-selection)  
- [Reference List](#reference-list)  

<br/>

## Intro
This artifact shows the reasoning behind the architecture selection for my web application to be built in assignment [A02](https://github.com/niall-thurrat/myhub/wiki/A02). [Five architecture patterns](https://github.com/niall-thurrat/myhub/wiki/Architecture-Patterns) have been considered. Each architecture, discussed below, outlines any pros or cons I have associated with the architectures while taking the [requirements for A02](https://github.com/niall-thurrat/myhub/wiki/A02) as well as project resources (especially time and developer knowledge/skills) into consideration. These differ to general pros and cons of the patterns which I outline in the [Architecture Patterns](https://github.com/niall-thurrat/myhub/wiki/Architecture-Patterns) page. Some patterns which I have given a little more consideration to than others have a ‘How it might look’ section where I present a basic model the system.
<br/><br/>

## Layered Architecture

### How it might look
In the System design section of the [Short System Design Spec](https://github.com/niall-thurrat/myhub/wiki/Short-System-Design-Specification) page, you can see my _Overall System Diagram_ which shows how the system might look using the [Layered Architecture](https://github.com/niall-thurrat/myhub/wiki/Architecture-Patterns) pattern.

### The pros
- **Ease of development**: this architecture is relatively easy to develop [1, p.8]. This is an important factor for me as time allocated to implementation and deployment of the app is 10 days (8 hours each) with 1 person. Choosing an architecture that is difficult to implement would pose a serious risk of not meeting the final deadline and I simply won’t be able to mitigate this risk by devoting extra hours to the project (i.e. my private life has very little free time to spare).
- **I can build on my knowledge and experience**: The layered architecture is the one of which I have most knowledge and experience. This gives me a great opportunity to use past projects to produce a more advanced application. I am particularly interested in using the SOFEA architecture, as presented by [2], as inspiration to perhaps move the MVC model from the server side to a client app that handles presentation and communicates with the server via services or some sort of API at least. 
- **Reduces project risks**: As I already have an understanding of certain frameworks and tools used for this architecture it reduces the risk of delays due to unknown problems arising with learning how to implement an unfamiliar architecture and learning how to use too many unfamiliar tools/frameworks/technologies. The project timeframe is simply too short.
- **Speed of development**: I assume this should be increased due to rich selection of frameworks, tools and guidance that is available to implement this popular architecture

### The cons
- **Lost learning opportunity**: It might be beneficial for me to learn to develop an app using a new architecture. After my initial research I am particularly interested in the microservices architecture which is considered to address a number of weaknesses of the layered architecture [3]. But I believe there will be plenty of room for me to learn about an architecture which still feels very relevant as a modern architecture.

### Other Considerations
- This pattern should not be used if a majority of your requests are simple pass-through processing (e.g. requesting data without any logic required to process that data somehow) [1, p.7]. It seems that the notification functionality of this app might not require much logic performed on the data passing through and therefore might be better suited to , e.g. an event driven architecture which would process these events faster. However, this might not so easily apply to the dashboard functionality.
<br/><br/>

## Event-Driven Architecture

### How it might look
Below is a basic diagram that shows how the [Event-Driven Architecture](https://github.com/niall-thurrat/myhub/wiki/Architecture-Patterns) pattern might be used to build the login functionality of my web app according to [A02 requirements](https://github.com/niall-thurrat/myhub/wiki/A02). To draw the diagram, I first needed to translate the requirements to events to consider which topology would work best (see [Architecture Patterns: Event-Driven Architecture](https://github.com/niall-thurrat/myhub/wiki/Architecture-Patterns) for definitions and comparison of both mediator and broker topologies), or if the architecture feels like a natural fit at all. 

**Possible events (relevant requirement):**
- render dashboard (“The application is supposed to work as a ... dashboard for a user's GitLab organizations.”)
- list organisations (“user should be able to list and select his/her organizations”)
- show organisation (“user should be able to list and select his/her organizations”)
- send instant dashboard notification (“receive notifications, for example, the latest releases, latest commits, etc.”)
- send slack notification (“notify the user about certain events ... even if the user is not running the application.”)
- switch org event notification on/off (“user should ... be able to configure which organizations events will be sent as notifications”)
- update session to closed (“user should be able to close the application and return at a later date. If so, the application should be able to show information that is new since the last execution.”)
- send unseen notifications to dashboard (user should be able to close the application and return at a later date. If so, the application should be able to show information that is new since the last execution.”)
- login (not part of original requirements)

As I consider Authorization to be an essential part of this system (because it will access personal data concerning a user’s GitLab account), I have also added a login event. If we consider the scenario where a user logs in, the system will need to take this event and perhaps orchestrate a series of other events, as shown in the diagram below. The mediator topology would be better than the broker topology (and perhaps necessary) due to the complexity of some events (such as e.g. render dashboard) and because some events could be sent asynchronously (e.g. Get GitLab Data and Check Viewed Notifications below). I therefore think the mediator topology seems to fit quite well with the system requirements.

### The pros
- **Mediator topology fits requirements well**: I think it might be suitable to use a broker topology architecture for simple events such as notification handling.  However, I feel that the mediator topology seems to fit very well with the system requirements as there may be some more complex events in there which require multiple processors orchestrated by a mediator to process them.
 
### The cons
- **Relatively complex to develop**: This is a relatively complex pattern to implement due to e.g. its asynchronous distributed nature, contract creation, advanced error handling re unresponsive event processors and failed brokers [1, p.17]. I think the complexity of this architecture makes it very unappealing given the resources of the project, i.e. time and current knowledge/skills.
- **Difficult planning/increased risks**: I have never developed an app using an Event-Driven architecture before. This makes planning very difficult and increases the risks of failing to deploy a finished web app within the very short deadline.
<br/><br/>

## Microkernel Architecture

### The cons
- **App will not be product-based**: The [microkernel architecture](https://github.com/niall-thurrat/myhub/wiki/Architecture-Selection) is a natural pattern for implementing product-based applications [1, p.21]. The web app I will develop is not something I think will be sold as a product in this sense. It seems more like some sort of notification freeware that could perhaps generate a bit of revenue from advertising. Perhaps it could benefit from having a core (free) system with plugin modules/features that can be switched on/off for various customers on demand (for a fee) as is considered one of the big advantages by [1, p.21]. But I think it is difficult to identify further features outside of the requirements which are not already achievable by simply using GitLab itself. I therefore question the suitability of this architecture in relation to the requirements.
- **Relatively difficult to develop**: This raises questions over whether or not it is worth introducing extra complexity (and thus extra risks) for a small project with such a short deadline.
<br/><br/>

## Microservices Architecture

### The pros
- **Future proof**: whereas the layered architecture seems to have many advantages while developing a small scale application, the [microservices architecture](https://github.com/niall-thurrat/myhub/wiki/Architecture-Selection) seems to be better suited to apps that need to scale and need to perform better due to high concurrency. In other words, if I use a layered architecture, I may run into problems in future should my app be a big success. Microservices on the other hand, will enable easier changes and scaling. 
- **chance to learn to develop a new architecture**: this is something I haven’t worked with before and something I feel would be very beneficial to learn.

### The cons
- **Suitability to requirements**: Although I really like the idea of separate services, when I consider the requirements I can only think of 3 services: authorization, a group/repo dashboard center and a notification router. When I try to consider other services, such as a Wiki Editor or Commit Manager, I really struggle to find services which are not already provided by GitLab (a hub in itself). I’m not therefore sure that this architecture is the most suitable to fulfil the requirements.
- **Increased risk of failing to deliver app before deadline**: Although [1, p.35] considers this relatively easy to develop, there is still an increased risk due to me not having worked with this architecture or tolls and frameworks associated with it.

### Other considerations
- Fowler and Lewis [3] cautiously but optimistically promote the use of microservices and state that it is “worth serious consideration for enterprise applications”. They do warn however that the skill of the development team must be taken into consideration, as good architectures are only good if they are properly implemented. They also propose an alternative solution: 

> “One reasonable argument we've heard is that you shouldn't start with a microservices architecture. Instead begin with a monolith, keep it modular, and split it into microservices once the monolith becomes a problem. (Although this advice isn't ideal, since a good in-process interface is usually not a good service interface.)” [2]

This seems like a sensible idea to me for this project in particular.
<br/><br/>

## Space-based Architecture

### The pros
- **Future proof**: According to [1, p.43-44], the [Space-based architecture](https://github.com/niall-thurrat/myhub/wiki/Architecture-Selection) provides a scalable solution with good performance under high concurrency. This would be advantageous if my app were to become a big success
- **Suitable for requirements**: It seems that there will not need to be much data stored by this app. Most data will be retrieved from GitLab. Data that will need stored might include: session data, notification view status data, and some user data. With this in mind, it could be conceivable that this architecture is suitable. The benefits may only be realized though if the app is a big success!

### The cons
- **Relatively difficult to develop**: [1, p.44] refers to this pattern as relatively complex to develop. This raises questions over whether or not it is worth introducing extra complexity (and thus extra risks) for a small project with such a short deadline.
<br/><br/>

## Final Selection

I have decided to use a layered architecture for my web application. I feel that layered, event-driven and microservices architectures are perhaps the best suited architectures for this project. The largest factor in my final decision has been ease of development - this is essential due to the resources available for the project (particularly time and my current knowledge/skills). I have therefore been reluctant to introduce complexity simply for the sake of learning. While I see benefits to using the Event-Driven and Microservices Architectures, I feel that their added complexity will not produce dramatically better results in this project compared to an application based on a Layered Architecture.

With more resources, I would like to implement a microservices architecture for the sake of learning. The course material contains several sources (particularly [3]) which encourage its use over traditional monolithic architectures. But it is important that I am realistic about my own programming abilities, my current knowledge of microservices architecture and the amount of time we have for implementation and deployment. Using a layered architecture will enable me to build a previous project and use my current knowledge of the layered architecture and relevant frameworks to build an ambitious app within the project deadline. 
<br/><br/>

## Reference List

[1]&nbsp;&nbsp;&nbsp;	M. Richards, Software Architecture Patterns. Sebastopol, CA: O’Reilly Media Inc., 2015.

[2]&nbsp;&nbsp;&nbsp; D. Nelson, Next Gen Web Architecture for the Cloud Era. Saturn, 2013. [E-book].

[3]&nbsp;&nbsp;&nbsp; J. Lewis and M. Fowler, “Microservices: a definition of this new architectural term,” martinfowler.com, Mar. 25, 2014. [Online]. Available: https://www.martinfowler.com/articles/microservices.html. [Accessed Feb. 4, 2021].

<br/><br/>
|&nbsp;&nbsp;&nbsp;[Home](https://github.com/niall-thurrat/myhub/wiki/Home)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Previous Page](https://github.com/niall-thurrat/myhub/wiki/S01-Task-1-Web-App-Architectures)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Next Page](https://github.com/niall-thurrat/myhub/wiki/S02-Task-1-Server-side-Web-App)&nbsp;&nbsp;&nbsp;|

