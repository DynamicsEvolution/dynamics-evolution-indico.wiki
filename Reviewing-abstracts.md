## Navigating to the abstract reviewing area
To review abstracts, you need to log into the [conference Indico webpage](https://dynamicsevolution.org/event/2/).  If you have not created a user account yet, please follow [these instructions](Creating-a-user-account) to do so.  When your user account on the Indico system has been assigned a Reviewer role, then you should see the **Reviewing Area** item in the sidebar menu when you log into the event page:

<img src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/a0f1dc7f-0876-4a11-ab08-7dce8273b6bf" width=200/>

Clicking on this link will take you to a page displaying something like the following:

<img src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/046eb1b2-a75b-417c-bb26-53b8bda234e9" width=500/>

Normally, you will have a Reviewer role for only one track.  Click on the name of the track to view a list of submitted abstracts:

<img src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/b0f95321-6920-4b3d-9a50-7f21137a4fa9" width=600/>

## Reviewing an abstract
Click on an abstract title to see the full abstract submission:

![img_2158_720](https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/614af0cc-b99d-4bd0-ab10-515e67891251)

In the above screen grab, you can see the following information:
* The content of the abstract itself
* Contribution type (one of Poster, Oral, or Either)
* Track selection - we allow the submitting author to specify more than one track
* A listing of authors - these may or may not be associated with user accounts on Indico (I've redacted names of actual users to protect the innocent :smile:)
* Speaker - The submitting author is required to identify at least one of the authors as a speaker
* Comment - When submitting an abstract, the form includes a field where the submitting author may add some comment that is not part of the abstract, but may provide information that they want to communicate to the track chairs.

Also note that you may have the ability to **withdraw** or **edit** the abstract (see top of panel).  Please be careful not to modify or delete a submitted abstract by accident!

Directly under the submitting author comment field, there is an interface to add to the comment thread:

<img src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/f4b9a22d-bb3b-41e1-9c4c-405a69d33ff7" width=600/>

This is where you can make comments that you need to be visible to other users with reviewer-level access or higher.  Note that in Indico a "convener" is a user who decides whether to accept submitted abstracts for oral or poster presentation based on the feedback from reviewers.  A "judge" (event manager) is also able to accept or reject abstracts, and also has access to summary information at the end of the abstract submission cycle.

> :warning: A Reviewer can only view their own reviews of abstracts.  A Convener can view all abstract reviews in their track.

Otherwise, click on the **Review** button to the right of the comment box to begin your review.  If the user has requested more than one track, you will be prompted to select a track in which to make your review.

<img src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/8a184350-3085-45ec-beb8-071efbb06a44" width=700/>

A review panel will now appear:

<img src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/b0dfdd1e-dff0-48b4-914c-4f596cd6bce1" width=700/>

If this is your first time submitting a review, please review the **Reviewing Instructions** by clicking on the link at the top of the panel, which will cause this pop-up to appear:

<img src="https://github.com/ArtPoon/dynamics-evolution-indico/assets/1109328/55481589-7a09-47fe-80e6-da30c947b326" width=800/>

The review panel consists of the following components:
* Score (1=lowest, 20=highest).  Use the sliding interface to select a value between 1 and 20 (note above screen capture has an outdated scale).
* Propose an action.  You will be prompted to select one of the following options: 
  * Accept.  You will be asked to propose a contribution type (Oral, Poster or Either).
  * Reject.
  * Change track.  You will be given a list of checkboxes for the remaining tracks to select from.  
  * Mark as duplicate.  Use this when the abstract is clearly a duplicate of another abstract.  You will be asked for the title of the duplicate abstract.  Clicking on the "Enter an abstract title or #id" input will display a listing of submitted abstracts.
  * Merge.  Instead of discarding the abstract as a duplicate, the records in the database will be merged.  You will be asked for the title of the duplicate abstract as above.
* Leave a comment (visible only to conveners and judges).  You can use this text box input to provide detailed comments that will assist the track convener in deciding whether to reject the abstract or to accept it as an oral or poster presentation.

When you have completed your review, press the "Submit review" button.