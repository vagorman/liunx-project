# liunx-project
Notes App Project Documentation 
1. Project Overview

The Notes App is a simple web application that allows users to add, edit, and delete notes. Each note has:

A title (like the date or note name)

The content (what the user wants to write)

A created timestamp

The app is built using Python, Flask, and MariaDB, and is hosted on AWS EC2.

2. Technologies Used

Backend: Python 3.12, Flask 3.1

Database: MariaDB

Frontend: HTML, CSS (basic styling)

Hosting / Server: AWS EC2

Backup Storage: Mounted volume /backup

3. EC2 Instance Setup

Launch an EC2 instance (Amazon Linux 2 or Ubuntu).

Configure security group to allow HTTP (port 5000) and SSH (port 22).

SSH into the instance:

ssh -i your-key.pem ec2-user@<EC2_PUBLIC_IP>


Update the system and install dependencies:

sudo yum update -y
sudo yum install python3 mariadb-server mariadb -y

4. Python Environment Setup

Go to your project folder (create it if needed):

mkdir ~/notes_app
cd ~/notes_app


Create a Python virtual environment and activate it:

python3 -m venv venv
source venv/bin/activate


Install Flask:

pip install Flask mysql-connector-python

5. Database Setup (MariaDB)

Start MariaDB:

sudo systemctl start mariadb
sudo systemctl enable mariadb


Log in and create database and user:

CREATE DATABASE notes_db;
CREATE USER 'notes_user'@'localhost' IDENTIFIED BY 'StrongPassword123';
GRANT ALL PRIVILEGES ON notes_db.* TO 'notes_user'@'localhost';
FLUSH PRIVILEGES;


Create the notes table:

USE notes_db;

CREATE TABLE notes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255),
    note_text TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

6. Flask App Setup

Create your app files:

notes_app/
├─ app.py
├─ templates/
│  └─ index.html
├─ static/
│  └─ css/
│     └─ style.css
├─ venv/


Run the app:

source venv/bin/activate
flask run --host=0.0.0.0


Access in browser:

http://<EC2_PUBLIC_IP>:5000

7. Mounted Volume /backup Setup

Check available disks:

lsblk


Create mount point:

sudo mkdir -p /backup


Mount the volume:

sudo mount /dev/nvme1n1 /backup


Make it permanent:

sudo nano /etc/fstab


Add line:

/dev/nvme1n1  /backup  ext4  defaults,nofail  0  2


Verify mounted:

df -h

8. Database Backup to /backup

Create a backup:

mysqldump -u notes_user -p notes_db > /backup/notes_db_backup.sql


Verify:

ls -lh /backup
head /backup/notes_db_backup.sql
