# 🚀Node.js Deployment Freestyle Project Using Jenkins
Automating your Node.js app deployment with Jenkins helps you deliver updates faster and more reliably.
In this tutorial, you will learn how to set up Jenkins freestyle projects.
Jenkins will pull your code from GitHub, install the needed packages, and deploy your Node.js app.
You will use pm2 to run and manage your app.

<hr>

### Setting Up Jenkins Freestyle Project
We will create four Jenkins freestyle jobs to automate the deployment pipeline:

* Job-1: ___setup-env___: install node, npm and pm2
      
* job-2: ___node-pull-repo___: Pull source code from Git.

* job-3: ___node-install-deps___: Install Node.js dependencies.

* job-4: ___node-deploy-app___: Deploy the Node.js application using PM2.
<hr>

### Job-1: setup environment
* Click New Item.
* Enter name: `setup01-env`.
* Choose Freestyle project, click OK.

![](./img/setup01-env.png)

* __Bulid Steps__ > __Execute shell:__
```
sudo apt install nodejs -y
sudo apt install npm -y
sudo npm install -g pm2
```
![](./img/setup2-env.png)

* __Add Post-bulid Action__ > __Bulid other project__
  
  - Enter downstream job's name: `node-pull-repo`

  - Then click save


<hr>

### Job-2: Pull repo from github
* Click New Item.
* Enter name: `node-pull-repo`.
* Choose Freestyle project, click OK.

![](./img/node-pull-repo.png)

* Source Code Management, select __Git__.
* Enter your Git repository URL, e.g.: https://github.com/iamtruptimane/node-js-app-CICD.git

* __Branch:__ `main`

![](./img/repository-url.png)

* __Add Post-bulid Action__ > __Bulid other project__
  
  - Enter downstream job's name: `node-install-deps`

  - Then click save

<hr>

### Job-3: Install Dependencies
* Click New Item.
* Enter name: `node-install-deps`.
* Choose Freestyle project, click OK.

![](./img/node-install-deps.png)

* __Bulid Steps__ > __Execute shell:__
```
cd /var/lib/jenkins/workspace/node-pull-repo
sudo npm install
```

![](./img/nodes-deploy.png)

* __Add Post-bulid Action__ > __Bulid other project__
  
  - Enter downstream job's name: `node-deploy-app`

  - Then click save
  
<hr>

### Job-4: Install Dependencies
* Click New Item.
* Enter name: `node-deploy-app`.
* Choose Freestyle project, click OK.

![](./img/node-deploy-app.png)

* __Bulid Steps__ > __Execute shell:__
```
cd /var/lib/jenkins/workspace/node-pull-repo
pm2 start app.js --name node-app || pm2 restart node-app
```
![](./img/node-deploy-app2.png)

- Then click save

<hr>

### Running the Pipeline
1. Go to Jenkins dashboard.
2. Click on __setup01-env__.
3. Click __Build Now__.
4. This will trigger the downstream jobs in order:
   * __setup01-env__ (install node, npm and pm2)
   * then __node-pull-repo__ (pull code),
   * then __node-install-deps__(install dependencies),
   * then __node-deploy-app__(deploy app).

   ![](./img/finals-setup.png)

   ### Access Application
open browser and go to

```
<Public-IP>:3000
```
![](./img/browser.window.png)

<hr>

### Conclusion
By setting up Node.js deployment on Jenkins using freestyle projects, you’ve built a simple yet effective Freestyle pipeline that automates pulling code from a repository, installing dependencies, and deploying the application with pm2.

<hr>
