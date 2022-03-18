|&nbsp;&nbsp;&nbsp;[Home](https://github.com/niall-thurrat/myhub/wiki/Home)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Previous Page](https://github.com/niall-thurrat/myhub/wiki/S03-Task-1-Client-side-Web-App)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Next Page](https://github.com/niall-thurrat/myhub/wiki/Short-System-Design-Specification)&nbsp;&nbsp;&nbsp;|
<br/><br/>

----

**Table of Contents**  
- [Framework shortlist](#framework-shortlist)  
- [Why these two?](#why-these-two-)  
  * [Other considerations](#other-considerations)  
      - [Angular](#angular)  
      - [Ember](#ember)  
      - [Vanilla JavaScript and jQuery](#vanilla-javascript-and-jquery)  
- [React vs Vue](#react-vs-vue)  
      - [Speed](#speed)  
      - [Ease of learning](#ease-of-learning)  
      - [Support](#support)  
      - [Documentation](#documentation)  
      - [Ecosystem simplicity](#ecosystem-simplicity)  
      - [Sought after by employers](#sought-after-by-employers)  
- [Final selection](#final-selection)  
- [Reference List](#reference-list)  

<br/>

This page gives information about the main front-end frameworks I have considered using for my A02 web app.
I start with a shortlist of frameworks that I seriously consider when making my final decision, give reasons for selecting them, compare the shortlisted frameworks and conclude with my final selection.

## Framework shortlist

- React
- Vue

## Why these two?

The State of JS [1] website’s Chart Over Time (fig.1) shows JavaScript technologies in the top right quadrant that it marks with an ‘Adopt’ status because it considers them “High usage, high satisfaction. Safe technologies to adopt.” Only front-end frameworks that are included here have been used to form my shortlist above, although other technologies were considered.

![state_of_js_diagram](https://github.com/niall-thurrat/myhub/wiki/images/state_of_js_diagram.png)  
_Fig.1 stateofjs.com’s Changes Over Time chart [1]_

### Other considerations

Other frameworks have been taken into consideration, as well as the main reasons for their exclusion from my final shortlist, are given below.

##### Angular

State of JS [1] shows that the ‘Satisfaction’ level of this particular technology has dropped considerably in recent years, and it now falls into their ‘Analyze’ category, which means “High usage, low satisfaction. Reassess these technologies if you're currently using them.” Due to the strength of React and Vue in this category, as well as other factors such how often they feature in job postings [3], I have not included Angular in my shortlist. Another factor taken into consideration is that I want to avoid frameworks with a lot of “domain specific language”. [4] explains that Angular has this and that it leads to a “relatively steep learning curve [4]”.

##### Ember

My main concern with Ember is that it is a very specific framework that does not compare much with others. John Hannah [4] writes “the biggest concern with Ember is the need to do things the “Ember way”. I prefer the idea of learning a framework that builds on or is comparable to knowledge that I already have, quite simply because frameworks come and go and I don’t like the idea of investing my time learning something that might become redundant in a few years and have little use in relation to other technologies. [4] also specifically identifies Ember as having a “steep learning curve”.

##### Vanilla JavaScript and jQuery
I considered implementing the front-end without a framework in Section x LINK!!! I have come to the conclusion that the pros in favour of using a framework outweigh the cons. Although using a framework could add a level of complexity to my app which I consider to be quite simple, I believe that frameworks will help my app UI achieve a greater level of responsiveness and I am eager to learn a technology that is commonly used in the industry at present.

## React vs Vue

In this section I compare React and Vue regarding a number of factors which I consider important to my A02 web app. 

##### Speed
[4] states that React is “very fast”, the fastest of all front-end frameworks he compares (Vue is not included though), and he relates React’s speed to “its implementation of a virtual DOM and synthetic events.” The Vue team [5] have created their own comparison with React in which they themselves state that “both React and Vue are exceptionally and similarly fast, so speed is unlikely to be a deciding factor in choosing between them.” Dmitry Davidov [6] actually gives a slight advantage to Vue regarding performance, particularly in memory allocation and startup times, but stresses that the differences between the two are minimal and will be affected greatly by application size and optimization efforts. As I think it is reasonable to say my app will not become more than a small to medium sized web app, I think this factor is therefore not particularly relevant in my decision making between these two technologies.

##### Ease of learning
[4] informs us that “another thing developers love about React is that it’s easy to learn.” This might be one factor that explains why it scores so high in satisfaction and usage figures amongst JavaScript developers [1]. [4] explains that “React has significantly less of [a steep learning curve], making it easier for developers with JavaScript experience to get a handle on.” This appeals to me as I feel confident in my knowledge of JavaScript and my ability to use it in new contexts. However, [4] continues, “the most controversial aspect of React is the absence of templates and the use of Components to generate the UI … For a lot of developers this just seems…wrong.” It is hard for me to know how strange the use of components will feel. 

[6] tells us that “Vue has a more traditional approach with … distinct blocks for HTML templates, styles, and JS. This separation of concerns is immediately familiar to any front-end developer making the framework easy to learn.” [6] also recommends Vue over React if “you need to get a working solution as early as possible” and I feel that my app falls into this category. 

##### Support
[6] explains that React is a clear winner when it comes to size of community and the support that follows this, e.g. in the form of 3rd party libraries and online tutorials. He does however specify that “React’s community is a bit more fragmented than Vue’s and you often have to spend more time searching for solutions to common issues [6].” Vue on the other hand has a smaller community, but it is constantly growing, the framework is supported by all major IDEs and it has more tools available right out of the box, so 3rd party libraries are not needed as much [6].

##### Documentation
[6] clearly states that “React’s documentation pales in comparison with Vue’s” and continues to explain that Vue’s docs are better presented, structured and provide a better overview of its ecosystem.

##### Ecosystem simplicity
The ecosystem for Vue is simpler according to [6] because “Vue is a standalone framework and React has to be used together with other libraries … the functionality that requires you to use a library in React (e.g. props check) is already bundled in Vue.” This is true at least for small to medium sized applications [6].

##### Sought after by employers
[3] gives clear data showing that in 2019 React was clearly the most mentioned front-end framework in job postings by employers, as shown below in fig.2. “React strengthened its lead vs last year [2018], while both Angular and jQuery lost ground to Vue [3].” While I am encouraged that Vue is gaining ground, it is clear that React is by far more relevant to employers. 

![job_board_listings_pic](https://github.com/niall-thurrat/myhub/wiki/images/job_board_listings_pic.png)  
_Fig.2 - Dec 2019 Job Board Listings by UI Framework [3]_

To confirm that this trend still applies today and in my own area, I checked the website of the employment agency Arbetsförmedlingen to see how many postings could be found for both frameworks. Searching by any one or combination of the keywords ‘react.js’, ‘reactjs’ and/or ‘react’ brought up 830 postings, while searching by ‘vue.js’, ‘vuejs’ and/or ‘vue’ brought up 34.

## Final selection

It is a difficult decision for me to decide between these two frameworks. Vue seems to offer better documentation, a templating system that will be familiar and thus easy to learn, a simpler ecosystem and is perhaps going to enable me to get my simple web app up-and-running quicker. React on the other hand offers a larger community leading to a greater volume of available help content, a relatively easy learning curve due to my current grasp of JavaScript, and is clearly more valued by employers as a relevant technology than Vue. It is this final factor which has ultimately influenced my final decision which is to use React as my front-end framework.
<br/><br/>


## Reference List
[1] &emsp;	J. Tarantino, “Developing small JavaScript components WITHOUT frameworks. You too can write vanilla JavaScript!”, jack.ofspades.com, Apr. 17, 2016. [Online]. Available: https://jack.ofspades.com/developing-small-javascript-components-without-frameworks/. [Accessed Feb. 26, 2021].

[2] &emsp;	J. Hannah “Choosing the Right JavaScript Framework for the Job”, lullabot.com, Apr. 9, 2015. [Online]. Available: https://www.lullabot.com/articles/choosing-the-right-javascript-framework-for-the-job. [Accessed Feb. 26, 2021].

[3] &emsp;	D. Martensen, “Rediscovering MVC and How to Write without a Framework”, danmartensen.svbtle.com, Dec. 17, 2015. [Online]. Available: https://danmartensen.svbtle.com/how-to-write-mvc-without-a-framework. [Accessed Feb. 26, 2021].

[4] &emsp;	D. Zia, “6 Best JavaScript Frameworks to Learn In 2016”, discoversdk.com, Jul. 7, 2016. [Online]. Available: http://www.discoversdk.com/blog/6-best-javascript-frameworks-to-learn-in-2016
. [Accessed Feb. 26, 2021].

[5] &emsp;	B. Foote and J. Yoder, “Big Ball of Mud,” Department of Computer Science, Washington University, Technical Report #WUCS-97-34, Sept. 1997.

[6] &emsp;	E. Elliott, “Top JavaScript Frameworks and Topics to Learn in 2020 and the New Decade”, medium.com, Jan. 4, 2020. [Online]. Available: https://medium.com/javascript-scene/top-javascript-frameworks-and-topics-to-learn-in-2020-and-the-new-decade-ced6e9d812f9. [Accessed Feb. 26, 2021].

[7] &emsp;	
“Introduction to Service Worker”, developers.google.com, Jun. 10, 2019. [Online]. Available: https://developers.google.com/web/ilt/pwa/introduction-to-service-worker. [Accessed Feb. 26, 2021].


<br/><br/>
|&nbsp;&nbsp;&nbsp;[Home](https://github.com/niall-thurrat/myhub/wiki/Home)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Previous Page](https://github.com/niall-thurrat/myhub/wiki/S03-Task-1-Client-side-Web-App)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Next Page](https://github.com/niall-thurrat/myhub/wiki/Short-System-Design-Specification)&nbsp;&nbsp;&nbsp;|