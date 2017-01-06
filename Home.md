DonerBuddy

Models

* Organization
	
	* Name
	
	* EIN
	
	* City
	
	* State
	
	* Country
	
	* Category
	
	* StripeCustomerID

* User
	
	* StripeCustomerID
	
	* StripeSubsceiptionID
	
	* FacebookID

* UserOrganization
	
	* OrganizationID
	
	* UserID

* PaymentLedger
	
	* UserID
	
	* OrganizationID
	
	* Amount

Controller

* User (/v1/user)
	
	* Create User facebook for login

* Payments (/v1/payments)
	
	* Create (POST /v1/payments)
		
		* Create a subscription for however much user wants to donate
		
		* Send an email
	
	* Callback (POST /v1/payments/stripe-callback)
		
		* On subscription charge event
		
		* Take subscription id and find user.
		
		* Find all donations.
		
		* Take out 5% and 0.30
		
		* Remainder divide among all userorgs
		
		* Create a payment ledger for each org
		
		* Send an email
	
	* Update (UPDATE /v1/payments)
		
		* Update user subscription with new subscription.
	
	* Remove (DELETE /v1/payments)
		
		* Cancel subscription
		
		* Remove it from database

* Organization (/v1/orgs)
	
	* Show (/v1/orgs/:id)
		
		* Return JavaScript object with information from database.
	
	* Callback (/v1/orgs/callback)
		
		* We can manage the organizations with a crm so we don't have to have anything in the db itself. Can then have a webhook that updates the fields and what not in the organization with zapier or something else.

* UserOrganization: have users insert multiple of the same one. Instead of percent this is how they can give more to one over the other. Have multiple values. 
	
	* Create (POST /v1/users/orgs)
		
		* Insert into database
	
	* Delete (DELETE /v1/users/orgs/:org\_id)
		
		* Remove from database limit 1

* PaymentLedger
	
	* Show
		
		* Get a list of transactions for the user
