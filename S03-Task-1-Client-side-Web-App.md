|&nbsp;&nbsp;&nbsp;[Home](https://github.com/niall-thurrat/myhub/wiki/Home)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Previous Page](https://github.com/niall-thurrat/myhub/wiki/Server-side-Framework-Selection)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Next Page](https://github.com/niall-thurrat/myhub/wiki/Client-side-Framework-Selection)&nbsp;&nbsp;&nbsp;|
<br/><br/>

----

**Table of Contents**  
- [What are the pros and cons of using a client-side framework in your course assignment stack?](#what-are-the-pros-and-cons-of-using-a-client-side-framework-in-your-course-assignment-stack-)  
  * [The pros](#the-pros)  
      - [Guards against ‘Spagetti Code’](#guards-against--spagetti-code-)  
      - [More responsive](#more-responsive)  
      - [Gain experience and learn](#gain-experience-and-learn)  
  * [The cons](#the-cons)  
      - [Unnecessary complexity for simple apps](#unnecessary-complexity-for-simple-apps)  
- [What can Service Workers do for your application in the course assignment?](#what-can-service-workers-do-for-your-application-in-the-course-assignment-)  
      - [Improved performance](#improved-performance)  
      - [Better offline handling](#better-offline-handling)  
      - [A base for advanced features](#a-base-for-advanced-features)  
- [Reference List](#reference-list)  

<br/>

## What are the pros and cons of using a client-side framework in your course assignment stack? 

### The pros

##### Guards against ‘Spagetti Code’
Jack Tarantino [1] argues for the use of vanilla javascript over frameworks when developing simpler applications, yet he warns that “when you're working in JavaScript without frameworks, things can get very "wild west" very quickly and the code can get confusing.” His advice to avoid this is to pick a structure and stick to it [1]. This indicates that using a framework will safeguard against developers who aren’t particularly good at picking and/or sticking to pre-conceived code structures. Dan Martensen [2] and John Hannah [3] agree that frameworks provide structure while Danyal Zia [4] elaborates:

If you have been using JavaScript (along with JQuery) to support HTML, then you know that it requires a great deal of effort and complex in code to develop and the maintain a large application. JavaScript Frameworks help to quickly build interactive web applications.

As my A02 app will not be large, it could be argued that this is not very relevant, however, not planning for a successful future is in fact one of the reasons why many applications end up as ‘big balls of mud’ [5].

##### More responsive
Hannah’s [3] short answer to what front-end frameworks offer over using traditional server-side apps is that they “offer a more responsive user experience.” The advantage for my app is that the user will be loading parts of the page as opposed to whole pages, and this should in theory make the UI more responsive. [5] continues to explain that “of course, you can do similar things with a traditional app and a bit of jQuery, but if you’ve ever tried that then you know how quickly you can run into trouble.” Considering my own knowledge/experience using JavaScript and jQuery, adding this complexity could in reality mean I end up with the problem mentioned above really quickly: ‘Spagetti Code’. It is not realistic for me to expect that I will strengthen my knowledge sufficiently during the implementation of A02 to achieve this responsiveness.

##### Gain experience and learn
I plan to use a previous implementation (for course 1DV023 LINK!!!) to build upon for this assignment. That assignment was completed using a server-side templating engine. I now wish to add a new technology that is relevant (i.e. currently used by many developers) to the app. This is not only to learn more about software development but to boost my future employability. [5] recommends “taking the plunge and gaining expertise” with a front-end framework, while Eric Elliot [6] shows that front-end frameworks (particularly React, Angular and Vue) are heavily used in the industry and mentioned by employers in job postings.


### The cons

##### Unnecessary complexity for simple apps
[1] gives us a simple scenario and discusses how the modern trend in front-end development is to initially try to solve the problem with a framework. He continues to argue that such a scenario is better solved without a framework, mainly due to the fact that the framework will “make the software stack way more confusing [1]”. This in turn means that new developers looking at the program further down the line may not be familiar with the framework and will spend some time trying to learn it “when they just want to make a simple change [1]”. Given that I consider my own A02 app to be a simple app, I think there is certainly a case for not using a framework.
<br/><br/>

## What can Service Workers do for your application in the course assignment?

According to Web Fundamentals [7] a Service Worker is “essentially a JavaScript file that runs separately from the main browser thread, intercepting network requests, caching or retrieving resources from the cache, and delivering push messages.” 

Perhaps the most relevant aspect of this definition to my own web app is that push messages can be delivered separately from the main browser thread. This means that my own app could make use of a service worker to handle notifications that are received while it is not open in a browser, i.e. app users could receive notifications when not using the app.

Other advantages that service workers could bring to my app include: improved performance, better offline handling and acts as a base for advanced features [7].

##### Improved performance
Various caching strategies can be implemented to help load content faster [7].

##### Better offline handling
Service workers can intercept requests and use cached data to form responses before any request is received from a web server. Handling requests “offline-first” helps to improve user experience of web applications when connection to a server is disrupted [7].

##### A base for advanced features
- Notifications API: This is relevant to my app as it would mean users could get notifications from their OS, even when they aren’t using the app.
- Push API: “An API that enables your app to subscribe to a push service and receive push messages [7].” This is very relevant to my app because service workers “can receive and display notifications even when the browser is not running [7].”
- Background Sync API: “Lets you defer actions until the user has stable connectivity. This is useful to ensure that whatever the user wants to send is actually sent. This API also allows servers to push periodic updates to the app so the app can update when it's next online [7].”
- Channel Messaging API: “Lets web workers and service workers communicate with each other and with the host application. Examples of this API include new content notification and updates that require user interaction [7].”
<br/><br/>


## Reference List
[1]&emsp;	https://jack.ofspades.com/developing-small-javascript-components-without-frameworks/

[2]&emsp;	https://www.lullabot.com/articles/choosing-the-right-javascript-framework-for-the-job

[3]&emsp;	https://danmartensen.svbtle.com/how-to-write-mvc-without-a-framework 

[4]&emsp;	http://www.discoversdk.com/blog/6-best-javascript-frameworks-to-learn-in-2016

[5]&emsp;	big ball of mud

[6]&emsp;	https://medium.com/javascript-scene/top-javascript-frameworks-and-topics-to-learn-in-2020-and-the-new-decade-ced6e9d812f9

[7]&emsp;	https://developers.google.com/web/ilt/pwa/introduction-to-service-worker 


<br/><br/>
|&nbsp;&nbsp;&nbsp;[Home](https://github.com/niall-thurrat/myhub/wiki/Home)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Previous Page](https://github.com/niall-thurrat/myhub/wiki/Server-side-Framework-Selection)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Next Page](https://github.com/niall-thurrat/myhub/wiki/Client-side-Framework-Selection)&nbsp;&nbsp;&nbsp;|