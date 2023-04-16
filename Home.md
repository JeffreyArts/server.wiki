# Webserver setup
This document guides you through me personal preferred set-up for running my project web server, we take a fresh installation of Ubuntu 22.04 as the basis.

### 1) Install Packages

```
sudo apt-get update

# NGINX
sudo apt-get install nginx

# NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 16

# PM2
npm install pm2 -g

# Yarn
npm install yarn -g

# Unzip
sudo apt-get install unzip

# Certbot
 sudo snap install core; sudo snap refresh core
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

### 2) Create Web Group and Add Users
```
sudo groupadd web
sudo usermod -a -G web sjeffff
sudo usermod -a -G web www-data
```

### 3) Setup Architecture
```
sudo mkdir /var/www/strapi
sudo mkdir /var/www/vite
sudo chown sjeffff:web /var/www/vite
sudo chown sjeffff:web /var/www/strapi
```


### 4) Install [nginx-helper-scipts](https://github.com/JeffreyArts/nginx-helper-functions)
These scripts help to automate some steps for creating NGINX configuration files. Install them for user sjeffff.
```
if [ ! -d ~/bin ]; then mkdir ~/bin; echo "export PATH=\$PATH:~/bin" >> ~/.bash_profile; fi && cd ~ && git clone https://github.com/JeffreyArts/nginx-helper-functions.git && cp nginx-helper-functions/* ~/bin/ && chmod +x ~/bin/* && source ~/.bash_profile
```

### 5) Prepare pm2 deployment
On default, Ubuntu doesn't allow to loading the entire .bashrc file. This is required though for succesfully running the pm2 deploy script. In order to make that script run succesfully, please comment out (or remove) the following lines in the `~/.bashrc` file so they are no longer escaping the script when pm2 tries to load it.
```
# If not running interactively, don't do anything
case $- in
    *i*) ;;
      *) return;;
esac
```


## Deploy Static Vite Site
    - Add deploy.sh script to root of the Vue project
    - Update package.json by adding script "deploy": "bash deploy.sh" to scripts
    - Create a .env.production file based on your .env file with the following lines:
        ```
        DEPLOYMENT_USER=<user>
        DEPLOYMENT_HOST=<host>
        DEPLOYMENT_PATH=/var/www/vite/<name>
        MAX_BACKUPS=5
        ```
    - Note: Prefix 'vite' could be 'Wordpress' for a WP website
    - Login to the web server and run `create_static_site <sub>.<domain>.<ext>`
    - This will prompt you for the path where the project is located (same as DEPLOYMENT_PATH)

## Deploy Strapi Application
    - [Instructions for deploying a Strapi application]
    - 

## Notes 
**NGINX Functions**
```
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo tail -f /var/log/nginx/access.log

# Test config file
sudo nginx -t
```

**Add Local SSH Key to Remote Known Hosts**
```    
ssh-copy-id <user>@<host>
```
