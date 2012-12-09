This page summarizes how a team works to continuously deliver software using powerdelivery.

## Acceptance criteria

When you first decide you're going to try building something you come up with an acceptance criteria. Basically, this is what you will do to the software in front of the business to prove it does what you say it does. It needs to be a small unit of effort, and should describe how you would demo it after it's built. This in the Agile/SCRUM methodologies is known as your sprint backlog. Don't worry about covering every edge case just what you can get fully tested and deployed to production in two weeks. You add more cases in the next sprint.

### Acceptance criteria for a web app:

1. I will open the browser to www.someapp.com
2. I will login with username "john" password "t3st@ccounT"
2. I will click the "Accounts" link
3. I expect the accounts page to show an account named "Test Account"
4. I will click the "Test Account" link
5. I should see $400 as the balance of the account.

### Acceptance criteria for a integration with another system.

1. I will open the application and click the "Orders" link
2. I will click the "Create order" button
3. I will enter "Gloves" in a product field
4. I will enter "1" in the quantity field
5. I will click the "Submit" button
6. I will open the other application
7. I will click the "Orders" link
8. I should see an order for a product "Gloves" with quantity "1"

Your job is to build this in two weeks and then show exactly what you described at the end of it. In two weeks you'll evaluate what you've got and decide what to do next.

## Implementing acceptance criteria

When you make changes to whatever software you're building, you might first work on it in a development environment. This environment gets changed frequently and is used by developers. It could be on a virtual machine, a dedicated computer, or hosted in the cloud - but it's private to the development team. It will host a copy of the software you are developing - a web site, BI data mart, or maybe a SharePoint site for example (anything you can script with PowerShell, really). 

Your developers check in changes to source control, and Microsoft Team Foundation Server (TFS) runs a "build". This build is a PowerShell script you write using this open source project that puts your product out onto this environment to consume internally. If you are focused on meeting the acceptance criteria, you will soon arrive at the point where you can demonstrate it and feel that particular "build" is a candidate for release.

## Promoting to test

When you promote a build to the test environment, someone responsible for accepting or rejecting the suitability of a build for release can inspect it. Their goal should be to find any problems and then immediately report them to the team. When the build meets all the acceptance criteria for release, this person marks it as accepted. 

The build stays in this state longer if you manually verify, so resolve to write an automated acceptance test for everything you build every two weeks. You can use tools like Microsoft Coded UI, Cucumber, watir, or any other tool you can call from PowerShell easily in your build.

## Promoting to production

Only builds marked as accepted by the person responsible for accepting or rejecting the suitability of a release can be promoted to production. 

## How does powerdelivery help?

It lets you write a simple PowerShell script to use the tools you already know for deployment and reuse it across multiple separate environments. It only allows you to promote builds to production that have already passed automated tests in a development environment, and been approved by QA in a test environment; preventing untested code or environment changes from being released to users. 

Environment changes are one of the most costly and difficult problems to track down and often prevent an organization from rapidly releasing software. Continuous delivery encourages you to lock down the computers  used for your environments from anyone but the build server. This forces any changes needed to be made to be done with PowerShell instead of manually applied, and leads to extremely smooth releases of software. 

To do this requires you to enlist someone from the operations team in your IT organization (if you need to) to be part of 2 week sprints so they can plan any PowerShell work to modify the infrastructure as needed to support the features developers are working on.