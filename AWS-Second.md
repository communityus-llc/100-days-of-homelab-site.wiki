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
# S3
In the AWS web client, go to S3 -> Buckets and click Create Bucket. Name the bucket <name>-static-resources, e.g. ethereal-engine-static-resources, and have it be in Region us-east-1. Under Object Ownership, select 'ACLs enabled', and under that select 'Object Writer'. Under Block Public Access Settings For The Bucket, uncheck the checkbox Block all Public Access; you need the bucket to be publicly accessible. Check the box that pops up confirming that you know the contents are public. All other settings can be left to their default values; click Create Bucket.
#
Open the bucket's settings and go the Permissions tab. Midway down is 'Access control list'. Edit that, and Check the boxes for Objects:List and Bucket ACL:Read for 'Everyone (public access)'. Click the box with the warning label that appears that says "I understand the effects of these changes on my objects and buckets", then click Save Changes.
#
At the bottom of the Permissions tab is a Cross-origin Resource Sharing (CORS) box. It should have the following settings; if not, click Edit and copy this in:
```
[
    {
        "AllowedHeaders": [],
        "AllowedMethods": [
            "HEAD",
            "GET",
            "POST"
        ],
        "AllowedOrigins": [
            "*"
        ],
        "ExposeHeaders": []
    }
]
```
#
In the AWS web client, go to Cloudfront -> Distributions and click on Create Distribution. Under 'Web', click on Get Started.
#
Under Origin, click on the text box under Origin domain, and select the name of the S3 bucket you just made. The Name field should be automatically populated, and should be left as whatever that value is.
#
Several fields in Default cache behavior will be changed.
#
Under Viewer -> Viewer protocol policy, select 'Redirect HTTP to HTTPS' Under Viewer -. Allowed HTTP methods, select 'GET, HEAD, OPTIONS', and check Cache HTTP methods -> OPTIONS.
#
In Cache key and origin requests, leave it on Cache policy and origin request policy. If this option is not available, see the below subsection for Legacy cache settings
#
For Cache policy, you will need to make a new policy, which is easily done by clicking the link Create policy underneath the selector; this will open a new tab. Name this policy anything you want, e.g. 'Cached-on-headers', then under Cache key settings, click on the Headers selector and select 'Include the following headers'. A new selector should appear under that titled Add header. Click the selector, and check 'Host', 'Origin', 'Access-Control-Request-Method', and 'Access-Control-Request-Headers', then click away from the menu. Click the 'Create' button to create the new policy.
#
Once the policy has been created, go back to the tab that you were creating the CloudFront distribution in. Click the refresh button to the right of the Cache policy selector to fetch your new policy, then click the selector, and your new policy should appear in the selector at the bottom of the list under the header 'Custom'. Select it.
#
For Origin request policy, select the option 'CORS-S3Origin'.
# Route 53
In the AWS web client, go to Route 53, then go into the Hosted Zone you made earlier. Click on Create Record.
#
The first record should be for the top-level domain, e.g. ethereal-engine.io, so leave the Record Name text field blank. Under Value/Route Traffic To, click on the dropdown and select Alias to Network Load Balancer. Select the region that your cluster is in. Where it says Choose Load Balancer, click the dropdown, and select the NLB that was created. Leave the Record Type as 'A - Route traffic to an IPv4 address and some AWS resources', then click Define Simple Record.
#
You can keep clicking Define Simple Record to make more records in one batch. When you're done, click Create Records.
#
You should make the following 'A' records to the loadbalancer, substituting your domain for 'ethereal-engine.io':
```
    ethereal-engine.io
    *.ethereal-engine.io
    @.ethereal-engine.io
    api-dev.ethereal-engine.io
    api.ethereal-engine.io
    dev.ethereal-engine.io
    instanceserver.ethereal-engine.io
    instanceserver-dev.ethereal-engine.io
```
You also need to make an 'A' record pointing 'resources.ethereal-engine.io' to the CloudFront distribution you made earlier.
- 
Combining several correct but incomplete answers:
1.    Only A records and AAAA are supported. Not CNAME records.
2.    The Route53 "Alias Target" box matches against CloudFront distributions' "Alternate Domain Names" field. If you're creating a new record set for something.example.com, you should have already set the alternate domain name for one of your distributions to something.example.com.
3.    The Route53 Management Console can be slow, and it might not find your distribution right away — wait until the distribution status is Deployed.
# GitHub
- https://xrfoundation.github.io/ethereal-engine-docs/docs/devops_deployment/AWS_setup/#create-github-fork-of-ethereal-engine-repository
#
`code packages/ops/configs/aws-auth-template.yml`
#
`kubectl apply -f packages/ops/configs/aws-auth-template.yml`
# Useful
`kubectl edit configmap aws-auth -n kube-system`
#
`aws sts get-caller-identity`