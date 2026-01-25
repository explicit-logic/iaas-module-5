# Java App Deployment on DigitalOcean

***Technologies used:*** DigitalOcean, Linux, Java, Gradle

***Project Description:*** This project demonstrates how to deploy a Java Gradle application to a DigitalOcean droplet using basic cloud and Linux concepts.

---

## Deployment Steps

### 1. Clone the Java application repository

```sh
git clone https://gitlab.com/twn-devops-bootcamp/latest/05-cloud/java-react-example
cd java-react-example
```


### 2. Build the project

![Build Project](./images/build-project.png)


### 3. Add your public SSH key to DigitalOcean

Copy your SSH key:
```sh
cat ~/.ssh/id_rsa.pub
```
Add it here: https://cloud.digitalocean.com/account/security

### 4. Create an Ubuntu Droplet

Choose a basic Ubuntu image and attach your SSH key.

![Droplet](./images/droplet.png)

### 5. Connect to the droplet and install Java

```sh
ssh root@<DROPLET_IP>
apt update && apt install -y openjdk-17-jre-headless
```

### 6. Create a dedicated `app` user (security best practice)

```sh
adduser app
usermod -aG sudo app
```

### 7. Configure SSH access for the app user

```sh
su - app
mkdir ~/.ssh
vim ~/.ssh/authorized_keys
```
Paste your public SSH key into authorized_keys.

### 8. Deploy and run the Java application

Copy the JAR file to the droplet:
```sh
scp build/libs/java-react-example.jar app@<DROPLET_IP>:/home/app
```

Run the application:
```sh
ssh app@<DROPLET_IP>
java -jar java-react-example.jar
```

![Deploy](./images/deploy.png)

### 9. Configure the firewall

Allow the following ports:

`22` - SSH

`7071` - Java Application

![Firewall](./images/firewall.png)

Attach the firewall to your droplet.

### 10. Access the application

Open your browser and navigate to:
```cpp
http://<DROPLET_IP>:7071
```

![App](./images/app.gif)


### Outcome

A Java Gradle application successfully deployed and running on a DigitalOcean droplet using basic cloud infrastructure and Linux administration practices.

---
Reference: https://www.techworld-with-nana.com/devops-bootcamp
