In 2011 I was working at a large client who had a hard time releasing software. People would forget to make environment changes (like server patches, environment variables, and settings) when doing a production deployment that were in development, and vice versa. The production system would go down and everyone would stress out, and releases happened very infrequently because things were uncoordinated and fragile. 

Around that time, I read the book on [[Continuous Delivery|http://continuousdelivery.com]] from Jez Humble and found within it a solution. It talks about using a **Delivery Pipeline** to promote builds through the environments your code runs in so that changes don't get out of synch with each other. There are many practices to achieve Continuous Delivery other than that, and they rely on having a team that follows SCRUM to release in sprints, defining their work with easily demonstrated acceptance criteria, and using automating tests that repeatably do so.

I loved the concepts in the book and wanted to start using them on my own projects. I work for Catapult Systems, a Microsoft Gold Partner as a consultant and our primary platform for builds is Team Foundation Server. Unfortunately TFS gives you an easy way to compile a project with test gates to one environment, but doesn't give you much for coordinating the promotion of builds from one environment to the next like you'd need for a Delivery Pipeline. So I built one on top of it.

Why Windows PowerShell?
-----------------------

TFS is great at watching your source code repository for checkins and kicking off builds, but unless the features that 
come with the build out of the box are enough for you, it requires significant customization to be suitable for a 
Continous Delivery build platform. I highly recommend you read Jez Humble's book he makes a much more detailed case 
about why it makes sense to author your builds in a scripting language. This information will come in handy as you run 
across folks who may be confused as to why you wouldn't just do it all within TFS build itself and need to educate them.

I'll summarize what's in the book to highlight the most important benefits. First, if your automated build relies wholly on TFS, 
you can't run a build on your computer that does everything that the server can. Second, if you want to really tap into 
automation you will be modifying the build's behavior greatly and that requires recompilation of code in the case of 
MSBuild, or understanding the difficult Windows Workflow engine that TFS leverages. Finally, to really automate as much 
as possible you will be setting up and tearing down software and hardware infrastructure needed by your environments 
as well as doing typical build activities (compiling, database changes) and most IT operations personnel are more 
familar with PowerShell than C# code or Windows Workflow foundation as it is similar in use to bash shell scripting 
and batch files.

Key Continuous Delivery Principles
----------------------------------

This project tries to help you meet the following principles in Continuous Delivery.

#### Centralized configuration
Keep your environment specific settings in comma-separated value (.csv) or Yet Another Markup Language (.yml) files.

#### Environment change management
Lock your environments down from operations personnel and use scripting to make modifications to them instead.

#### Quality gate
Don't allow builds to go into production until a tester marks one as accepted.

#### SOX compliance
Prevent production builds from being deployed by the same team as those who developed it (if necessary).

#### Traceability
Know exactly which TFS changeset was used to compile any binary, and what changes were made to the environment as part of any deployment.

#### Repeatable deployment
PowerDelivery encourages you to try and keep as much logic in your deployment process the same between development, test, and production deployments and keep the differences in configuration. This is to try and improve the confidence in your delivery process to release things into production that have already been truly vetted in your prior environments.