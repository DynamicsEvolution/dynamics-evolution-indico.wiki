The Indico documentation for this topic is located here: https://learn.getindico.io/conferences/cfa/

## Entering *Call for Abstracts* Workflow
Once you have created a scientific program, you can set up the abstract submission system.  To start, you need to be logged onto the site with a user account that has Admin level access.  Next, you have to navigate to the Event page (our restricted-access "sandbox" event is at https://dynamicsevolution.org/event/3/), and then click on the pencil icon to enter the management area of the event:

<img width="800" alt="268137448-57d6204d-2c57-4dd5-975e-07a853080e57" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/f2e4dab0-09bb-446d-8b14-b0da08bb8e55">

The page should now display the event Settings, as well as an extensive sidebar on the left side:

<img width="800" alt="Screenshot 2023-09-14 at 7 58 49 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/1bc958ce-c073-4e06-b944-afbc3781a36a">

Select "Call for Abstracts" under the "Workflows" tab in the sidebar.  Your page should now display the following:

<img width="700" alt="Screenshot 2023-09-14 at 8 07 32 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/44785bad-1fb9-49c6-a969-0fb58f10b225">


## E-mail notifications

The first step of this workflow is to *Configure e-mail notifications*.  Click on the "Notifications" button (with the envelope icon) in the "Submission" panel.  This pop-up should now appear:

<img width="300" alt="Screenshot 2023-09-14 at 8 58 12 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/76112c92-3e6b-4273-b019-ef7b86348697">

Click the "Add new one" button to switch pop-ups.  Here, we will link an *Email template* to one or more *Rules*.  A Rule represents a user action that can trigger an e-mail to be generated and sent by the Indico system.  Here, I have set Indico to generate an e-mail from the default "Submit" template, with the subject header "Your submission has been created", when a user submits an abstract:

<img width="849" alt="Screenshot 2023-09-14 at 9 01 49 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/02fbf741-cf65-4bf6-85be-cdad631011ef">

The e-mail template (*i.e.*, the contents of the e-mail that we will populate with details such as the submitter's name and the abstract text) can be customized at a later step.

We can also link the same e-mail template to another triggering action by clicking on the "Add new rule" button.  Since our title does not really make sense with any other action, let's just keep to this one rule.  (You can remove extra rules by clicking on the garbage can icon next to the dropdown for the rule.)

Click on the "Save" button to add this e-mail notification.  A nice feature here is that Indico generates an example e-mail so that you can preview what a user will receive (you can view this by clicking on the "Show preview" link):

<img width="700" alt="Screenshot 2023-09-14 at 9 14 24 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/ec44fa32-490d-42eb-86a0-a0a095796000">


## Abstract submission settings

Our next step is to configure what a user will see when they are submitting an abstract on the Indico website.  Click on the "Settings" button next to the "Notifications" button in the Submission panel.  A pop-up like this will appear:

<img width="600" alt="Screenshot 2023-09-14 at 9 22 49 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/e8b71e02-992b-4762-b205-347fa3377f4e">

The pop-up contains a form with the following input fields:
* **Announcement** - this text is displayed in the "Call for Abstracts" page of the event website; see below for an example:

<img width="800" alt="Screenshot 2023-09-14 at 9 48 57 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/1a641a61-c23a-4d83-85e9-66eb87ec6101">

* **Multiple tracks** - if toggled "on", the submitter can choose more than one track to submit the abstract to.
* **Require tracks** - if toggled "on", then the submitter *must* select at least one track for the abstract.
* **Require contrib. type** - if toggled "on", the submitted must request either an oral or poster presentation.  (We should set this to "off" so that users can indicate that they have no preference.)
* **Allow attachments** - if "on", then the submitter can upload a file (e.g., Word or PDF) instead of entering text in the form.  I would prefer to not allow attachments so that we can store the plain text of abstracts.
* **Allow speakers** - if "on", then the submitter can indicate which author will be presenting the abstract if it is accepted.  (I have to investigate what actually happens if this is set to "on".)
* **Allow editing** - this drop-down is used to specify who has permission to edit the abstract being submitted.  I think that for past meetings this has always been "Abstract submitted only".
* **Contribution submitters** - this is used to specify who will be able to submit a "contribution" (e.g., proceedings) for accepted abstracts.  This is not something we do for this meeting, so I advise leaving this to its default setting ("speakers").
* **Authorized submitters** - this is used to specify users or groups of users who always have to ability to submit abstracts, even when the call for abstracts is closed.  (I'm not sure we'll need to use this feature.)
* **Instructions** - this text will be displayed in a pop-up when the user is submitting a new abstract and clicks on the link to "read the submission instructions".  I copied the abstract submission instructions from past years:

<img width="800" alt="Screenshot 2023-09-14 at 9 36 54 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/60b61814-9d1d-4b89-b2f8-1f2b35219907">


## Contribution types

Click on the "Contribution types" in the "Fields and types" panel.  A pop-up like the following will appear:

<img width="401" alt="Screenshot 2023-09-14 at 9 53 45 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/79542d72-c154-44a4-86a7-1ab18015f94c">

I already added "Oral" and "Poster" for contribution types.  If starting from scratch, you can click on the "New contribution type" button to bring up another menu, and enter a Name and Description for this new type of contribution.

## Abstract fields

Click on the "Abstract fields" button to bring up this pop-up:

<img width="260" alt="Screenshot 2023-09-14 at 9 57 31 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/3ab3081b-e30c-47ff-9698-53f5a4947701">

"Abstracts content" is the default field and cannot be removed.  Without adding any new fields, the abstract submission form will look like this:

<img width="714" alt="Screenshot 2023-09-14 at 10 06 34 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/9650b395-a33f-479e-9be2-b208a7e4eb2c">


## Managing submitted abstracts

With the current settings, I switched to the user "display view" and then filled out and submitted an abstract by clicking on the "Submit new abstract" button.  Upon submitting the abstract, I was returned to the event page with an announcement at the top of the page:

<img width="800" alt="Screenshot 2023-09-14 at 10 13 03 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/993287ed-12c8-412b-835d-d8815c93f637">

Note also that there is now a list titled "My Abstracts" at the bottom of this page, with one entry - the abstract that I just submitted.

If we switch back to the Management area and open the "Call for Abstracts" interface, we see that the number of abstracts has been updated:

<img width="600" alt="Screenshot 2023-09-14 at 10 13 26 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/b8489b62-bc00-45e2-bd0e-e1abde8b984e">

Clicking on this "Manage" button takes us to a list of abstracts in the database:

<img width="800" alt="Screenshot 2023-09-14 at 10 14 10 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/7ecb039e-0102-4c42-bf0e-94746e92d41c">
