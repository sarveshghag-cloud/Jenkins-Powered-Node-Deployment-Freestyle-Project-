# Jenkins Powered Node Deployment (Freestyle Project)
---

***Jenkins Powered Node Deployment is a CI/CD automation project that demonstrates how a Node.js application can be automatically built and deployed using a Jenkins Freestyle Job.***


## Architecture Workflow

![](./IMG/node-deploy.drawio.png)

---

## Tech Stack


- Node.js – Backend Application

- Jenkins (Freestyle Job) – Automation Tool

- Git & GitHub – Version Control

- Linux (Ubuntu) – Deployment Environment

- Shell Script – Automation Commands

- PM2  – Process  run at background Manager

---

## Jenkins Freestyle Job Setup

### Step 1: Run jekins Ec2 server 
- Add 3000 port number to security group for nodejs

![](./IMG/ec2.png)
![](./IMG/add-3000-sg.png)



### Step 2:  Create New Job

1. Open Jenkins Dashboard
2. Click New Item

3. Enter job name

4. Select Freestyle Project

5. Click OK

![](/IMG/job-1.png)

### Step 3: Build Steps 

01-node-install-job
- Click on build step
- select excute shell 
- command
```
sudo apt update
sudo apt yum install nodejs -y 
sudo apt yum install npm -y 
sudo apt yum install -g pm2 
```
![](./IMG/node-install-job.png)

### Step 4: Post build Action 
 
- click on post build action 
- Build other project 
- Give exact name as other job name 
- select Trigger only if build is stable 
- click save

![](/IMG/post-build-label.png)

### Step 5 : Install Git pulgin
- Go to jenkins setting 
- select pulgin 
- search git 
- install it 
- check restart jekins 

![](./IMG/install%20git-%20pulgin.png)
![](./IMG/restart-jenkin.png)

### Step 6 : Copy the url of repo from Github

- Go to github 
- copy the repo url of project 

Create 2nd Job name - 02-node-clone
- select git 
- paste the repository URL here 
- click save

![](./IMG/git-url.png)

click on post build action 
- Build other project 
- Give exact name as other job name 
- select Trigger only if build is stable 
- click save

![](/IMG/post-build-label.png)
--- 

Create 3rd 03-node-dependency-install
- Click on build step
- select excute shell 
- /var/lib/jenkins/workspace/ is a default directory of jenkins 
- command
```
cd /var/lib/jenkins/workspace/02-node-clone
npm install 
```
![](./IMG/node-dependancy-job.png)

click on post build action 
- Build other project 
- Give exact name as other job name 
- select Trigger only if build is stable 
- click save

![](/IMG/post-build-label.png)

Create 4th 04-node-deploy
 - Click on build step
- select excute shell 
- command 
```
cd /var/lib/jenkins/workspace/02-node-clone
sudo pm start app.js --name node-app || pm2 restart node-app
```
- click on SAVE

### Step 7 : Jobs Created 

![](./IMG/jobs.png)

### Step 8: Run the job 
- Go to 1st job ' node-install '
- Click on BUILD NOW
- to check the status of script 
- click on running jobs 
    - select output 
- check the status of your job

### Step 9 : Output 
- Copy the public ip of ec2 instance
- paste on browser 
- add 3000 port after public ip 
- example- 
    31.213.2.0:3000
    
![](./IMG/output.png)











