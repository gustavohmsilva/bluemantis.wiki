For setting up MantisBT in your local environment in order to test your contribution as a developer (currently still necessary), you can just use this docker-compose:   
```
mantisbt:
  image: xlrl/mantisbt:latest
  ports:
    - "8989:80"
  links:
    - mysql
  volumes:
    - ./config:/var/www/html/config
    - ./custom:/var/www/html/custom
  restart: always

mysql:
  image: mariadb:latest
  environment:
    - MYSQL_ROOT_PASSWORD=root
    - MYSQL_DATABASE=bugtracker
    - MYSQL_USER=mantisbt
    - MYSQL_PASSWORD=mantisbt
  volumes:
    - ./mysql:/var/lib/mysql
  restart: always
```   

Just create a file named docker-compose.yml at the folder in which your project was "git cloned" in your local machine and run docker-compose up -d. This will be enough for docker to download the necessary files, start the containers, make the MantisBT available at localhost:8989 and  setup the necessary database.   

After that, at least for the first time, you will be required to open the address: http://localhost:8989/admin/install.php to configure the connection and configuration of the database.   

With the setup configured, the folders config, custom and mysql will be created in your repository. PR with this content will be denied. You must add the necessary files to .gitignore.   

```
# BlueMantis irrelevant files
docker-compose.yml
config/
custom/
mysql/
```