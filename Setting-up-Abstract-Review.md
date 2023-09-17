This wiki page provides a detailed walkthrough for configuring the abstract review process for a conference event.  The Indico documentation for configuring the Call for Abstracts can be found here:
https://learn.getindico.io/conferences/cfa/

To work through this walkthrough, you need to be logged onto our Indico system at https://dynamicsevolution.org with a user account that has Admin access.  To navigate to the Management area of an event, follow the steps outlined [here](https://github.com/ArtPoon/dynamics-evolution-indico/wiki/Configuring-abstract-submission#entering-call-for-abstracts-workflow).

## Reviewer roles

Click on the "Roles" button in the "Reviewing" panel.  A pop-up will appear that should look something like this:

<img width="500" alt="Screenshot 2023-09-17 at 2 13 31 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/e14ef238-3e1e-4355-9527-bea21f9b849b">

Here, we can assign individual users or groups of users to a specific Track, which confers the ability to review abstracts.
I will click on the "User" button in the "All Tracks" panel, which causes another pop-up to appear:

<img width="500" alt="Screenshot 2023-09-17 at 2 16 56 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/23d4c438-3f88-4334-a7c6-d25fd0f4b640">

You can use the search fields on the left side to locate users in the database.  First, I select myself by clicking on my name.  This causes the plus sign to the right side of my name to change into a green check mark.  In addition, the number "1" now appears next to the title **Select users** at the top of the pop-up:

<img width="500" alt="Screenshot 2023-09-17 at 2 20 11 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/e36cb095-881e-4a3a-9176-c1ac32c72ec0">

Next, let's do a search for Jeff.  I enter "J" in the **Family name** search field and click on the "Search" button (with the magnifying glass icon).  This replaces the entry for me in the list with an entry for Jeff:

<img width="500" alt="Screenshot 2023-09-17 at 2 22 23 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/12c9d5e4-ed2f-4978-a66c-77ec548b888e">

Clicking on this entry in the list switches the plus sign to a green check mark, and the count at the top of the pop-up has increased to "2":

<img width="500" alt="Screenshot 2023-09-17 at 2 22 53 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/e54e5022-c299-4b16-9139-60fa1f5b6b4f">

Click on the "Confirm" button to finish.  We are returned to the previous pop-up, that has been updated with new entries:

<img width="500" alt="Screenshot 2023-09-17 at 2 26 04 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/57905677-851e-4d7c-ad2b-f0d40f76a2a0">

Note both users have been assigned "Reviewer" roles by default.  

* A **Reviewer** is a user who can provide an assessment of abstracts in the track(s) they have been assigned to.  They cannot read the assessments provided by other reviewers.
* A **Convener** is a user who can read *all* assessments written by reviewers --- they are responsible for the decision to accept or reject an abstract based on the reviews.

<img width="400" alt="Screenshot 2023-09-17 at 4 10 08 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/f315fb71-4b73-4449-af26-e5e4acb6df66">

We can also assign Reviewers and Conveners to specific Tracks.  This is useful for limiting reviewers with specific expertise to abstracts that have been assigned to a particular track.

Once you're done assigning roles, click on the "Save" button to store your settings and return to the Management page.


## Configure abstract reviewing

Next, we'l click on the "Settings" button in the "Reviewing" panel.  This brings up the following pop-up:

<img width="500" alt="Screenshot 2023-09-17 at 4 15 42 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/c9a325c8-5700-4543-8d79-8cbae68b1f92">

This pop-up has the following controls:

* **Scale (from)** - the minimum numerical score that can be assigned to an abstract (**note** a smaller number does not necessarily mean a worse score!)

* **Scale (to)** - the maximum numerical score that can be assigned to an abstract (**note** a larger number does not necessarily mean a better score!)

* **Allow track conveners to judge** - if toggled "on", then any users with a "Convener" role in this Track can decide to accept or reject abstracts.

* **Allow conveners to change tracks** - if toggled "on", then any users with a "Convener" role in this Track can reassign an abstract to another Track.

* **Allow contributors in comments** - if toggled "on", then any user who has submitted an abstract to this Track, and any user listed as an author on an abstract submitted to the Track, can comment on any other submitted abstract in the Track.  (We will probably leave this "off"!)

* **Comment notifications** - if toggled "on", then abstract authors will receive an e-mail notification when their abstract has been reviewed (comments are posted).  (We will probably leave this "off".)

* **Reviewing Instructions** - any text entered in this box will be displayed to users with a **Reviewer** role.

* **Judgement Instructions** - any text entered in this box will be displayed to users with a **Convener** role.

The abstract scoring system we've used in the past for Dynamics is on a scale of 1 to 5, with 1 being the highest (i.e., oral presentation), and 5 being the lowest (no presentation). 

When you are done with this form, hit the "Save" button at the bottom of the pop-up to store your inputs and dismiss the pop-up.


## Configure abstract reviewing questions

The last button in the "Reviewing" panel is "Questions".  

<img width="250" alt="Screenshot 2023-09-17 at 4 36 53 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/296b4247-426a-4d68-9eba-6ac2150c598c">

Here, we have the ability to add review questions in one of three formats:
1. Rating
2. Yes/No
3. Text

It is not apparent how these will be displayed in the reviewer form, so let's skip ahead to simulating the review process and see what the default form looks like before we think about adding questions.


## Settings in action

Now that my user account has a "Reviewer" role, the menu that I see for the event has changed - there is now a new link for "Reviewing Area":

<img width="500" alt="268527162-a7758904-1252-46f1-aa31-ae4d5e83dab5" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/3fcd7e93-7013-4430-b199-168ef789f7b5">

When I enter the Reviewing Area, I see the one Track that I have both Reviewer and Convener roles on, "Software, tools & methods".  The other Track ("Genomics...") is not displayed to me.

<img width="700" alt="Screenshot 2023-09-17 at 4 42 37 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/d5185810-2edf-4569-8b3e-c1d7ddaeb8fd">

Clicking on this Track brings up a list of Abstracts:

<img width="700" alt="Screenshot 2023-09-17 at 4 45 05 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/ecdf510a-2116-4146-9dc2-5ddcffb75f55">

Clicking on the one Abstract in the list brings up a more detailed interface:

<img width="700" alt="Screenshot 2023-09-17 at 4 46 54 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/792d3953-4bde-4ef9-a967-6ddc114a7fe6">

* The title of the abstract ("This is a test abstract") is displayed at the top.
* The body of the abstract ("We did some things and it was great.") is displayed in a box below the title.
* As the submitting User, I have the ability to write comments on the abstract that are visible to (1) only Judges, (2) to Conveners and Judges, or (3) to Reviewers, Conveners and Judges.  
* Because I have the "Reviewer" role, I can click on the "Review" button, which creates a special comment:

<img width="600" alt="Screenshot 2023-09-17 at 4 52 04 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/47b3a839-2fb8-4cfa-844d-51dd9abf3cd8">

Clicking on the "reviewing instructions" link brings up the text that we configured earlier:

<img width="795" alt="Screenshot 2023-09-17 at 4 52 22 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/58ac8ae8-a4ec-492b-84f7-63d36eda1fdf">

Since I did not add any Review Questions, the review box contains only a drop-down to "Propose an action..." (Accept, Reject, Change track, Mark as duplicate, or Merge) and a comment box.  

<img width="700" alt="Screenshot 2023-09-17 at 4 54 26 PM" src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/44608315-df39-4007-9452-16ad3dbbf53c">
