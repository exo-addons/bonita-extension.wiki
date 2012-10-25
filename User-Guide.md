# Introduction


##  About this document

This user manual is targeted at end users that will take part of workflows integrated in "Platform for Bonita".
 
This manual will explain all the basic and advanced features of Bonita and eXo integration.

It gives an in-depth explanation on how to use the sample workflows bundled in the product.

This user guide will:
- Show how to use Platform for Bonita
- Give some scenarios of workflow integrated into Platform for Bonita like: Publication of document and leave application.

About the structure of this user guide:

This user guide contains two main chapters. Each chapter is dedicated to a workflow's scenario.

## Purpose

The purpose of this document is to present some samples of process which show the integration in Content explorer for publish WCM content and also the integration of "Bonita User Experience" in Platform.


## Features Overview


Platform for Bonita combines the best of Platform and Bonita and bring additional unique features:

- Publication Process: use a bonita workflow to publish a WCM content.

- Leave Application Process: a process for requesting a leave pass.

- Notification of workflow progress in social activity streams

- My Workflow Tasks : displays the pending workflow tasks assigned to you

- Business Processes : displays the list process integrated in the plf.

## Sample Users

The default package comes with built in users that you can use to evaluate the product.

| User Name | Password | Process'sRole | Portal's Role |
| admin | bpm | Initiator | Administrator |
| root | gtn | Initiator | Administrator |
| james | gtn | Auditor | Simple User |
| mary | gtn | Publisher | Simple User |


# Publication Process


## Presentation

The Publication Process shows how to leverage a buiness process to publish documents on a WCM website. It is based on a simple
approval workflow. 

The diagram below describes the workflow:

![Publication Process](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddavdd70579910f557029ad9b97c9e2cf5f9.png)

* Validation: Verification of document: the state of the document passes from "draft" to "pending".


* Publication: Publication of document: The state of the document will be "Approved";  if approved, the process proceeds to Step "Publish Document" else the document will be reviewed again.


* Publish Document: The state of the document will be "Published" (automatic step).

* Activity Stream: An activity will be added to the stream of the publisher.

## Scenario


Consider a scenario where a user named "admin" creat a document and wants to publish it. So this must be approved by "James" and published by "Mary ".

* The user "admin" goes  to the "SiteExplorer" and adds a document named "Test" after he saved it , he clicks on the button "Request Approval":


Beside the content, you see the publication summary panel:

![Draft State](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddav3126353dfd10856a7642ab3179ecd4d8.png)

 1. The state of the document: Currently draft.

 2. The button "Request approval" for sending a request to publish the document.

 3. Link to show the comments on the document of the publisher and the auditor. If there are no comments the link shows nothing.

After clicking on "Request approval", the button disappears and a message displays to inform the creator that his Approval request sent and the state of the Document change from "Draft" to "Pending" which means that the document is now submitted for approval to the auditors:

![Information Message](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddavcab6da88f930280e312d4d845b33071e.png)

* The auditor "james" received a verification task of the document  in his "My Todos" in the Homepage:

![James 's "TodoList"](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddavee8d6d7840af873cbc1fc2ebcb9e2f8a.png)

He clicks on "1 |Validation : "test" " and is redirected to the step "Verification" of "Publication Process":

![Verification's Step](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddavc6022c4abacd874fa4fe86e58d1b8402.png)

This screen is composed of:

* Title of the Document.

* A field for the auditor for commenting the document. This comment will be sent to the publisher of document when the auditor clicks on "verified" and stocked in the "Last Comments".

* When the auditor finishes the verification of the document , he clicks on "Approve". A request is thensent to the publisher. Otherwise, the process is finished and state of the document returns to "Draft"

* Last comments exchanged between the publisher (Mary) and the auditor (James).

* Document's view: View of document witch is verified.


After clicking on button "Approve", the worflow action is finished and a link to return the "Home Page" is shown:

![Confirmation Page](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddav83d78d1191c61ca1ceaebe90624f4d7f.png)


* A task will be added in the "My Todos" of the publisher "Mary" :

![Mary's "TodoList"](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddave03b880cc7bfed7ace1a4ea4bde37cbc.png)

The state of the document is  changed to "Approved" and the comment of "James" appears in the Publication's tab when clicking on "Comment".

![Publication Tab](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddav4135d6de7c658877fa89aa6347e7b93b.png)

When he clicks on the task, he is redirected to "Final validation before publication" step he founds the form to field and the Document's view:

![Validation's step](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddavbbc7b137e18ba5dba8af51284cc15b0c.png)

If the publisher is not satisfied, he can click on "refuse" and indicate the motivation of his refusal.

![Last Comments exchanged](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddava0f1d682cf89869c0fe3317c49a64dd7.png)

So, the document state back to "Pending" and the comment of "Mary" was added in "Publication tab ":

![Publication tab](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddav9f7ba4b4cc6a87f1d997cf3232c31196.png)

Finally, when the publisher agrees to publish the document (he clicks on "Publish"):

The document is published in WCM. At any time, the state of a document can be viewed  in the Manage Publications panel:{anchor:_GoBack}
- Go to the Document in "Content Explorer".
- Click on "Manage Publication" in  the actions bar.
The Manage Publications form appears:

![Published State](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddav0d7f55e99680add4f24bb186af278d55.png)

Additionnaly, an entry is added in Mary's activity stream. The activity contains a link to the document:

![Mary's Activity Stream](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddava2906000e3b1c18543770aa7f704a4c1.png)

An e-mail is sent to the creator of document (Initiator) to inform him that his document is valid, this e-mail contains an overview of comments exchanged between auditor and publisher and a link to the document:

![e-mail validation](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddav2442229b29721d10d3236888b2ae3ad7.png)

# Leave Application Process


## Presentation

The second sample workflow is called "Leave Application". This is a classic hr process commonly implemented in many companies to manage employees vacations requests.

This sample, shows that, not only content-publication workflows can be integrated, but any type of business process can be smoothly integrated into "Platform for Bonita".

The diagram below illustrates the different steps of this process.

![Leave Application Process](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddav659a686e755a232598ac4bb3eeefda90.png)

The steps of the process involve:

* *Leave Application Submission* : The employee fill the application form for leave.


* *Manager's Approval* : The manager of the employee receives the form and gives an approval decision.

if the manager approves, the process passes to "Administrator's" approval, otherwise, the process passes to the "Reject" step.

* *Administrator's Approval* : after the agreement of the manager, the administration (typically HR department) records and the employee leave.


## Scenario


Consider a scenario where "james" wants to take a leave. His manager is "admin" and the HR administrator is "john".

* James clicks on the "Leave Application" found in "Process List" in the homepage.

![Process List](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddav6247ccb3c95b06a7c456f0cd1382b4ff.png)

* He is redirected to the form.

![Leave Application Submission](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddav4441af7c6d709611b6924c951ddfff51.png)

* He clicks "Submit", a new activity is added to the applicant's activity stream "james".

![James's Activity Stream](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddavfbb374e2377bbc8f114d5091774b0d1c.png)

* A new  workflow task appears in the "TodoList" of manager "admin".

![Admin 's TodoList](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddav6380f560c9e11438b8de20f27d65e284.png)

* When clicking on the task in the TODOList, he is redirected to the Manager Approval's form :

![Manager's Approval Form](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddav19cbaf4d0ad3e3c722d1ac05202b5f1d.png)


* He fills the form, giving his decision, and submits the form.
* In case the decision is favorable, a new task appears for the administrator "john ".

![John's Activity Stream](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddava27665761f0097e5066d01e0c546a5e7.png)

![Administrator's Approval step](https://github.com/exo-addons/bonita-extension/raw/master/ressources/src/main/resources/images/worddav96a4acd1e5759f32487e91fa4d0bb809.png)

* Once the decision is submitted, we can see the activities of each stakeholder.
