1. Create an internal support case ticket under [SDAINT/issues/](https://issues.redhat.com/projects/SDAINT/issues/)
2. Title this ticket something like [ignore] - testing. Remember the title of your SDAINT ticket
3. Log into your cluster and retrieve the subscription ID from the URI bar. It should be something like /openshift/details/s/$SUBSCRIPTION_ID#overview

4. In a terminal create a json file that contains
`{`
  `"subscription_id": "$SUBSCRIPTION_ID",`
  `"internal_support_case_id": "SDAINT-TICKETNUMBER",`
  `"justification": "for testing, any string can go here"`
`}`


5. Execute the following ocm cli command: ocm post /api/access_transparency/v1/access_requests --body=$NAME_OF_JSON_FILE


<img width="65%" height="50%" alt="Screenshot 2026-01-27 at 3 25 08 PM" src="https://github.com/user-attachments/assets/50cd261a-48dc-426c-904d-1bfe8fa006a7" />
