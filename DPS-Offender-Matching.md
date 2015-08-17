Setup:

- In the DPS workflow config, assign a worker to be sent an email alert

This is how it works:

- The requester creates a work order with a csv file with a list of offenders.
- The workflow does the following:
    - Rock will fire off the import offenders action, that runs a stored procedure that stores the offenders into the database
    - Rock then fires off the Populate Matches Table action, that runs a second stored procedure that compares offenders to the people in the database and populates a table with potential matches.
    - Rock then sends an email to the worker assigned to the workflow that alerts them

- The worker then goes to the Offender Match page under People -> Manage
- The worker then steps through each offender, declaring people either a match, not a match, or unknown, until they are finished,
    - Each time a person is marked as an offender, a tag titled "Offender" is attached to said person and an alert note is created on their timeline with a link to their offender page

- The worker will then send an email to the requester with a link to the page for the "Offender" tag.

- The requester will then disseminate the email as appropriate