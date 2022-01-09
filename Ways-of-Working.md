Current objective of this project is to creat a website through react which will allow for rsvp for wedding invites.

Later it might also have some information pages and photo uploads.

We will follow Kanban in order to be able to work independently.

We will follow the trunk based version control strategy. All code will need to be merged through a Pull Request which will need to be peer reviewed and approved.

We will be using latest version of node 14.

Latest compatible versions of modules should be used when able to.

There should be a GitHub Pipeline that is run on all PRs. This should require unit and integration tests to pass with no coverage drop.

We will use Jest for unit testing. At least 90% coverage should be enforced.

We will do behavioural functional testing with Cypress.

The website will be deployed into an S3 bucket. The web domain should be configured for this.

We will use DynamoDB for storing data values and will use the Azure gateway with AWS Lambda for the backend. There should be some form of authorisation used between the frontend and backend systems to make it secure.

No sensitive information or keys should be committed to this repo as it is public.