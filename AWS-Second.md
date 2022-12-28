# Set up Simple Email Service
In the AWS web client, go to SES -> Domains. Click Verify a New Domain, then enter the top-level domain and check the box for Generate DKIM Settings, then click Verify This Domain. On the modal that pops up, there should be a button to create all the records in Route 53; click it. Then click Close. Just leave the defaults basically.
#
Go to an SES page and select 'SMTP Settings', then click the button 'Create My SMTP Credentials'. You can leave the default IAM User Name as-is; click the Create button. You should be taken to a screen says a user has been created successfully. Click on 'Show User SMTP Security Credentials'.
#
You will see a Username and Password. The Username is like any other IAM user ID, but the Password needs to be transformed in order to make it a valid Secret.
#
Put these in `SMTP_HOST` in `dev.template.values.yaml`
# SNS
In the AWS web client, go to SNS -> Topics and Create a new topic. Give it a name, and selected 'Standard' as the type, then click Create Topic. Name: `XREngine`

