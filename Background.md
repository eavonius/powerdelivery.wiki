This page provides a background on the PowerDelivery project.

What is Continuous Delivery?
-----------

Continuous Delivery is a set of practices to reduce the time it takes to go from an idea to getting it into users' hands. Get the book from Jez Humble at http://continuousdelivery.com/. To implement Continuous Delivery requires following the practices outlined in the book and adopting them to your technology stack of choice. 

This project provides several assets that make it easy to start doing Continous Delivery now using Microsoft Team Foundation Server (TFS) to trigger builds and Windows PowerShell to author them.

## Acceptance criteria

When you first decide you're going to try building something you come up with an acceptance criteria. Basically, this is what you will do to the software in front of the business to prove it does what you say it does. It needs to be a small unit of effort, and should be able to be described using business terms. The easiest rule for this is you should be able to describe what you will demo after it's built. 

Acceptance criteria for a web app:

1. I will open the browser to www.someapp.com
2. I will login with username "john" password "t3st@ccounT"
2. I will click the "Accounts" link
3. I expect the accounts page to show an account named "Test Account"
4. I will click the "Test Account" link
5. I should see $400 as the balance of the account.

Acceptance criteria for a integration with another system.

1. I will open the application and click the "Orders" link
2. I will click the "Create order" button
3. I will enter "Gloves" in a product field
4. I will enter "1" in the quantity field
5. I will click the "Submit" button
6. I will open the other application
7. I will click the "Orders" link
8. I should see an order for a product "Gloves" with quantity "1"

Your job is to build this in two weeks and then show exactly what you described at the end of it. In two weeks you'll evaluate what you've got and what's already been delivered in prior two week cycles and decide what to do next.

## Implementing acceptance criteria

When you make changes to whatever software you're building, you might first work on it in a development environment. This gets changed frequently and is used by developers. It's usually a virtual machine or physical computer that hosts a web site, but it's private to the development team. People make changes, and Microsoft Team Foundation Server (TFS) runs a "build". This is a PowerShell script you write using this open source project that puts your product out there to consume internally. If you are focused on meeting the acceptance criteria, you will soon arrive at the point where you can demonstrate it and feel that particular "build" is a candidate for release.

## Promoting to test

When you promote a build to the test environment, someone responsible for accepting or rejecting the suitability of a build for release can inspect it. Their goal should be to find any problems and then immediately report them to the team. When the build meets all the acceptance criteria for release, this person marks it as accepted. 

The build stays in this state longer if you manually verify, so resolve to write an automated acceptance test for everything you build every two weeks. You can use tools like Microsoft Coded UI, Cucumber, watir, or any other tool you can call from PowerShell easily in your build.

## Promoting to production

Only builds marked as accepted by the person responsible for accepting or rejecting the suitability of a release can be promoted to production. 

## How does powerdelivery help?

It creates builds for each of your separate environments, and escalates builds from one to another preventing untested code from being released. I strongly suggest that you lock down the computers used for your environments from anyone but the build server account. This forces any changes needed to be made to be scripted instead of manually applied, and leads to extremely smooth releases of software. 

Why Windows PowerShell?
-----------------------

TFS is great at watching your source code repository for checkins and kicking off builds, but unless the features that 
come with the build out of the box are enough for you, it requires significant customization to be suitable for a 
Continous Delivery build platform. I highly recommend you read Jez Humble's book he makes a much more detailed case 
about why it makes sense to author your builds in a scripting language. This information will come in handy as you run 
across folks who may be confused as to why you wouldn't just do it all within TFS build itself and need to educate them.

I'll summarize what's in the book to highlight the most important benefits. First, if you just use TFS to do builds, 
you can't run a build on your computer that does everything that the server can. Second, if you want to really tap into 
automation you will be modifying the build's behavior greatly and that requires recompilation of code in the case of 
MSBuild, or understanding the difficult Windows Workflow engine that TFS leverages. Finally, to really automate as much 
as possible you will be setting up and tearing down software and hardware infrastructure needed by your environments 
as well as doing typical build activities (compiling, database changes) and most IT operations personnel are more 
familar with PowerShell than C# code or Windows Workflow foundation as it is similar in use to bash shell scripting 
and the Windows Scripting host.

Key Continuous Delivery Principles
----------------------------------

This project tries to help you meet the following principles in Continuous Delivery.

#### Centralized configuration
Keep your environment specific settings in .csv files.

#### Automated deployment
Lock your environments down from operations personnel and use scripting to make modifications to them instead.

#### Quality gate
Don't allow builds to go into production until a tester marks one as accepted.

#### SOX compliance
Prevent production builds from being deployed by the same team as those who developed it (if necessary).

#### Traceability
Know exactly which TFS changeset was used to compile any binary, and what changes were made to the environment as part of any deployment.