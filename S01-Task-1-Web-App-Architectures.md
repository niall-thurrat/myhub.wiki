|&nbsp;&nbsp;&nbsp;[Home](https://github.com/niall-thurrat/myhub/wiki/Home)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Previous Page](https://github.com/niall-thurrat/myhub/wiki/Architecture-Patterns)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Next Page](https://github.com/niall-thurrat/myhub/wiki/Architecture-Selection)&nbsp;&nbsp;&nbsp;|
<br/><br/>

----

**Table of Contents**  
- [What is a web application?](#what-is-a-web-application-)  
- [What does web application architecture mean?](#what-does-web-application-architecture-mean-)  
  * [What does a web application architecture include?](#what-does-a-web-application-architecture-include-)  
- [How have architectures for web applications developed over time?](#how-have-architectures-for-web-applications-developed-over-time-)  
- [What architectural (anti) design patterns are there for web applications?](#what-architectural--anti--design-patterns-are-there-for-web-applications-)  
  * [Which is considered the most common architectural design pattern?](#which-is-considered-the-most-common-architectural-design-pattern-)  
  * [What does a big ball of mud (BBoM) mean?](#what-does-a-big-ball-of-mud--bbom--mean-)  
- [Reference List](#reference-list)  

<br/>

## What is a web application?

According to [1], a web app (a.k.a. web-based application) is:

- any program accessed over a network connection using HTTP
- processing is done over the internet on an external server
- often run inside a web browser but may also be client-based (where a small part of the program is downloaded to a user’s desktop) 
<br/><br/>

## What does web application architecture mean?

According to the authors of research paper Pattern-Oriented Architecture for Web Applications [2], software architecture can be defined as “the structure of the subsystems and components of a software system and the relationships between them typically represented in different views to show the relevant functional and non functional properties”. I think this definition can be appropriately applied to web applications, with the exception that ‘software system’ should more specifically state ‘web application system’.

Technopedia’s definition [3] of Website Architecture is ‘the planning and design of the technical, functional and visual components of a website - before it is designed, developed and deployed.’ I think this could be used as a definition for web application architecture. In contrast to [2], however, the definition and further explanation do not specify the use of different views. It does, however, place architecture more in context to other website creation activities, i.e. it happens before website design, development and deployment.
<br/>

### What does a web application architecture include?

As [4] points out, the definition by [2] shows that software architecture includes:
- main architecture elements, e.g. subsystems, components, and connectors
- different views of the system
- representations of both functional and non-functional requirements

In [3], Website Architecture is considered to contain:
- Technical constraints such as server, storage. memory and communication interfaces.
- Functional aspects such as the type of services or processes the website will provide.
- Visual appearance, i.e. the user interface, colors, buttons and other visual design elements.
- Security parameters i.e. how the website will ensure secure access control and transactions.
<br/><br/>

## How have architectures for web applications developed over time?

If we look at Darryl Nelsson’s [5] timeline of web app architecture history, there are 2 distinct phases of the web: Web 1.0 and Web 2.0. 

Web 1.0 refers to ‘the web when it was a set of static websites that were not yet providing interactive content [6].’ During this period major advancements in web architecture started with static HTML pages and progressed through CGI, Servlets, Web Templating Engines, MVC frameworks and the creation of AJAX. Nelsson uses an MVC Framework diagram to demonstrate the common server-side framework that emerged during Web 1.0 and he lists 3 web app processes: application download, presentation flow and data interchange. In traditional Web Templating Engine Frameworks, all 3 processes are handled by the web server and there is tight coupling between presentation flow and data interchange which he states ‘are orthogonal concerns that should be decoupled’ [5]. 

Web 2.0 ‘is a term for today's interactive Internet [7].’ Nelson’s timeline shows that during this phase we have seen the introduction of smart phones which have played an important role in the adoption of SOFEA (Service Oriented Front-End Architecture). He presents SOFEA as ‘An architectural style for web applications in SOA (& Cloud) environments’ [5] and states that not only is SOFEA now feasible but that it is also necessary because ‘SAO is the defacto delivery mechanism for cloud-based services’ and because of the ‘Growing dominance of Mobile clients’ [5]. One of the principles of SOFEA is to remove the presentation flow process from the web server. This dramatically affects modern web architecture, as it means that web servers now offer services (through REST, SOAP, etc.) to clients that handle the presentation completely themselves. Another important principle of SOFEA is that ‘The MVC design pattern belongs in the client, not the server’ [5].
<br/><br/>

## What architectural (anti) design patterns are there for web applications?

The patterns described by Foote and Yoder [8] ] that I consider to be anti-patterns are:

- Big ball of mud: [8] argue that this is not an anti-pattern and should instead be thought of as a pattern in its own right, the “de-facto standard software architecture”. According to [9], anti-patterns are “common approaches to solving recurring problems that prove to be ineffective [9, p.4]." [8] support their claim by writing “it may well be that the economics of the software world are such that the market moves so fast that long term architectural ambitions are foolhardy, and that expedient, slash-and-burn, disposable programming is, in fact, a state-of-the-art strategy [8]”. BBoMs are, however, generally considered something to be avoided. Peter Wayner warns that one of the caveats of the Layered Architecture is that the “source code can turn into a “big ball of mud” if it is unorganized and the modules don’t have clear roles or relationships [10].” As the patterns that are described by [8], in my opinion, can generally be considered common approaches to solving recurring problems that are usually ineffective, I’ll consider them anti-patterns for the sake of this documentation. 
- Throw away code: An anti-pattern where code is written badly for the purpose of, e.g. a demo, with the intention that it will be improved at a later point or else not used at all, but finds its way into production and is not refactored. Leads to BBoMs.
- Piecemeal growth: A lack of a architectural planning leads to a system that is gradually pieced together bit by bit. Leads to BBoMs.
- Keep it working: Businesses can become critically dependent on their software and computing infrastructures. It is difficult if not dangerous, to conduct needed overhauls to these systems. Major improvements are therefore avoided and issues are only dealt as they arise.
- Shearing layers: Seems to be a comparison of software to the inner layer (stuff) of a concept of a building which is conceived as several layers of longevity of built components, where the inner layer is subject to unrelenting flux.
- Sweeping it under the rug: Refers to the practice of trying to hide a mess, as opposed to actually trying to tidy it.
- Reconstruction: An anti-pattern that results from an architecture being incapable of fulfilling all requirements and ultimately needing a complete redesign.

Other anti-patterns:

- Sinkhole anti-pattern: [10] states that this anti-pattern is a caveat of Layered Architecture. This anti-pattern means that “Much of the code can be devoted to passing data through layers without using any logic [10].”

### Which is considered the most common architectural design pattern?

According to [8] the most common architectural design pattern is the big ball of mud. They refer to it as “the de-facto standard software architecture [8]” and argue that, although it “might be thought of as an anti-pattern... its undeniable popularity leads to the inexorable conclusion that it is a pattern in its own right [8]”. They elaborate that “there are good reasons that good programmers build BIG BALLS OF MUD [8]”.
<br/>

### What does a big ball of mud (BBoM) mean?

According to [8] BBoMs:

- “are haphazardly structured, sprawling, sloppy, duct-tape and bailing wire, spaghetti code jungle.” 
- “show unmistakable signs of unregulated growth, and repeated, expedient repair.”
- are systems where “information is shared promiscuously among distant elements of the system, often to the point where nearly all the important information becomes global or duplicated.”
- have an overall structure that “may never have been well defined. If it was, it may have eroded beyond recognition.”
<br/><br/>

## Reference List

[1]&nbsp;&nbsp;&nbsp;	“Web-Based Application,” techopedia.com, June. 21,
2017. [Online]. Available: https://www.techopedia.com/definition/26002/web-based-application. [Accessed Feb. 4, 2021].

[2]&nbsp;&nbsp;&nbsp;	F. Buschmann, R. Meunier, H. Rohnert, P. Sommerlad, and M. Stal, A System of Patterns: Pattern-Oriented Software Architecture. West Sussex, England: John Wiley & Sons, 1996.

[3]&nbsp;&nbsp;&nbsp;	“Website Architecture,” techopedia.com, June,
2014. [Online]. Available: https://www.techopedia.com/definition/30409/website-architecture. [Accessed Feb. 4, 2021].

[4]&nbsp;&nbsp;&nbsp;	M. Taleb, A. Seffah and A.  Abran, “Pattern-Oriented Architecture for Web Applications,” In Proc. Webist 2007 - 3rd International Conference on Web Information Systems and Technologies, 2007.

[5]&nbsp;&nbsp;&nbsp;	D. Nelson, Next Gen Web Architecture for the Cloud Era. Saturn, 2013. [E-book].

[6]&nbsp;&nbsp;&nbsp;	“Web 1.0,” techopedia.com, July 17,
2017. [Online]. Available: https://www.techopedia.com/definition/27960/web-10#:~:text=Web%201.0%20refers%20to%20the,not%20yet%20providing%20interactive%20content. [Accessed Feb. 4, 2021].

[7]&nbsp;&nbsp;&nbsp;	“Web 2.0,” techopedia.com, Apr. 30,
2020. [Online]. Available: https://www.techopedia.com/definition/4922/web-20#:~:text=Web%202.0%20is%20a%20term,the%20web%20decades%20from%20now. [Accessed Feb. 4, 2021].

[8]&nbsp;&nbsp;&nbsp;	B. Foote and J. Yoder, “Big Ball of Mud,” Department of Computer Science, Washington University, Technical Report #WUCS-97-34, Sept., 1997.

[9]&nbsp;&nbsp;&nbsp;	S. Ambler, Process patterns: building large-scale systems using object technology. Cambridge, UK: Cambridge University Press, 1998.

[10]&nbsp;&nbsp;&nbsp;    P. Wayner, “The top 5 software architecture patterns: How to make the right choice,” techbeacon.com, Apr. 11, 2016. [Online]. Available: https://techbeacon.com/app-dev-testing/top-5-software-architecture-patterns-how-make-right-choice. [Accessed Feb. 4, 2021].


<br/><br/>
|&nbsp;&nbsp;&nbsp;[Home](https://github.com/niall-thurrat/myhub/wiki/Home)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Previous Page](https://github.com/niall-thurrat/myhub/wiki/Architecture-Patterns)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Next Page](https://github.com/niall-thurrat/myhub/wiki/Architecture-Selection)&nbsp;&nbsp;&nbsp;|