## Render uses GitHub:
This project uses two products from Render.com: a web service and a PostgreSQL database.

When you [create a web service instance on Render.com](https://render.com/docs/deploy-node-express-app), it walks you through connecting the new instance to your Github repo. Then, any time you commit to the repo, the instance automatically refreshes and relaunches.

Then you create a database instance, copy its 'Internal connection string' into the POSTGRES_URL environment variable in the web service instance:

![POSTGRES_URL](https://user-images.githubusercontent.com/2043732/111559790-28bc3d00-875f-11eb-9319-5b34feb02391.png)
