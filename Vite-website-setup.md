For a Vite application, only the `dist` directory will be uploaded to the server. The [deploy script](https://github.com/JeffreyArts/server/blob/main/deploy.sh) will handle all of this. 

# Setup

## Local environment 
1) Download the `deploy.sh` file and place it in the root of your project.
2) Create an `.env.production` file as a copy of your .env file (`cp .env .env.production`) and add the following 4 lines:
```
DEPLOYMENT_USER=<user>
DEPLOYMENT_HOST=<host>
DEPLOYMENT_PATH=/var/www/vite/<project>
MAX_BACKUPS=5
```
- Replace the `user` with the username required to login to the remote server.
- Replace `host` with the name of the server (no www, https or other prefixes, ip address could be fine as well)
- Replace `project` with the name of the directory that you want to install the project

3) Add `{"deploy": "NODE_ENV=production bash deploy.sh"}` to your package.json file

Since all off the credentials are located in the `.env.production` file, it is safe to commit the deploy.sh file to your repo. The `.env.production` should be added to your `.gitignore` preferably.

4) Run `yarn deploy` to deploy upload the project to the remote server.

## Remote environment
Login to the remote server `ssh <user>@<host>` and run `create_static_site <site_name>` (site_name should be the domain of the website, like: www.example.com). This command will prompt you for a domain where the project files are located, this is equal to the `DEPLOYMENT_PATH` value from the `.env.production` file. This script will create all of the required NGINX configuration, and will install a SSL certificate as well. So some more certbot related questions will be prompted as well. When you have completed all of the steps, your website will be accessible immediately.

# Deploy
To deploy with this flow, you simply run `yarn deploy`, this will build the project and deploy it to the location as described in the .env.production file. It will automatically create a back-up of the current installation before updating it with the new version, and it will also automatically clean up old versions. You can use the MAX_BACKUPS to determine how many old versions you'd like to keep.