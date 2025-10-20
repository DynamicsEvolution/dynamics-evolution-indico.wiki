This page provides step-by-step instructions for registering for a conference on the Indico system, including how to pay registration fees through PayPal.  I took screen captures of this process for our test site, so that you can see through entire process including payment.  (When I register for an upcoming conference, I will probably replace these captures with ones from my own registration.)  In some cases I've redacted information that I don't want to plaster all over GitHub.

1. Click on the *Registration* tab from the sidebar of the conference webpage to bring up the following page:

   <img width="600" alt="image (7)" src="https://github.com/user-attachments/assets/a025dfd0-0c00-442b-a6bb-09c0e6c19261" />
   
   There will be a number of Registration Forms that you can use to submit registration and payment for In-Person attendance or virtual attendance.  We also have different rates for early registration, so the early form will be replaced with a form with regular fees at the deadline.

2. Clicking on one of the Registration Forms brings up a form containing a number of input fields.  You will need to provide your personal information &mdash; if you have an account with our Indico system and you are logged in, then these will be automatically populated.  You'll also need to indicate whether you are asking for single or double accommodation, or if you are planning to find accommodation off-site.  This will modify the amount invoiced for payment:

   <img width="500" alt="image" src="https://github.com/user-attachments/assets/4dab0761-1597-4b6f-b753-6977d99c0589" />

3. After you've finished completing the form, clicking the *Register* button will submit the form.  Your registration will be added to our database as pending payment, and you will receive an e-mail from noreply@dynamicsevolution.org with a subject line that starts with: "[Indico] Registration for ...".

    <img width="600" alt="image (6)" src="https://github.com/user-attachments/assets/50beb8ec-b046-49fe-8a15-3a181ed812d8" />

4. Clicking on the *Checkout* button (after checking the Terms and Conditions box) will take you to a page that will connect you to PayPal.  You can start the transaction by clicking on the *Pay Now* button.

   <img width="500" alt="image (5)" src="https://github.com/user-attachments/assets/9c3c5486-4c38-4261-b213-cbff15d4f66e" />

5. The PayPal site will prompt you to log into your PayPal account, create an account, or complete the transaction using debit or credit card.  Even though I happen to have a PayPal account, I completed this transaction with credit card:

   <img width="600" alt="image (4)" src="https://github.com/user-attachments/assets/0f622ae4-c5d4-45a0-ac81-f2e4e4dd206c" />

6. Clicking on the "Pay with Credit or Debit Card" button will bring up the following form:

   <img width="500" alt="image (3)" src="https://github.com/user-attachments/assets/1fbd864a-54a1-407f-aeae-2afe3e670969" />

7. I filled out my credit card information and submitted the form to make the transaction.  This brings up the following confirmation page:

   <img width="600" alt="image (2)" src="https://github.com/user-attachments/assets/1f81ac07-6b02-409d-9049-1855a01f42c9" />

8. Click on the "Return to Merchant" button to navigate back to the Indico conference website.  There should be a couple of reassuring green banners indicating that your registration is now recorded as paid in our database:

   <img width="600" alt="image (1)" src="https://github.com/user-attachments/assets/80e157d7-3d31-4c8b-a4fa-11c5294a4b29" />


### Possible FAQs

* "I've submitted a registration but I've changed my mind.  I have not made a payment yet, but I can't figure out how to cancel my registration."
  * Please contact the conference organizers - we can withdraw the registration on your behalf.

* "Can you take payments from XYZ country?"
  * Please see this site for a list of countries supported by PayPal: https://www.paypal.com/ca/webapps/mpp/country-worldwide

* "Why are you using PayPal this year?"
  * While the conference was affiliated with UCSD, the site would use a third-party provider to handle registration and payments.  We no longer have this affiliation.  Fortunately, the [Indico](https://getindico.io/) conference management system already has the functionality to handle registration and payment, and PayPal integration is provided by an [open-source plug-in](https://pypi.org/project/indico-plugin-payment-paypal/).