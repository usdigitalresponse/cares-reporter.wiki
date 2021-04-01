## Installing on Render.com

This project uses two products from Render.com: a web service and a PostgreSQL database. It also requires an account on Amazon Simple Email Service (SES).

### Web Service
Render is tightly integrated with GitHub. It loads your web service directly from your GitHub repo. No need to provision a server or use Docker. [Create a web service instance on Render.com](https://render.com/docs/deploy-node-express-app) by clicking on the New button. 

![POSTGRES_URL](https://user-images.githubusercontent.com/2043732/111561652-cebd7680-8762-11eb-98c1-5ff18b034790.png)

The creation process walks you through connecting the new instance to your Github repo. Then, any time you commit to the repo, the instance automatically refreshes and relaunches.

### Database
Create a PostgreSQL database instance on Render:
![POSTGRES_URL](https://user-images.githubusercontent.com/2043732/111561828-1b08b680-8763-11eb-8ecf-cf8fb9f4eb94.png)

Then copy its 'Internal connection string' into the POSTGRES_URL environment variable in the web service instance. 

![POSTGRES_URL](https://user-images.githubusercontent.com/2043732/111561024-c4e74380-8761-11eb-9e29-899896d10cb9.png)

## Amazon SES
This app uses Amazon SES to authenticate users on login. You need to populate the environment variables AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY and SES_REGION for this. You also need to populate the NOTIFICATIONS_EMAIL environment variable with your return address.

## How to add a User

The first admin user can be added with an environment variable (INITIAL_ADMIN_EMAILS) or with a Knex seed in the source code, then that user can add other users in the Users tab in the Cares-Reporter web UI.

## How to restart the server:

The server restarts automatically when you commit to Github, and when you change an environment variable in the Render UI. You can also force it to restart manually:

1. Log in to your Render account.
1. Select your web service.
1. Select the "Manual Deploy" button.

## Remote access to the instance:

You can't access the server instance with SSH, but you can set environment variables in the Render UI, you can get a shell in your browser, and you can access the database directly with pg_dump, psql and knex. If you find it essential to download or upload a file to the server disk storage, consider using Magic Wormhole.
