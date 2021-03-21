![Web-service-tabs](https://user-images.githubusercontent.com/2043732/111922437-c36e9180-8a67-11eb-90f7-6d595617f34c.png)

### Events
This shows the deployment status and history of the server. If the current state is 'Deploy Started' the service will be down until the status returns to 'Deploy Live'.

### Logs
This shows the stdout log. You can make it more informative for troubleshooting by adding a VERBOSE=true environment variable in the Environment tab.

### Disks
We don't use Disks in this project.

### Environment
The project configuration is specified here:

AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, SES_REGION, NOTIFICATIONS_EMAIL: these are for the login authentication.

COOKIE_SECRET
POSTGRES_URL
REPORTING_TEMPLATE
SITE_URL
TREASURY_DIRECTORY
TREASURY_TEMPLATE
UPLOAD_DIRECTORY
VALIDATION_TEMPLATE
### Shell
### PRs
### Sharing
### Metrics
### Settings
