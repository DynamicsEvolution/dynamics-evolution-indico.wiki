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

