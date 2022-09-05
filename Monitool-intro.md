Welcome to the monitool-frontend wiki!

# Project Structure
## Docker
The project is just a three docker images:
- Reverse proxy: contains a reverse proxy base on a nginx-brotli image
- monitool-backend: contains the node daemon.
- couchdb:2 official image.

Migrations of the database are handled by the NodeJS daemon itself when it starts (there is a locking mechanism in place to avoid multiple nodes running the same migration in parallel).

# About devops
A continuous deployement and integration have been set up with Travis for the Monitool API. For the moment the CI/CD of the front is still handle by Gitlab CI/CD because the new front is still on Gitlab but this will change during June in order to have everything handled by Travis.

The API is not anymore running with Docker image, the full API is deployed on the server.

The versionning is not included in the CI/CD.

# Servers
Two VMs are used: one for the production server and another for the training server

They are configured in the same way:
- Docker in Swarm mode running all containers
- A nginx reverse proxy (out of docker) doing SSL termination.

The SSL certificates are issued by Let’s encrypt. Certbot is installed on the VM directly, and a crontab is renewing the certificates and reloading nginx.

Note that:
- Volumes are stored locally on the VM (NOT using Azure block storage for CouchDB)
- The base image was a Ubuntu 16.04
- It should be running updates automatically
- All ports are closed besides SSH / HTTP / HTTPS

# About backups

Backups are handled by snapshoting the whole prod VM on a regular basis (with Azure).
The configuration can be easily changed from portal.azure.com.

A way to just backup the database in order to make a database migration is to connect to the couchdb container and to copy the database with the command sudo docker cp CONTAINER_NAME:/opt/couchdb/data . You can export this folder via scp command to another environment and replace the folder in which one the couchcb container is pointing by this new folder

The retention policy was to keep a daily snapshot for a couple weeks, then weekly for a couple years, but it should be checked.

# Getting access

Log in in portal.azure.com
There is a feature there to add a SSH pubkey to the VM.

The username is “medecinsdumonde”.
Then just run
- ssh reliefapplications@monitool.medecinsdumonde.net --> production
- ssh reliefapplications@52.148.234.173 --> uat
- ssh medecinsdumonde@monitool-training.medecinsdumonde.net --> training

# New way of deploying manually the first time : 

1. Deployment of the front
    - In you local, in the monitool-frontend project --> npm run build –prod (the configuration chosen is prod because we consider that we deploy in prod environment but it could have been uat)
    - Sudo Scp -r dist medecinsdumonde@monitool.medecinsdumonde.net:/var/www/html

2. Deployment of the backend
    - ssh medecinsdumonde@monitool.medecinsdumonde.net
    - Cd /var/www/html
    - Git clone git@github.com:medecins-du-monde/monitool.git    --> api (By default, the branch is master which is ok for the prod environment, if you are deploying in another environment, you have to take the correct branch).
    - Cd monitool
    - Cp compose-production.yml.dist compose-production.yml (this file will be used for the production and uat environment. For the training and dev environment, the compose-develop.yml.dist will be used).
    - Fill all the parameters in the compose-production.yml file with the real values
    - Make sure to be in the docker folder before executing the next command
    - sudo docker stack deploy --resolve-image never -c compose-production.yml monitool-prod


Setting up the server : 

- Install nginx
- Configure the nginx
- Install certbot
- Sudo nginx –t --> Test if you have any error in your configuration
- Sudo nginx –certbot
- Sudo nginx –t --> Test again if everything is still ok
- Sudo service nginx restart


# New way to send update of the application manually on the server : 

We suppose that you have already merged your tickets in the dev branch and then merged the dev branch in the uat branch. You have deployed the uat branch in the uat environment and tested everything. You got this approval from the MDM team to deploy in production.


1. Update of the front

    You will do that only if the front has been updated

    In local : 

    - cd monitool-frontend
    - npm run build –prod
    - Sudo Scp -r dist medecinsdumonde@monitool.medecinsdumonde.net:/var/www/html


2. Update of the back

    You will do that only if the back has been updated

    Check in local that the master branch everything Is up date

    Then, everything will be done directly from the server : 

    - ssh medecinsdumonde@monitool.medecinsdumonde.net
    - Cd /var/www/html/monitool
    - Git checkout master
    - Git pull origin master
    - Cd docker
    - sudo docker stack deploy --resolve-image never -c compose-production.yml monitool-prod

# Links 

- [Trello](https://trello.com/b/9oMHRXiM/mdm-france-monitool) is shared with the client for ticket management
- Frontend repository on [GitHub](https://github.com/pedrodiogo219/monitool-frontend)
- Backend (and legacy frontend) repository on [GitHub](https://github.com/pedrodiogo219/monitool)
