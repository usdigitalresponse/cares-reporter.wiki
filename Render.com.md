## Render uses GitHub:
This project uses two products from Render.com: a web service and a PostgreSQL database.

### Web Service
[Create a web service instance on Render.com](https://render.com/docs/deploy-node-express-app) by clicking on the New button. 

![POSTGRES_URL](https://user-images.githubusercontent.com/2043732/111561652-cebd7680-8762-11eb-98c1-5ff18b034790.png)

The creation process walks you through connecting the new instance to your Github repo. Then, any time you commit to the repo, the instance automatically refreshes and relaunches.

### Database
Create a PostgreSQL database instance on Render, then copy its 'Internal connection string' into the POSTGRES_URL environment variable in the web service instance. 

![POSTGRES_URL](https://user-images.githubusercontent.com/2043732/111561024-c4e74380-8761-11eb-9e29-899896d10cb9.png)

## Amazon SES
This app uses Amazon SES to authenticate users on login. You need to populate the environment variables AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY and SES_REGION for this. You also need to populate the NOTIFICATIONS_EMAIL environment variable with your return address.

## How to restart the server:

1. Log in to your Render account.
1. Select your web service.
1. Select the "Manual Deploy" button.