# Welcome to the kitura-manager wiki! #


### Random Thoughts on requirements ###


ahalls [4:25 AM] 
joined #kitura-manager

ahalls [4:25 AM] 
set the channel purpose: Discussion of replicating the Management components of the Django REST-Framework in Swift on Kitura

ahalls [4:26 AM] 
@manny

manny [4:26 AM] 
joined #kitura-manager by invitation from @ahalls

ahalls [4:26 AM] 
First step

[4:26] 
http://www.django-rest-framework.org
django-rest-framework.org
Home - Django REST framework
Django, API, REST, Home

manny [4:26 AM] 
Hello

ahalls [4:26 AM] 
Hello

[4:26] 
I think this is a huge project

[4:27] 
But if we razor focus on one feature … one user story … git that working … then move on the next

manny [4:27 AM] 
Sounds like a plan

ahalls [4:27 AM] 
Web browsable API

[4:27] 
And definable

[4:27] 
that is what I think is missing

[4:28] 
or the first thing to work on

[4:29] 
The dream is that if you add the kitura-manager package to your kitura website … and with one initialization call .. you then  have an API management console

[4:30] 
From that console you could
Define and Modify Data Objects
Then have a RESTful CRUD framework in which to plug in your Business Logic … Database ORM etc …

[4:30] 
@jadex1   you might be interested in what we are cooking here

jadex1 [4:30 AM] 
joined #kitura-manager by invitation from @ahalls

manny [4:31 AM] 
It would also be cool to have a documentation generator that generates docs for the front-end like middleman

ahalls [4:31 AM] 
yep

jadex1 [4:32 AM] 
hum

[4:32] 
interested

ahalls [4:32 AM] 
I could host the repo on my account until we get someone from IBM to move it to theirs.

manny [4:33 AM] 
Sounds good to me

ahalls [4:33 AM] 
I actually know what I want to see happen … I have know idea how to start coding

[4:34] 
@manny how familar are you with Django/Python

[4:34] 
Do we just copy their architecture …

[4:34] 
or do we need a different approach

manny [4:35 AM] 
I'm not an expert when it comes to Django/Python. I'm more of Node.js/Express

ahalls [4:35 AM] 
Me neither

[4:36] 
I’m starting a Django project now … only because kitura-manager hasn’t been built yet … so I will know more as we go along

[4:36] 
What’s the first little thing we could do ?  Git some code off the ground

[4:37] 
I’m thinking put a swagger file on the server in the right place

[4:38] 
Display the API documentation

[4:38] 
Grock the REST calls that conform to the swagger file

[4:38] 
So no UI for management

[4:38] 
Text editor to build swagger file

manny [4:39 AM] 
I think their architecture is a bit different from what Kitura or Express uses

ahalls [4:39 AM] 
but have the self documentation and routing

[4:39] 
okay we want to dovetail into kitura

manny [4:40 AM] 
Well in terms of routing, can we intercept what routes are registered?

[4:40] 
When starting the Kitura server?

ahalls [4:41 AM] 
> Swagger File defines API
> Way to query the API from the Kitura server URL
> Way to Register Routes into Kitura
> Way to define call back routtines for each CRUD action
(edited)

[4:42] 
I’m thinking kitura-manager would generate the routes based on the Swagger file

manny [4:43 AM] 
So we wouldn't use the Router class Kitura provides then?

ahalls [4:43 AM] 
Yes we would use kitura-routing modlue, we would register the routes via the kitura API,  it to establish our routes (edited)

[4:43] 
The routes defined in the Swagger file

[4:43] 
http://swagger.io/specification/

[4:45] 
@kcfancher  join us here

manny [4:45 AM] 
So we would basically generate a swagger file based on routes registered in the Kitura-Routing module?

kcfancher [4:45 AM] 
joined #kitura-manager by invitation from @ahalls

ahalls [4:45 AM] 
opposite

[4:46] 
user would define swagger file by outside means (some day we would create an API editor)

manny [4:46 AM] 
Oh ok, similar to loopback

ahalls [4:46 AM] 
We then would generate all the boiler plate Kitura code to make it work

manny [4:46 AM] 
oh ok, makes sense.

ahalls [4:46 AM] 
Generate might not be the right way to say it… It should all be done at run-time

[4:47] 
tell me more about loopback

[4:47] 
@kcfancher  You don’t need to throw code to help … tell us what you want to see ?

manny [4:47 AM] 
Loopback is a Node.js framework that allows you to build an express API from the commandline. It comes with swagger built in.

[4:48] 
https://loopback.io/

kcfancher [4:48 AM] 
Oh, wow, you’ve already got a channel going.

ahalls [4:48 AM] 
We are going to have a repo with issues before the session is done

manny [4:48 AM] 
But i think we would want something different since it doesn't offer an admin for accessing the database or anything.

ahalls [4:48 AM] 
we have become an real open source project

[4:49] 
sure … we want a foundation to do great things … I want to manage everything from a powerful GUI

[4:49] 
but first step   … lets get rid of all that boiler plate coding you have to do by hand now.

manny [4:50 AM] 
Yep

ahalls [4:52 AM] 
https://www.npmjs.com/package/swagger-parser
npm
swagger-parser
Swagger 2.0 parser and validator for Node and browsers
 

[4:54] 
Steps
1) Grock a Swagger file (do we need a full parser or can we just make some short cuts)
2) Build the auto document generator your describe

jadex1 [4:54 AM] 
Would this project be open sourced and eventually merged with kitura?

ahalls [4:55 AM] 
I’m only interested in working on a completely open sourced project

kcfancher [4:55 AM] 
I’m not that familiar with server/web dev, but I’d love to see something like the Django Admin Console (https://docs.djangoproject.com/en/1.11/intro/tutorial02/#explore-the-free-admin-functionality) which allows you to have an instant GUI to your model layer.

ahalls [4:55 AM] 
It will be offered as an add on package to Kitura like the 20 or so other ones that are currently offered

kcfancher [4:56 AM] 
It’s highly configurable and in fact I once built an entire application off of that alone with just a model definition and model behavior logic.

ahalls [4:56 AM] 
@jadex1  those are prototype answers to your questions … this is an open process … group … so subject to your persuasion if you want different answers

[4:57] 
@kcfancher  that is the vision

jadex1 [4:57 AM] 
ah

[4:57] 
yeah I’m interested I would use kitura for my needs, but it lacks what I need

[4:57] 
I’m down for making it better

ahalls [4:58 AM] 
@kcfancher  maybe you could add a vision section to the project wiki

[4:58] 
Are we cool with the name kitura-manager

[4:58] 
?

[4:59] 
MY Vision : I would like to have working CRUD application 
1) Define Data Model in the kitura-manager console data model editor
2) Select ORM
3) Select Database provider (edited)

kcfancher [5:00 AM] 
Do you foresee this overlapping at all with http://www.kitura.io/en/starter/generator.html or even using that as a backbone?


ahalls [5:00 AM] 
should be an option

[5:00] 
add us to the Package.swift  file

[5:00] 
add an import and init call in the main

[5:01] 
have kitura-manager in your project running your CRUD application

[5:03] 
@kcfancher its been a while since I looke at that … have to go through it in more detail

[5:04] 
But they are generating code

[5:04] 
I think it can all be done at runtime based on your data model

[5:05] 
Definitely need to sharpen up my vision

ahalls [5:13 AM] 
@manny   I have to run shortly … you said you had time

[5:13] 
do you see something you can do ?

manny [5:13 AM] 
Hmm not sure what we should start with first

ahalls [5:15 AM] 
My suggestion is from some kind of core definition file  … auto generate the docs like you want to see

[5:15] 
reverse engineer either loopback or dejango/rest stuff and figure out what they use and have our stuff use the same

[5:16] 
I first grabbed on to Swagger … but that is the API definition … we want to be driving stuff from the data model

[5:16] 
If I understand correctlly

[5:17] 
But anyway I think that would be a firststep
DataModel -> Documentation of API as a web page

[5:17] 
Second Step
DataModel -> CRUD API Endpoints with way to register call backs

[5:17] 
then many more steps beyond

[5:17] 
Make sense ?

[5:18] 
I’ll setup the github repo so we have a place to put our code

[5:19] 
@kcfancher  thoughts on this plan ?

[5:20] 
@jadex1 What do you think … is this moving forward  … I know your all about the ORM … can the ORM you are using be repurposed for Kitura ?

jadex1 [5:21 AM] 
I don’t know. I’m using Vapor and it has support that allows you to use the ORM outside of Vapor, but I didn’t try to implement it

ahalls [5:22 AM] 
If you like the ORM … it is worth exploring … not what we need to be doing first … but I see that we will want to integrate in an ORM when we get there .. .that might be step 3 in my plan above.

kcfancher [5:25 AM] 
I like the direction that you guys are thinking, as I said I doubt I can help in the immediate future. I’m transitioning jobs and all of my free time is being spent creating docs for the replacement.

[5:26] 
Plus I feel a bit in the deep end here as I am just getting started in web dev.

jadex1 [5:36 AM] 
As well, I currently have my plate full

ahalls [7:34 AM] 
I tried :wink:  We’ll be looking for others to help.

ahalls [7:48 AM] 
Repo:  https://github.com/GaltSoft/kitura-manager
GitHub
GaltSoft/kitura-manager
kitura-manager - API Management Console inspired by Django REST framework Manager Console
 

[7:48] 
Now we are a real open source project!

[7:49] 
@manny  What is your github userid I’ll add you as  contributor

manny [7:53 AM] 
eman6576

ahalls [8:10 AM] 
https://github.com/GaltSoft/kitura-manager/invitations

[8:10] 
Done
