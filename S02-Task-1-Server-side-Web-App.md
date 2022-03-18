|&nbsp;&nbsp;&nbsp;[Home](https://github.com/niall-thurrat/myhub/wiki/Home)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Previous Page](https://github.com/niall-thurrat/myhub/wiki/Architecture-Selection)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Next Page](https://github.com/niall-thurrat/myhub/wiki/Server-side-Framework-Selection)&nbsp;&nbsp;&nbsp;|
<br/><br/>

----

**Table of Contents**  
- [What does serverless architecture refer to?](#what-does-serverless-architecture-refer-to-)  
- [What's the trend over the last years where a web application's code is placed?](#what-s-the-trend-over-the-last-years-where-a-web-application-s-code-is-placed-)  
- [What's a server-side web framework (a.k.a. "web application framework")?](#what-s-a-server-side-web-framework--aka--web-application-framework---)  
- [What can a server-side web framework do for you?](#what-can-a-server-side-web-framework-do-for-you-)  
- [What's the difference between an ORM and an ODM?](#what-s-the-difference-between-an-orm-and-an-odm-)  
- [What factors may affect your selection of a server-side web framework?](#what-factors-may-affect-your-selection-of-a-server-side-web-framework-)  
- [What server-side web frameworks are there for programming languages such as Phyton, Java, JavaScript, C#, PHP, Ruby, etc.?](#what-server-side-web-frameworks-are-there-for-programming-languages-such-as-phyton--java--javascript--c---php--ruby--etc-)  
  * [Frameworks for persistent data?](#frameworks-for-persistent-data-)  
- [What frameworks are there for Node.js, except for Express?](#what-frameworks-are-there-for-nodejs--except-for-express-)  
  * [Frameworks for persistent data?](#frameworks-for-persistent-data--1)  
- [Reference List](#reference-list)  
<br/>

## What does serverless architecture refer to? 

According to [1], serverless architecture refers to architecture which embraces one or both of two ideas: Backend as a Service (BaaS) and Functions as a Service (FaaS). [1] elaborates that the term “serverless” was first used to describe BaaS services, and describes these as “applications that significantly or fully incorporate third-party, cloud-hosted applications and services, to manage server-side logic and state.” FaaS on the other hand which came at a later point and describes applications where “server-side logic is still written by the application developer, but ... it’s run in stateless compute containers that are event-triggered, ephemeral (may only last for one invocation), and fully managed by a third party.”


## What's the trend over the last years where a web application's code is placed? 

[1] discusses FaaS and BaaS as current trends. The fundamental aspect of BaaS is that backend services such as databases are “fully hosted by a third party”. This removes much or all or the code that would traditionally have been written by a developer in the server-side application. FaaS on the other hand does see some server-side code written by the developer, but “it is run in stateless compute containers ... and fully managed by a third party [1]”. Considering these 2 popular concepts, I think it could be said that the trend over the last years is for web apps’ code to move from a traditional web server to third party vendors that either run the code for you or provide the code as services.


## What's a server-side web framework (a.k.a. "web application framework")? 

According to MDN Web Docs [2], “Server-side web frameworks (a.k.a. "web application frameworks") are software frameworks that make it easier to write, maintain and scale web applications.” They do so by, amongst other things, providing tools and libraries that help developers with “routing URLs to appropriate handlers, interacting with databases, supporting sessions and user authorization, formatting output (e.g. HTML, JSON, XML), and improving security against web attacks [2].” However, frameworks vary in purpose and available functions and may therefore lack some of this functionality or provide much more.


## What can a server-side web framework do for you? 

The MDN Web Doc [2] continues to discuss five things that a server-side framework can do for you:

- Work directly with HTTP requests and responses: Frameworks simplify the process of working with HTTP requests and responses. One way it does this is by providing easier syntax to work with “higher-level code rather than lower level networking primitives [2].”
- Route requests to the appropriate handler: “...web frameworks provide simple mechanisms to map URL patterns to specific handler functions [2].”
- Make it easy to access data in the request: “Web frameworks provide programming-language-appropriate mechanisms to access this information [2].”
- Abstract and simplify database access: “Web frameworks often provide a database layer that abstracts database read, write, query, and delete operations [2].”
- Rendering data: Web frameworks often provide templating systems to help generate output documents, e.g. HTML templates that have content inserted based on user requests. It is also common that frameworks help to generate responses from stored data such as JSON and XML [2].

Bear in mind that this is far from a comprehensive list of things provided by server-side frameworks and not all frameworks provide all of these functions [2].


## What's the difference between an ORM and an ODM? 

Techopedia define Object-relational mapping (ORM) as “a programming technique in which a metadata descriptor is used to connect object code to a relational database [3].”

To understand what Object Document Mapping (ODM) is, we can look at FreeCodeCamp’s description of Mongoose:

> Mongoose is an Object Data Modeling (ODM) library for MongoDB and Node.js. It manages relationships between data, provides schema validation, and is used to translate between objects in code and the representation of those objects in MongoDB. [4]

Therefore, one fundamental difference between ORM and ODM is that the former involves mapping object code to a relational database while the latter involves mapping object code to a document database (like those provided by MongoDB).


## What factors may affect your selection of a server-side web framework? 

MDN Web Docs lists 6 factors that may affect your decision when selecting a server-side framework:

- Effort to learn: This involves, amongst other things, your starting knowledge of the relevant programming language, the documentation quality and how large/active the associated community is [2].
- Productivity: This is “a measure of how quickly you can create new features once you are familiar with the framework [2].”
- Performance of the framework/programming language: [2] state that this is not usually the biggest factor in selection because “even relatively slow runtimes like Python are more than "good enough" for mid-sized sites running on moderate hardware [and] perceived speed benefits of another language ... may well be offset by the costs of learning and maintenance.”
- Caching support: This will become a more important factor as your site becomes more successful as it will help your site handle a higher number of requests [2].
- Scalability: This factor will be important if your site becomes “fantastically successful” and you need to scale out (either vertically or horizontally) [2].
- Web security: some frameworks provide better support than others [2].


## What server-side web frameworks are there for programming languages such as Phyton, Java, JavaScript, C#, PHP, Ruby, etc.? 

According to [2], common frameworks, to name but a few, include (by language):

| Language | Frameworks |
| --------------- |  ---------------------------------- |
| C# | ASP.NET | 
| Java | Spring Boot, Spring |
| JavaScript   | Express, Deno | 
| Perl | Mojolicious | 
| PHP | Laravel |
| Ruby | Ruby on Rails | 
| Python | Django, Flask | 



### Frameworks for persistent data?

| Language | Frameworks |
| --------------- |  ---------------------------------- |
| C# | SQL Server | 
| Java | JDBC, jOOQ |
| JavaScript   | MongoDB, MySQL | 
| Perl | Perl DBI | 
| PHP | Atlas, Medoo |
| Ruby | Sequel, ActiveRecord | 
| Python | MySQL, PostgreSQL | 



## What frameworks are there for Node.js, except for Express? 

In [5], we are given a list of “popular Node web frameworks” as well as advice on how to choose the right one. Below is the summary of all frameworks discussed:

| Framework | Description | 
| --------------- | ---------------------------------- | 
| Koa | “… is lightweight, minimal, and uses ES2015 generator syntax for middleware. It’s good for hosting single-page web apps that depend on external web APIs [5].”| 
| Hapi | “… is focused on HTTP servers and routes. It’s good for lightweight back ends composed of lots of small services [5].”| 
| Flatiron | “… is a set of decoupled modules that can be used like either a web MVC framework or a more lightweight Express library. Flatiron is compatible with Connect middleware [5].” | 
| Kraken  | “… is based on Express, with added security features. It can be used for MVC [5].”| 
| Sails.js | “… is a Rails/Django-inspired MVC framework. It has an ORM and a template system [5].”| 
| DerbyJS| “… is an isomorphic framework that’s good for real-time applications [5].”| 
| LoopBack | “… removes the need to write boilerplate code for quickly generating REST APIs complete with database support and an API explorer [5].”| 



### Frameworks for persistent data?

MDN Web Docs [6] state that there are 2 common ways to interact with a database: using the database’s native SQL language and using an ORM/ODM. While they specify that the best performance can be gained with the former, they specify that “using ODM/ORMs often results in lower costs for development and maintenance! Unless you're very familiar with the native query language or performance is paramount, you should strongly consider using an ODM [6].” 

[6] lists some solutions that are ”popular at time of writing”:

| ORM/ODM | Databases | Description |
| --------------- | ---------------------------------- | ------|
| Mongoose| MongoDB | “Mongoose is a MongoDB object modelling tool designed to work in an asynchronous environment [6].”|
| Waterline | Redis, MySQL, LDAP, MongoDB, Postgres | “An ORM extracted from the Express-based Sails web framework. It provides a uniform API for accessing numerous different databases [6]”. |
| Bookshelf | PostgreSQL, MySQL, SQLite3 | “Features both promise-based and traditional callback interfaces, providing transaction support, eager/nested-eager relation loading, polymorphic associations, and support for one-to-one, one-to-many, and many-to-many relations [6].”|
| Objection | SQLite3, Postgres, MySQL | “Makes it as easy as possible to use the full power of SQL and the underlying database engine [6]”. |
| Sequelize | PostgreSQL, MySQL, MariaDB, SQLite, MSSQL | “a promise-based ORM for Node.js and io.js [and] … features solid transaction support, relations, read replication and more [6].”|
| Node ORM2 | MySQL, SQLite, Postgres | “an Object Relationship Manager for NodeJS … helping to work with the database using an object-oriented approach [6].” |
| GraphQL | NA (is database agnostic) | “Primarily a query language for restful APIs, GraphQL is very popular, and has features available for reading data from databases [6].” |

<br/><br/>

## Reference List
[1]&ensp;&ensp;	M. Roberts, “Serverless Architectures,” martinfowler.com, May. 22, 2018. [Online]. Available: https://martinfowler.com/articles/serverless.html. [Accessed Feb. 7, 2021].

[2]&ensp;&ensp;	“Server-side web frameworks,” mozilla.org, Jan. 5,
2021. [Online]. Available: https://developer.mozilla.org/en-US/docs/Learn/Server-side/First_steps/Web_frameworks. [Accessed Feb.
7, 2021].	

[3]&ensp;&ensp;	“Object-Relational Mapping (ORM),” techopedia.com, Sept.,
2011. [Online]. Available: https://www.techopedia.com/definition/24200/object-relational-mapping--orm. [Accessed Feb. 7, 2021].

[4]&ensp;&ensp;	“Object-Relational Mapping (ORM),” freecodecamp.org, Feb. 11,
2018. [Online]. Available: https://www.freecodecamp.org/news/introduction-to-mongoose-for-mongodb-d2a7aa593c57/#:~:text=Mongoose%20is%20an%20Object%20Data,of%20those%20objects%20in%20MongoDB.. [Accessed Feb. 7, 2021].

[5]&ensp;&ensp;	A. Young et al, _Node.js in Action_, second edition. Shelter Island, NY: Manning Publications, 2017, chapter 5.

[6]&ensp;&ensp;	“Express Tutorial Part 3: Using a Database (with Mongoose),” developer.mozilla.org, Jan. 29,
2021. [Online]. Available: https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/mongoose. [Accessed Feb.
26, 2021].




<br/><br/>
|&nbsp;&nbsp;&nbsp;[Home](https://github.com/niall-thurrat/myhub/wiki/Home)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Previous Page](https://github.com/niall-thurrat/myhub/wiki/Architecture-Selection)&nbsp;&nbsp;&nbsp;
|&nbsp;&nbsp;&nbsp;[Next Page](https://github.com/niall-thurrat/myhub/wiki/Server-side-Framework-Selection)&nbsp;&nbsp;&nbsp;|