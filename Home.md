Welcome to the ABC wiki!

Initial concept (Napkin diagram):

![napkin diagram](https://user-images.githubusercontent.com/11805422/52318499-c34bce80-2992-11e9-8b50-0f2b5ad3496c.png)

Architecture:

![architecture diagram](https://user-images.githubusercontent.com/11805422/52318541-f42c0380-2992-11e9-89b7-f4bc8f11f3b2.png)

## User Story:
1. User will be able to create Tweets once logged in
2. One will be able to search for other users and follow them
3. Top tweets will appear on feed based on follow interests of user.
4. Current news trends will be displayed to user

## Installation:

### Requirements Installation:
These requirements are necessary for the whole set of micro-services to run

Mac:
```
1. MongoDB: brew install mongodb
2. Maven: brew install maven
3. Java: brew cask install java
```
Debian:

```
1. MongoDB:
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 9DA31620334BD75D9DCB49F368818C72E52529D4
echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org
2. Maven:
sudo apt install maven
3. Java:
sudo apt install openjdk-8-jdk
```
### User Management Service:

### Tweet Management Service:
* Uses: Java 8, Maven, MongoDB
* Run Strategy:
  ```
  git clone https://github.com/airavata-courses/ABC.git
  cd ABC/
  git checkout develop-feed-service
  ```
  Mac:
  ```
  1. brew services start mongodb
  2. cd ABC/FeedService
  3. mvn package
  4. java -jar ABC/FeedService/target/feedservice-*.jar
  ```
  Debian:
  ```
  1. sudo service mongod start
  2. cd ABC/FeedService
  3. mvn package
  4. java -jar ABC/FeedService/target/feedservice-*.jar
  ```

### News Service: