Project Description
Custom Workflow Assembly for Dynamics CRM 2013 providing query and delete functions. 

Full disclosure, this code is largely based on demian_rasko's Dynamics CRM 2016 Workflow Tools https://msdyncrmworkflowtools.codeplex.com/ and inspired by henril's Workflow Field Lookup http://workflowfieldlookup.codeplex.com/.

The workflow will query against Account, Contact, Lead or Product entities using up to 2 text fields for input and 2 values to query. The query is throttled to 2 results. If only one record is found, that is the output record and FoundOne is set to True. If more than one is found, FoundMultiple is set to true.

It's easy to add other entities as classes if you need them. There's probably easier ways to do accomplish this, but this is the best I could do for my first custom workflow activity. Here's the scenario:

Scenario:

We're kinda old school: Not online, not internet facing due to company policy. So I use SMTP to do basic integration with web forms. We have a lot of webforms for collecting information and requests from our customers. 

One is a form that customers can use to request information on a product. The webform sends an email to a mailbox monitored by the CRM email router. I have a queue for the mailbox and a workflow monitoring inbound email for that queue. The body of the email contains the data from the form with the person's name, email address, phone number and the product(s) they want to know about.

The email workflow looks at the subject line that indicates a request for information on a product. The email entity's Details field is the email body that has the fields for the customer's name, email, phone and the product they chose from a drop-down list. The product includes a product number. 

We use a custom entity to track the request. So the email workflow creates a request record and copies the email Details field to a large hidden field on the record called "temp". (Creative, right?). It then passes to a second workflow that processes the request. 

The second workflow runs against the custom Request entity. I use Carlton Colter's totally awesome CRM Manipulation Library and his RegEx Search to find the fields and capture the data for First Name, Last Name, Email and Product ID. Those become inputs for my custom activity. I use last name and email to query Contacts to see if we know this customer. If not, I create a new record with the data found and fill in the lookup field for the request record. Next the workflow uses the product id to query against the Product entity. If it finds one match, I fill in the lookup field on the request. (If there's more than one product, I create a new request as we track them separately for business reasons.) Then the request is sent to a rep for follow up. 
