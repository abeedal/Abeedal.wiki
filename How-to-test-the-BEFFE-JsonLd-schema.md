How to test the BEFFE JsonLd schema



What is our BEFFE scope and purpose. As far as I can understand, best to think of it as a ‘proxy’ of sorts to point the front end components requests to be either directed to the new API events service or to continue pointing to Wordpress API for data. 

This is planned to update an endpoint by endpoint staggered approach, which will affect numerous components at a time.


Link to the documentation for front end components that need amending for use of the BEFFE - [Integration](https://racingpost.atlassian.net/wiki/spaces/AG/pages/3267493889) 


expose_internally                = true
traefik_enabled                  = true

traefik_additional_routers = [
  {
    name    = "pickswise_legacy_api"
    rule    = "Host(`pickswise-beffe.traefik.$${environment}.b2b.rp-cloudinfra.com`) && PathPrefix(`/wp-json/`)"
    service = "pickswise_wordpress_api@traefikee"
  },
  {
    name = "predictions_endpoint_override"
    rule = "Host(`pickswise-beffe.traefik.$${environment}.b2b.rp-cloudinfra.com`) && Path(`/wp-json/pw/v1/predictions{slash:[/]?}`)"
  },
  {
    name = "predictions_content_endpoint_override"
    rule = "Host(`pickswise-beffe.traefik.$${environment}.b2b.rp-cloudinfra.com`) && Path(`/wp-json/pw/v1/content{slash:[/]?}`) && Query(`pageSlug`, `/{.*}/predictions/{.*}__EVENT_ID_{\\d+}/`)"
  },
]
enable_loki_logs = true
Test Objective:
To ensure that the Back End for Front End service for jsonLd matches the current production jsonLd.

To use a comparison tool to check for differences.

To ensure that all events for the sports returned via any /wp-json/pw/v1/predictions route should be present in the jsonLd array.

Use a validator to ensure the JsonLd produced confirms to industry standards

Test Scope:
Endpoints included in this ticket are: 

/predictions, 

/predictions?dataSet=predictionsExpanded, 

/predictions?chunk=sport, 

/predictions?chunk=date

Test Types:
Acceptance testing: to ensure that the Back End for Front End service for jsonLd meets the requirements and specifications.

White-box testing: to test the internal workings of the Back End for Front End service for jsonLd.

Confirmation testing: to confirm that the changes made to the Back End for Front End service for jsonLd have been successful.

Test Environments:
User Acceptance Testing (UAT) https://pickswise-beffe.ecs.uat.b2b.rp-cloudinfra.com/wp-json/pw/v1/predictions

Production (Prod) https://pickswise.com/wp-json/pw/v1/predictions

UAT [Pickswise.com](http://pickswise.com/) - we would require a front end UAT to point to the new BEFFE as a final end to end test

Test Tools
Postman for manually triggering endpoints

An online comparison tool like [Text Compare! - An online diff tool that can find the difference between two text files](https://text-compare.com/)  or using VS Code to compare. 

Online schema validator to validate format and view output - [Schema Markup Validator](https://validator.schema.org/) 

Test Steps/Examples
Using https://pickswise-beffe.ecs.uat.b2b.rp-cloudinfra.com/wp-json/pw/v1/predictions copy paste the JsonLd response.


then copy and paste the same from production, like the previous step.

Add these in a comparison tool. VS Code below for this example - This should be automated, validating on keys and not the values. As the data will be different. 


This would flag any difference between the two schemas.

Then repeat this for all variations of the /predictions endpoint for both beffe UAT vs Prod.

Validate the schema of JsonLd has no errors and can visualise the data as intended [Schema Markup Validator](https://validator.schema.org/)  at the same time ensuring all expected data is shown from that end point. 

 

Defect Management:
Any bugs or issues discovered during testing will be recorded as bug tickets in Jira.

The bug tickets will be assigned to the relevant team members for resolution.

The status of the bug tickets will be updated regularly, and they will be marked as 'Resolved' when the issues have been fixed.

Key Documentation:
The requirements and specifications for the Back End for Front End service for jsonLd captured in the story.

The exit criteria using the Definition of Done

Definition of Done:
The Back End for Front End service for jsonLd matches the current production jsonLd.

The comparison tool has been used to check for any differences.

All events for the sports returned via any /wp-json/pw/v1/predictions route are present in the jsonLd array.

All bugs and issues have been resolved.

Summary:
The Back End for Front End service for jsonLd will be tested using acceptance, white-box, and confirmation testing.

Testing will be conducted in UAT and Prod environments.

Any bugs or issues discovered during testing will be recorded as bug tickets in Jira.

Key documentation will be used to guide the testing process.

The definition of done will be used as the exit criteria.