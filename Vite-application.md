For a Vite application, only the `dist` directory will be uploaded to the server. The [deploy script](https://github.com/JeffreyArts/server/blob/main/deploy.sh) will handle all of this. 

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

3) Add `{"deploy": "bash deploy.sh"}` to your package.json file

Since all off the credentials are located in the `.env.production` file, it is safe to commit the deploy.sh file to your repo. The `.env.production` should be added to your `.gitignore` preferably.

4) Run `yarn deploy` to deploy upload the project to the remote server.

## Remove environment
(wip)