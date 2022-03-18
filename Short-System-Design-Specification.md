|&nbsp;&nbsp;&nbsp;[Home](https://github.com/niall-thurrat/myhub/wiki/Home)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Previous Page](https://github.com/niall-thurrat/myhub/wiki/Client-side-Framework-Selection)&nbsp;&nbsp;&nbsp;
<br/><br/>

----

**Table of Contents**  
- [System design](#system-design)  
    + [Selected architecture pattern](#selected-architecture-pattern)  
    + [Overall system diagram](#overall-system-diagram)  
    + [Communication between subsystems](#communication-between-subsystems)  
    + [User Interaction with subsystems](#user-interaction-with-subsystems)  
- [Server design](#server-design)  
    + [Selected Server-side Framework](#selected-server-side-framework)  
    + [Server-side subsystem diagram](#server-side-subsystem-diagram)  
    + [Server-side persistent data table](#server-side-persistent-data-table)  
    + [Dashboard data flow diagram](#dashboard-data-flow-diagram)  
    + [Notification data flow diagram](#notification-data-flow-diagram)  
- [Client design](#client-design)  
    + [Selected Client-side Framework](#selected-client-side-framework)  
    + [Client-side subsystem diagram](#client-side-subsystem-diagram)  
    + [GitLab OAuth2 sign-in flow](#gitlab-oauth2-sign-in-flow)  
    + [Client-side persistent data](#client-side-persistent-data)  
- [Alternative design ideas](#alternative-design-ideas)  
- [Reference List](#reference-list)  
<br/>



# System design
This section builds on the myHub system design that was drafted in preparation for the A01 seminar 1. Here you will find high-level diagrams and descriptions of the system as a whole. Following sections will take a more in-depth look at the server-side and client-side sub-systems.


### Selected architecture pattern
I have decided to use a [layered architecture](https://github.com/niall-thurrat/myhub/wiki/Architecture-Patterns) for the myHub web application. See the [Architecture Selection](https://github.com/niall-thurrat/myhub/wiki/Architecture-Selection) page in the Technical Pre-study for detailed info regarding this decision.


### Overall system diagram

![myHub_overall_system_diagram](https://github.com/niall-thurrat/myhub/wiki/images/myHub_overall_system_diagram.png)
_Fig.1  A picture describing the myHub web application and its environment_
<br/><br/>


### Communication between subsystems   
**user agent (browser) – myHub client
A browser is used to display myHub client’s content using HTTP. myHub’s React client app is executed in the browser.

**myHub client – myHub web server**
- Https requests are made from the client to the server for data, e.g. user settings, notifications and Gitlab group/repo data. The server returns HTTP responses with JSON formatted data through its RESTful API.

- A WebSocket channel is opened when the client connects to the web app. This means the server will send real-time GitLab group and notification data (JSON formatted) to the client.

**myHub web server – GitLab**
- myHub server makes Https request to the GitLab API for data, e.g. group (including projects, repos, etc) and user data. Reponses carry data (JSON formatted) back to the server. 

- GitLab sends real-time notifications regarding data changes to the server using a Webhook. This interaction is dependent on the logged in user having registered a Webhook(s) for their GitLab project(s).

**myHub web server – MongoDB**
- the server will use MongoDB for persistence of any data that does not already exist in GitLab.  The _Server design: Server-side persistent data table_ below gives details of data that is expected to be used to meet the system’s requirements.

**myHub web server – Slack**
- The server sends https POST requests with notification data (JSON format) to a Slack app using a registered Webhook. 
<br/><br/>


### User Interaction with subsystems

**User – Client**
- The user accesses myHub content using a browser (_user agent_) which displays interactable pages that are rendered by the myHub React client.

- The user receives real-time data and notification updates to the _Group Dashboard_ that they are currently viewing in the browser. Data updates in group dashboards could be, for example, graphs which use Release, Commit or Issue data from GitLab. The user must adjust the settings for the group in GitLab so that the data is sent via Webhooks, and they must also register their GitLab Webhook Secret in global settings. 

**User – Slack**
- The user receives real-time notifications in Slack when specific data changes in GitLab. The user will see the Slack notifications when they login to Slack using a browser. To receive these notifications, the user must first create a Slack app, then specify which notifications they want sent to Slack in their _Settings_ page for each _Group_ in myHub. 

**User – GitLab (Authorization Server)**
- The user signs up/logs in via the browser which communicates using HTTP directly with GitLab’s OAuth2 authorization service. Successful login results in a redirect to myHub’s home page with an Access Token in the HTTP request Authorization header. The Access Token is stored in Local Storage in the browser for use in future requests (see _Client design: GitLab OAuth2 sign-in flow_ below for a deeper look at this process).
<br/><br/>



# Server design
This section builds on the myHub server-side design that was drafted in preparation for the A01 seminar 2. Here you will find diagrams and descriptions of server-side sub-systems. Client-side sub-systems are discussed in detail in the following section.

### Selected Server-side Framework
I have decided to use [node.js](https://nodejs.org/en/) with [Express](https://expressjs.com/) for myHub’s server-side framework. See the [Server-side Framework Selection](https://github.com/niall-thurrat/myhub/wiki/Server-side-Framework-Selection) page in the Technical Pre-study for detailed info regarding this decision.
<br/><br/>



### Server-side subsystem diagram

![server-side_package_diagram](https://github.com/niall-thurrat/myhub/wiki/images/server-side_package_diagram.png)
_Fig.2 A package diagram showing grouped processes within myHub’s server-side sub-system as well as associations between these and with other sub-systems_
<br/><br/>

**client**: myHub’s client app sends HTTP requests to the web server which are picked up by routes in the express framework. 

**router**: The planned implementation will have 4 routes dealing with requests to api endpoints: homeRouter, settingsRouter, groupsRouter and notificationsRouter. The router ensures requests are processed by controllers.

**authentication**: The router will access authentication middleware before it sends requests on to controllers. Separate authentication will be used for users and webhooks. All requests from users must have an _Access Token_ issued by GitLab’s OAuth service in the _Authorization_ header [1]. All webhooks must be authenticated using a _secret token_ in the _X-Gitlab-Token_ HTTP header [2].

**homeController**: This handles requests for data that is displayed in the app’s home page as a list of available _Groups_. The controller returns users’ group data to the client in JSON format. This is used by the client to enable users to select a specific group for which to view the dashboard and adjust Slack notification settings.

**settingsController**: This handles requests for global settings data. Global settings will allow users to enter, for example, any API tokens and Webhook secrets that are required to access their data through GitLab’s API [3] and receive webhooks [2].

**groupsController**: This handles requests from myHub client for a user’s GitLab _Group_ data, including _Project_ and _Repo_ data. It communicates with the MongoDB database to store Group data that is otherwise not stored on GitLab, such as the lastViewed property that allows the app to know which group notifications are old and which are new. It gets _Notification_ data from the database which is displayed on the group dashboard. It also gets _Group_ data from GitLabs API. It sends responses with JSON formatted data to myHub client which will be used to render group dashboards and Slack notification settings.

**notificationsController**: This handles Webhook requests sent from GitLab. It communicates with the database re _Settings_ and _Group_ data to see it the notifications should be sent to Slack and if the user should receive a real-time update in the dashboard. It communicates with Slack to send myHub notifications. It sends real-time data via WebSocket to the client.

**ODM**: This ensures that myHub data models (e.g. User, Group, Notification) are mapped to the MongoDB document database.

**database**: This holds persistent data for the myHub server. Below is a table of data that is expected to be held by the database.
<br/><br/>

### Server-side persistent data table

Below I list persistent data that I plan to access with myHub’s web server.


| Model        | Property (type)      | Notes                                                                                                                                                                                                                         |
|--------------|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| User         | GitLab_Username      | Same as GL username -if not unique then an id required                                                                                                                                                                        |
| User         | API_key              |                                                                                                                                                                                                                               |
| User         | Webhook_secret       |                                                                                                                                                                                                                               |
| notification | ID                   |                                                                                                                                                                                                                               |
| notification | GitLab_Username      |                                                                                                                                                                                                                               |
| Notification | GitLab_Group_ID      |                                                                                                                                                                                                                               |
| Notification | GitLab_Project ID    |                                                                                                                                                                                                                               |
| Notification | Type                 | e.g. release, commit, issue                                                                                                                                                                                                   |
| Notification | Date/time            |                                                                                                                                                                                                                               |
| notification | Detail               | e.g. type (enum: created) + commit message (string: ‘issue created’)                                                                                                                                                          |
| Group        | gitlab_group_ID      | should exist – maybe my own required?                                                                                                                                                                                         |
| Group        | userID/name          | Way to identify user that group is added for                                                                                                                                                                                  |
| Group        | settings             | On/off Slack Notification settings per group repo                                                                                                                                                                             |
| Group        | last_viewed          | necessary for knowing which notes are old when rendering a dashboard                                                                                                                                                          |
| Group        | current_group (bool) | used by dash_note_ctrl to know if notification should be sent to client via WebSocket when GitLab Webhook received (i.e. theres no point in updating real-time dashboard/notification data if the user is not looking at it!) |

<br/><br/>


### Dashboard data flow diagram

![Dashboard_data_flow](https://github.com/niall-thurrat/myhub/wiki/images/Dashboard_data_flow.png)
_Fig.3 A diagram showing how data flows through the server-side sub-system when requests are received from myHub client to update group dashboard and settings data_
<br/><br/>

1. &emsp;   A user wants to open a group dashboard. The client sends a GET request to the server.
2. &emsp;   myHub uses security middleware such as Helmet to protect against security threats
3. &emsp;   the router passes the request through authentication middleware to ensure the user is authenticated
4. &emsp;   the successfully authenticated request is passed back to the router
5. &emsp;   the router passes the request to the groupsContoller
6. &emsp;   the controller performs 3 asyncronous tasks:
- 6A. Group data is retrieved from the database. This is used to check when the group dash was last viewed so that notifications can be labelled as old or new. 
- 6B. Notification data specific to that group is retrieved from the database. This is displayed on the dashboard.
- 6C. The GitLab API is accessed for Group related data.
7. &emsp;   When 6 is complete, the controller creates a JSON data object with the retrieved data. Then 2 asynchronous tasks take place:
- 7A. The controller sends a HTTP response with the JSON formatted data to the client.
- 7B. The controller updates the current_group and last_viewed properties of the requested group and the previous viewed group.


<br/><br/>


### Notification data flow diagram

![Notification_data_flow](https://github.com/niall-thurrat/myhub/wiki/images/Notification_data_flow.png)
_Fig.4 A diagram showing how data flows through the server-side sub-system when webhooks are received and trigger notications_
<br/><br/>

1. &emsp;   A change takes place in GitLab. GitLab sends a request via Webhook to the server.
2. &emsp;   myHub uses security middleware such as Helmet to protect against security threats
3. &emsp;   the router passes the request through authentication middleware to ensure the webhook is authenticated
4. &emsp;   the successfully authenticated request is passed back to the router
5. &emsp;   the router passes the request to the notificationsContoller which performs 3 asynchronous tasks (6,7 and 8)
6. &emsp;   the dash_note_controller performs 2 tasks:
- 6A. checks the database to see if the user is currently viewing the relevant group dash. If true, it performs 6B
- 6B. The controller sends a JSON formatted object via WebSocket to the client
7. &emsp;   The db_note_controller sends the notification data to the database
8. &emsp;   the slack_note_controller performs 2 tasks:
- 8A. Group data is retrieved from the database. This is used to check group settings to see if the user wants this notification type sent to Slack. If true, 8B is performed
- 8B. Notification data is sent to Slack via Webhook
<br/><br/>



# Client design
This section builds on the myHub client-side design that was drafted in preparation for the A01 seminar 3. Here you will find diagrams and descriptions of the client-side sub-system.
<br/><br/>


### Selected Client-side Framework
I have decided to use [React](https://reactjs.org/) for myHub’s client-side framework. See the [Clinet-side Framework Selection](https://github.com/niall-thurrat/myhub/wiki/Server-side-Framework-Selection) page in the Technical Pre-study for detailed info regarding this decision.
<br/><br/>



### Client-side subsystem diagram

![myHub_client_subsystem_diagram](https://github.com/niall-thurrat/myhub/wiki/images/myHub_client_subsystem_diagram.png)
_Fig.5 Diagram showing the elements used by the myHub React client when a user interacts with it in the browser_
<br/><br/>

- **user**: opens the app in the browser. 
- **app component**:  This is a container for all other components and has the React router (BrowserRouter). It has navigation (navbar) that links to route paths. 
- **login and sign-up** components:  These display the user login and sign up forms that call methods in auth.service to interact with the GitLab authorization server (the GitLab OAuth2 flow is shown below). 
- **home** component:  This shows a list of the users gitlab groups. The home service function is called to request group data from the client.
- **settings** component:  This displays global settings and calls methods in the settings service to access protected resources from myHub’s API. 
- **group desktop and settings** components:  These display a user’s group dashboards and group notification settings. In these components, we call group service methods to access protected resources from the web myHub’s API. 
- **WebSocket** is opened between the client and server when a user views a group dashboard. The socket enables real-time updates to dashboard content including notifications. 
- **Services, axios and Local Storage**: Components call methods in specific services which use axios to make HTTP requests. Home, settings and group services make requests to myHub’s API. Auth services use Local Storage to store a user’s access token then and use axios to communicate with GitLab’s auth service. Axios receives responses containing JSON objects from myHub API which are used to change component state. <br/><br/>



### GitLab OAuth2 sign-in flow
myHub makes use of GitLabs own OAuth2 service to make use of this robust security feature [1] and to remove the responsibility of handling authentication on myHub’s web server. Fig.6 below illustrates a typical sign-in process resulting in a user being able to access their resources at myHub.

![GitLab_authentication_diagram](https://github.com/niall-thurrat/myhub/wiki/images/GitLab_authentication_diagram.png)
_Fig.6 Work flow showing successful user sign-in and resource request_
<br/><br/>


1) The myHub client app opens the login page in a browser. 
2) The user enters their credentials. 
3) The browser sends the user’s credentials to GitLab’s OAuth2 authentication service. 
4) Gitlab sends an authorization code to the client. 
5) The client exchanges the authorization code for an access token with GitLab. 
6) The client uses the access token in the authorization header of requests sent to the myHub API. 
<br/><br/>


### Client-side persistent data
The client uses local storage in the browser to store Access Tokens for authentication.
<br/><br/>


# Alternative design ideas
[Five architecture patterns](https://github.com/niall-thurrat/myhub/wiki/Architecture-Patterns) have been considered in this project. Reasoning made for not selecting architectures other than that used (the layered architecture) can be found in the [Architecture Selection](https://github.com/niall-thurrat/myhub/wiki/Architecture-Selection) page. You can also check out the [Server-side Framework Selection](https://github.com/niall-thurrat/myhub/wiki/Server-side-Framework-Selection) and [Client-side Framework Selection](https://github.com/niall-thurrat/myhub/wiki/Client-side-Framework-Selection) pages for more info about other frameworks considered for myHub web app during the Technical Pre-study.
<br/><br/>


# Reference List

[1]&emsp;	“GitLab as an OAuth2 provider,” docs.gitlab.com, Jan. 2021. [Online]. Available: https://docs.gitlab.com/ee/api/oauth2.html. [Accessed Feb. 26, 2021].

[2] ]&emsp;	“Webhooks,” docs.gitlab.com, Nov. 2020. [Online]. Available https://docs.gitlab.com/ee/user/project/integrations/webhooks.html. [Accessed Feb. 26, 2021].

[3]&emsp;	“API docs,” docs.gitlab.com, Jan. 2021. [Online]. Available https://docs.gitlab.com/ee/api/README.html. [Accessed Feb. 26, 2021].



<br/><br/>
|&nbsp;&nbsp;&nbsp;[Home](https://github.com/niall-thurrat/myhub/wiki/Home)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Previous Page](https://github.com/niall-thurrat/myhub/wiki/Client-side-Framework-Selection)&nbsp;&nbsp;&nbsp;