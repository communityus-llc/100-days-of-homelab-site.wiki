# Environment Variables
```
AUTH_SECRET_UUID_OR_SIMILAR + (SAME_AS_APIS)
AWS_ACCOUNT_ID
IAM_USER_ACCESS_KEY
IAM_USER_SECRET_KEY
ROUTE53_HOSTED_ZONE_ID
ROUTE53_USER_ACCESS_KEY
ROUTE53_USER_SECRET_KEY
S3_REGION
S3_USER_ACCESS_KEY
S3_USER_SECRET_KEY
S3_STATIC_RESOURCES_BUCKET_NAME
SMTP_PASSWORD
SMTP_REGION
SMTP_USER_ID
SNS_APPLICATION_ID
SNS_REGION
SNS_USER_ACCESS_KEY
AWS_SNS_APPLICATION_ID
AWS_SNS_SENDER_ID
```
#
```
sql:
  database: <db_name>
  password: <password>
  user: <username>
  host: <RDS_hostname>
  port: 3306
```
# Socials
```
FACEBOOK_CLIENT_ID
GOOGLE_CLIENT_ID
GITHUB_CLIENT_ID
*_CLIENT_SECRET
DISCORD_OAUTH_CLIENT_ID
DISCORD_OAUTH_CLIENT_SECRET
FB_OAUTH_CLIENT_ID
FB_OAUTH_SECRET
GITHUB_APP_ID
GITHUB_OAUTH_CLIENT_ID
GITHUB_OAUTH_SECRET
LINKEDIN_OAUTH_CLIENT_ID
LINKEDIN_OAUTH_CLIENT_SECRET
TWITTER_OAUTH_CLIENT_ID + (TWITTER_CALLBACK)
```
# Builder
Go to the AWS website, then go to EKS -> Clusters -> click on the cluster you just made -> Configuration -> Compute.
- grab the rest: https://xrfoundation.github.io/ethereal-engine-docs/docs/devops_deployment/AWS_setup/#create-github-fork-of-ethereal-engine-repository
#
helm install -f packages/ops/configs/dev.template.values.yaml dev-builder xrengine/xrengine-builder
#
helm install -f packages/ops/configs/dev.template.values.yaml dev xrengine/xrengine
# Run Helm install
This will spin up the main and builder deployments using the Helm config file, <dev/prod>.values.yaml. Neither will fully work yet, since there's no valid image in the repos yet. The GitHub Actions and builder processes will make those images and update the deployments with the tags of the images they've built so that they can pull down and use those images.
#
Kick off GitHub Actions

In GitHub, if you go to back to the Actions tab, you should see a dev-deploy action. Click on it, and you should see a page showing its status, which should be all green checkmarks or indicators that things didn't run. In the upper right, click Re-run all jobs. This will start it again, and now that DEPLOYMENTS_ENABLED is set to true, it should attempt to build and deploy the builder.

(If actions were disabled at first, you'll have to merge additional code into the dev branch to get it to start the dev-deploy process)
Overview of the build process

The full build and deployment process works like this:

    GitHub Actions builds just enough of the Ethereal Engine monorepo to fetch any installed Ethereal Engine projects.
    GitHub Actions pushes this builder Docker image to the repo xrengine-<release>-builder in ECR
    GitHub Actions updates the builder deployment to point to the builder image it just created.
    The builder deployment spins up the builder Docker image on its single node
    The builder connects to the deployment's database and checks if there is a table user. This is a proxy for the database being seeded; if it does not exist, it seeds the database with the basic Ethereal Engine schema, seeds the default project into the database and storage provider, and seeds various types.
    The builder downloads any Ethereal Engine projects that the deployment has added.
    The builder builds the Docker image for each service concurrently using these projects, building them into the client files as well as copying them so that the api and instanceservers have access to them.
    The builder pushes these final Docker images to the repos xrengine-<release>-<service> in ECR
    The builder updates the main deployment to point to the final images it just created.
    The main deployment spins up the final Docker images for the api, client, instanceserver and taskserver services.