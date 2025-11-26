# PHP Registration Form Deployment using LEMP Stack 🚀

This project demonstrates how to **deploy a registration form** using the **LEMP stack** (Linux, Nginx, MariaDB, PHP) on **Amazon Linux**.  
It includes:
- A shell script (`LEMP.sh`) to install and configure required services.
- A signup form (`signup.html`).
- A PHP script (`submit.php`) to handle form submissions and store data in a **MySQL database**.

---

## ➤ Prerequisites
Before starting, ensure you have:
- An **Amazon Linux EC2 instance** running.
- **Root or sudo access** to install and manage packages.
- Port **80** open in the **EC2 Security Group** for HTTP traffic.

---

## ➤ Steps to Deploy

### Step 1. Clone/Upload the Files
Upload the following files to your EC2 instance:
- `LEMP.sh`
```
 sudo yum update -y
 sudo yum install nginx mariadb105-server php -y
 sudo systemctl start nginx mariadb php-fpm
 sudo systemctl enable nginx mariadb php-fpm
```

- `signup.html`
- `submit.php`

Make sure that `signup.html` and `submit.php` inside the Nginx default directory:
```bash
ls /usr/share/nginx/html/
```
![signup.html` and `submit.php](./pictures/1.png)

---
### Step 2. Run the LEMP Installation Script
Run the script:
- You can run the script using the following method:
```
sudo bash LEMP.sh
```
![Run the LEMP](./pictures/2.png)

---

### Step 3. Create the Database

- Log into MySQL:
```
sudo mysql -u root -p
```
![Log into MySQL](./pictures/3-1.png)

- Create a database and table:
```
CREATE DATABASE FCT;
USE FCT;

CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(20),
    email VARCHAR(100),
    website VARCHAR(255),
    gender VARCHAR(6),
    comment VARCHAR(100)
);
```
![Create a database and table](./pictures/3-2.png)

---

### Step 4.Install PHP Database Connector
Install the PHP MySQL extension: 
```
sudo yum install php8.4-mysqlnd.x86_64 -y
```
![Install PHP Database Connector](./pictures/4.png)

---

### Step 5.Restart All Services
Restart Nginx, MariaDB, and PHP-FPM to apply changes after installation.

```
sudo systemctl restart nginx
sudo systemctl restart mariadb
sudo systemctl restart php-fpm
```
![Restart All Services](./pictures/5.png)

---
### Step 6.Access the Form in Browser

Open your browser and navigate to:
```
http://<EC2-Public-IP>/signup.html
```
- Fill in the form and submit.
![form](./pictures/6-1.png)

- If successful, the submitted data will be saved in the MySQL database and displayed on the result page.
![form](./pictures/6-2.png)

---

### Step 7. Verify Data in Database
Check the saved data in the database:
```
select * from users;
```

![DB](./pictures/7.png)

---

### ➤ Project Structure
```
registration-form-deployment/
│
├── LEMP.sh         # Shell script to install and configure LEMP stack
├── signup.html     # Registration form frontend
└── submit.php      # Backend to handle form submissions
```

--- 

### ➤ Summary
This project walks through the complete process of deploying a registration form using the LEMP stack (Linux, Nginx, MariaDB, PHP) on Amazon Linux EC2.
You learned how to:
- Install and configure LEMP components using a shell script.
- Create and manage a MySQL database for storing form data.
- Build a basic frontend form and connect it with a backend PHP script.
- Host and access the form through a public IP using Nginx.
- Verify the submitted data directly in the database.
By following this guide, you now have a working setup to host dynamic web applications in the cloud.

### ➤ Final Thoughts
This project gave a hands-on understanding of deploying a dynamic web application using the LEMP stack on AWS EC2. With Nginx as a web server, MariaDB for data storage, and PHP for backend processing, you’ve built a fully functional registration form. This setup forms a solid foundation for hosting real-world projects.