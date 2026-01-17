# **Registration form Deployment on AWS**


___

## **INTRODUCTION** :

This project focuses on deploying a  **Registration Form application**  on AWS, providing hands-on experience with cloud infrastructure and real-world web deployment. In today's digital world, user registration forms are the backbone of almost every web application, enabling secure collection of user information for authentication, personalization, and communication. This web application can be hosted on cloud infrastructure using **AWS EC2**, along with **Nginx** as a server and **MriaDB** as database.

This project focuse on cloud deployment concepts such as web server configuration, database setup and application hosting on public IP using AWS
___

#### **To deploy a Registration Form application on AWS by:**
- Creating an EC2 instance
- Installing & configuring Nginx
- Setting up a database
- Creating a registration table
- Connecting frontend with backend database
___
## **ARCHITECTURE** :

![](./img/reg.drawio%20(1).png)

## **Technologies Used**

-  AWS EC2 - Cloud Virtual Server
-  Nginx - Web Server & reverse proxy
-  MySQL Database - Database for storing user information
-  HTML, CSS, JavaScript - Frontend
-  Amazon Linux - Operating Sustem
-  PHP - Backend Language

___

## **STEP-BY-STEP IMPLEMENTATION**

**Step 1: Create EC2 Instance**

1. Login to **AWS Management Console**
2. Go to **EC2 → Launch Instance**
3. Choose **Amazon Linux 2 AMI**
4. Instance type: `t3.micro` (Free Tier)
5. Create / Select Key Pair
6. Allow security group rules:
   - HTTP (Port 80)
   - SSH (Port 22)
7. Launch the instance 


![](./img/Screenshot%202025-12-22%20201619.png)
___

**Step 2: Connect to EC2 Instance**

```bash
ssh -i your-key.pem ec2-user@<public-ip>
```
![](./img/Screenshot%202025-12-23%20223535.png)

____

**Step 3: Install & Start Nginx**
```bash

sudo yum update -y
sudo yum install nginx1 -y
sudo systemctl start nginx
sudo systemctl enable nginx

```
![](./img/Screenshot%202025-12-23%20223902.png)


 Open browser and visit :
```
http://<Ec2-public-IP>
```
![](./img/Screenshot%202025-12-23%20224127.png)



 Nginx Welcome Page should appear
___

**Step 4: Deploy Registration Form**

- Go to Nginx root directory:
```
cd /usr/share/nginx/html
```
- Create project files:
```
sudo nano index.html
```
- Restart Nginx:
```bash
sudo systemctl restart nginx
```
___

**Step 5: Install MySQL Database**

MySQL is a relational database used to store user registration data.
```

sudo yum install mariadb105-server -y
sudo systemctl start mariadb
sudo systemctl enable mariadb

```


![](./img/Screenshot%202025-12-24%20211736.png)

___

**Step 6: Create Database & Password**

Set password for MySQL user to secure access, then create a database to store data. Data stored in Structured formate in Database.
```
sudo mysql

alter user root@localhost identified by 'root';
CREATE DATABASE FCT;
```
___

**Step 7: Create Registration Table**
- Login to MariaDB

       mysql -u root -p
- Create Registration Table


      
      create table user(id int primary key auto_increment , name varchar(15), email varchar(50), website varchar(300), comment varchar(300), gender varchar(15), unique(email));



![](./img/Screenshot%202025-12-25%20192856.png)
___

**Step 8: Install PHP & MySQL Connector**

PHP is used to server side processing. php-mysqlnd allows PHP to connect to MySQ. Install connector also, PHP need dependence software so install php-fpm as well.
```

yum install php -y
sudo yum install php8.4-mysqlnd.x86_64 -y
sudo systemctl start php-fpm
sudo systemctl enable php-fpm
```

![](./img/Screenshot%202025-12-24%20212758.png)

___


**Step 9: Create signup.html & submit.php file**

- **Path: /usr/share/nginx/html/**
```
- sudo nano signup.html
```
The signup.html file serves as the user interface for registration, allowing users to enter their details, which are then sent to the backend PHP script for storage in the database.” When deployed on AWS EC2, signup.html acts as the entry point of the web application.
```
- sudo nano submit.html
```
“The submit.php file processes the data submitted from the signup form and securely stores it in the MySQL database, acting as the backend engine of the registration system.”
___

**Step 10: Open browser and visit** 
```
http://Ec2-public-IP/signup.html

```

![](./img/Screenshot%202025-12-25%20194028.png)

___

**Step 11: Verify Record successful or not**


![](./img/Screenshot%202025-12-25%20195126.png)

___

**Step 12: Verify Data in MySQL**

- “All user data submitted through the Signup Form is successfully stored in the MySQL users table hosted on AWS"
- “The submit.php script processes the form data and inserts it securely into the database.”
- “Data can be retrieved using a simple SQL SELECT * FROM user; query, confirming successful storage.”

```
- sudo mysql -u root -p
- use FCT;
- select * from user;
```
![](./img/Screenshot%202025-12-25%20195930.png)

___
#### **CONCLUSION -** 

- The project successfully demonstrates the deployment of a signup system on AWS.
- It helps understand cloud hosting, web development, database integration, and security practices.
- This project is ideal for beginners to learn practical implementation of web applications on cloud platforms.

____