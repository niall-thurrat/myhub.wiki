## Overall system design

The overview of the system as a whole as described in the [Short System Design Specification]( https://gitlab.lnu.se/1dv612/student/nt222fc/assignment/-/wikis/Short-System-Design-Specification) in [A01]( https://gitlab.lnu.se/1dv612/content/coursematerial/-/blob/master/assignment/A01.md) was followed to a large extent.

The one clear deviation from the design is that OAuth2 was not implemented. I was simply unable to get it working. This was largely due to trying to learn how to work with both OAuth2 and a React app at the same time and not knowing exactly where I was going wrong. Better understanding of React debugging would surely have helped a great deal too. Instead of solely relying on GitLab for authentication, I was then forced to have my Client app contact the api for authentication instead. This design decision also influenced the models I created in my Expressjs app. I had not envisaged the User model to hold so much data, but as I was contacting the database for the user model so much I gradually decided to keep group, page views and settings data within the user model.

## Server design

The server design seems a little poorly thought through in hindsight. I specified that I would have a home controller that would handle providing a list of groups to the home page, but I was getting an API’s function of providing resources mixed up with the function of a home page in a frontend website. The groups resource was of course eventually handled by the ‘groupsController’, not a 'homeController'.

I also deviated from having separate settings controllers for global settings. This got absorbed by the user controller which seemed to make sense as I stored the settings data in the user model. 

My application code has folders for ‘groups’ and ‘hooks’ controllers which directly relate to the ‘groups’ and ‘notifications’ folders that I had in my plan, but all controllers except those for authentication, come through the ‘users’ route as these resources are user specific.

The dashboard and notifications data flow diagrams are mostly correct although security is admittedly largely absent in the production app due to time constraints. Also, the app is not as asynchronous as specified in the plan (although it should be) and the order of events differs a little.

## Client design

The Client-side sub-system design is largely accurate and the separate elements are not too far away from the final implementation. The home service is the only thing that was completely dropped. The settings component eventually became a user settings component and the settings service became the user service. The user service should definitely have been part of the original plan and I omitted this as I think I thought that OAuth2 would somehow remove the responsibility of having to deal with requests for user resources, but in hindsight I understand this is wrong and that I was always going to need a users controller on the backend, as well as user components and services on the front end. I think the plan could have been more accurate, and thus more helpful, if I had read a little more about OAuth2.
