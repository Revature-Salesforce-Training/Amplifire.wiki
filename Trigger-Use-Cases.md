# Use Case 1: Same Record Field Updates
    - example: a customer has 3 methods of communication: email, work phone, mobile;
      the customer object could have another field indicating which is the prefered method 
      to contact the customer. could be a checkbox; a trigger could easily do this after a new
      customer object has been created updated. 
# Use Case 2: Custom Validation
    - I think peter gave us a challenge to implement a trigger that does this.
    - here's the challenge: 
           create a trigger on contact 
           This trigger will need to check and make sure there are no duplicates
           if there is a duplicate, then you will need to add an error to the top of the page.

# Use Case 3: Bulk DML processing 
    - there s good examples of this in trailhead: [link to trailhead](https://trailhead.salesforce.com/en/content/learn/modules/apex_triggers/apex_triggers_intro)
# Use Case 4: Callouts to 3rd Party Web Services.
     - you could use that website Ben was trying to use: balldontlie.com and create a component
       on the front-end called 'Your Sports Update' and it could display your favorite team's last game result.
# Use Case 5: perform resource-intensive calculations asynchronously
    - Rationale: triggers are asynchronous by default, so offloading heavy calculations makes sense.
    - [here s a resource that goes in depth about this](https://developer.salesforce.com/docs/atlas.en-us.change_data_capture.meta/change_data_capture/cdc_subscribe_apex_triggers.htm)

