**Building a CI/CD Pipeline with Jenkins, Ansible, and SonarQube for Quality Gates.**

Install the blue ocean Jenkins plugin.

<img src="images/media/image1.png" style="width:6.5in;height:2.78681in" />

Connect your repo to blue ocean and test access.

1.Create a deploy folder inside the ansible project.

Mkdir deploy

<img src="images/media/image2.png" style="width:6.417in;height:1.55216in" />

2.Create a Jenkinsfile inside the deploy folder

\#touch Jenkinsfile

<img src="images/media/image3.png" style="width:6.22949in;height:2.3022in" />

Content of Jenkinsfile

<img src="images/media/image4.png" style="width:3.32309in;height:2.94807in" />

Edit the pipeline and put the Path to the Jenkinsfile

Deploy/Jenkinsfile

<img src="images/media/image5.png" style="width:6.5in;height:3.875in" />

<img src="images/media/image6.png" style="width:6.5in;height:4.66806in" />

<img src="images/media/image7.png" style="width:6.5in;height:2.10069in" />

Run the Jenkins job

<img src="images/media/image8.png" style="width:5.86489in;height:6.2399in" />

Create a new branch in the repo.

\$ git checkout -b feature/jenkinpipeline-stage

<img src="images/media/image9.png" style="width:5.94822in;height:0.57295in" />

Run the pipeline job again and view the output.

<img src="images/media/image10.png" style="width:6.5in;height:1.73542in" />

<img src="images/media/image11.png" style="width:6.5in;height:2.29514in" />

Push the latest code on branch feature/jenkinspipeline-stsge to github

<img src="images/media/image12.png" style="width:6.5in;height:1.05278in" />

<img src="images/media/image13.png" style="width:6.5in;height:1.80903in" />

Create a pull request and merge the latest into the main branch.

<img src="images/media/image14.png" style="width:6.5in;height:2.47639in" />

<img src="images/media/image15.png" style="width:6.5in;height:4.44653in" />

Merge Pull Request.

<img src="images/media/image16.png" style="width:6.5in;height:1.56944in" />

<img src="images/media/image17.png" style="width:6.5in;height:2.71597in" />

Go Back to the terminal and checkout to the main and pull the latest change form github

<img src="images/media/image18.png" style="width:6.5in;height:2.30486in" />

Create a new branch and add a stage to the package, deploy and cleanup on the jenkins file.  
<img src="images/media/image19.png" style="width:6.5in;height:1.93403in" />

My Jenkins file updated with the stages

<img src="images/media/image20.png" style="width:5.34627in;height:4.86111in" />

Push the latest changes to github.

<img src="images/media/image21.png" style="width:6.5in;height:3.42361in" />

Verify form Blue ocean that all stages are working fine.

<img src="images/media/image22.png" style="width:6.5in;height:1.8875in" />

All stages working as expected.

<img src="images/media/image23.png" style="width:6.5in;height:2.19236in" />

After verifying all your pipeline stages are working as expected. Merge the changes to main branch.

<img src="images/media/image24.png" style="width:6.39949in;height:2.68056in" />

Run the pipeline again and check the status of main branch should show all stages added.  
<img src="images/media/image25.png" style="width:6.5in;height:2.17847in" />

**Section2**

Install ansible plug in on Jenkins and Jenkins UI.

<img src="images/media/image26.png" style="width:5.24747in;height:1.14648in" />

<img src="images/media/image27.png" style="width:5.56834in;height:1.64254in" />

Add ansible to global tools on Jenkins UI

<img src="images/media/image28.png" style="width:2.89079in;height:1.86638in" />

Edit the Jenkins file to add parameters

<img src="images/media/image29.png" style="width:4.73611in;height:2.84268in" />

<img src="images/media/image30.png" style="width:5.02972in;height:3.37117in" />

Then run the ansible job against the dev playbook to see the results.

<img src="images/media/image31.png" style="width:5.04029in;height:2.42698in" />

<img src="images/media/image32.png" style="width:6.5in;height:1.74653in" />

Try to change to Sit and view the results as well.

<img src="images/media/image33.png" style="width:4.38194in;height:1.95469in" />

<img src="images/media/image34.png" style="width:5.80891in;height:1.75757in" />

Add tags to the Ansible Jenkins pipeline and run the pipeline again.

<img src="images/media/image35.png" style="width:5.82322in;height:2.89598in" />

<img src="images/media/image36.png" style="width:5.06276in;height:4.01062in" />

<img src="images/media/image37.png" style="width:6.18442in;height:3.39284in" />

*** CI/CD pipeline for a TODO application.***

Fork the todo github repo to your github account.

<img src="images/media/image38.png" style="width:6.5in;height:1.78611in" />

Install apache and php dependencies

<img src="images/media/image39.png" style="width:5.47945in;height:2.05219in" />

Install Plot plugin on jenkins

<img src="images/media/image40.png" style="width:6.5in;height:1.56597in" />

Install artifactory plugin on jenkins

<img src="images/media/image41.png" style="width:6.5in;height:1.44236in" />

I Installed jfrog on an Ubuntu 24.04 vm .

- apt install openjdk-8-jdk -y

- java -version

- wget https://jfrog.bintray.com/artifactory/jfrog-artifactory-oss-6.9.6.zip

- apt install unzip -y

- unzip -o jfrog-artifactory-oss-6.9.6.zip -d /opt/

- cd /opt/artifactory-oss-6.9.6

- ./bin/artifactory.sh start

<img src="images/media/image42.png" style="width:6.5in;height:1.57361in" />

<img src="images/media/image61.png" style="width:5.08139in;height:2.6851in" />

Configure the Artifactory in Jenkins. Since my artifactory server and Jenkins server are different there is a need to allow communication between the two.

<img src="images/media/image44.png" style="width:6.5in;height:2.79722in" />

<img src="images/media/image45.png" style="width:6.5in;height:1.52361in" />

Craete a Jenkinfile in the php to do repo

<img src="images/media/image46.png" style="width:6.5in;height:0.69514in" />

Create a multi branch in Jenkins.

<img src="images/media/image47.png" style="width:6.5in;height:2.23056in" />

Configure the Database.

On the db server create user homestead

<img src="images/media/image48.png" style="width:5.02109in;height:1.96885in" />

Configure the php .env file with the credentials and test the pipline.

<img src="images/media/image49.png" style="width:5.45287in;height:3.09287in" />

<img src="images/media/image50.png" style="width:6.5in;height:1.08333in" />

Log in to the database and check the tables you should see tasks table.

<img src="images/media/image51.png" style="width:5.95864in;height:2.71889in" />

Update the Jenkinsfile to include unit tests.

<img src="images/media/image52.png" style="width:4.51586in;height:1.51879in" />

<img src="images/media/image53.png" style="width:4.72386in;height:2.38918in" />

**Phase 3: Code quality analysis.**

Add a code analysis step on the Jenkins file and Rerun the pipeline.

<img src="images/media/image54.png" style="width:5.28627in;height:1.86488in" />

<img src="images/media/codecoverage.png" style="width:5.14712in;height:2.69179in" />
<img src="images/media/codecoverage1.png" style="width:5.14712in;height:2.69179in" />

<img src="images/media/image56.png" style="width:5.55364in;height:4.70042in" />

Plot the data using the Plot plugin in Jenkins UI.

Update the Jenkinsfile with the plot code

<img src="images/media/image57.png" style="width:5.96068in;height:4.24762in" />

The plot is now visible on the pipeline  
<img src="images/media/image58.png" style="width:6.5in;height:5.51597in" />

Bundle the application code into an artifact and send it to artifact registry.

<img src="images/media/image59.png" style="width:5.39003in;height:4.11911in" />

<img src="images/media/image60.png" style="width:6.5in;height:2.63889in" />

Publish the resulting zip file into artifact server.

<img src="images/media/image43.png" style="width:6.5in;height:3.83819in" />

***Deploy the application to Dev environment.***

Used the **todo-pipeline** job for CI (build, test, analyze, package) and had it trigger **ansible-job** to deploy to dev.

<img src="images/media/image62.png" style="width:6.5in;height:3.02014in" />

<img src="images/media/image63.png" style="width:6.5in;height:3.24722in" />

<img src="images/media/image64a.png" style="width:5.92178in;height:3.87889in" />

**CONFIGURING SonarQube.**

Using ansible to install Sonarqube and postgress database on sonar instance.

<img src="images/media/image65.png" style="width:3.80228in;height:1.11464in" />

<img src="images/media/image66.png" style="width:5.18777in;height:0.83338in" />

Install postgress using ansible

<img src="images/media/image67.png" style="width:6.5in;height:3.45556in" />

Create a database called Sonar and user sonar and grant all privileges to the database.  
<img src="images/media/image68.png" style="width:6.5in;height:1.85139in" />

Prepare and install Sonarqube on the sever.Did this using an ansible role.

Tune the kernel

<img src="images/media/image69.png" style="width:4.80233in;height:1.95843in" />

Run the playbook to install sonarqube  
<img src="images/media/image70.png" style="width:6.5in;height:3.175in" />

Check if SonarQube is running  
<img src="images/media/image71.png" style="width:5.44296in;height:2.79708in" />

Verify on the browser

<img src="images/media/image72.png" style="width:4.93948in;height:3.49352in" />

Log IN TO sonar to confirm access.

<img src="images/media/image73.png" style="width:5.3559in;height:2.9589in" />

**Connect sonar to your project.**  
Configure the configuration file

On jenkins Install the sonar scanner plugin.

<img src="images/media/image74.png" style="width:6.5in;height:1.52083in" />

Add Sonarqube server on the Jenkins server.

<img src="images/media/image75.png" style="width:3.97251in;height:2.31815in" />

Generate token on sonarqube to use for the above step.

<img src="images/media/image76.png" style="width:4.58358in;height:2.92105in" />

**Configure Quality gate Jenkins Webhook in SonarQube**

<img src="images/media/image77.png" style="width:6.5in;height:2.24375in" />

Update the JenkinsFile/ Pipeline to include SonarQube scanning and quality gate.

<img src="images/media/image78.png" style="width:4.49133in;height:4.14402in" />

Configure the sonar-project.properties file with the details below:  
<img src="images/media/image79.png" style="width:5.40653in;height:2.57305in" />

Run the Pipeline and its should look like below.  
<img src="images/media/image80.png" style="width:6.5in;height:2.44167in" />

After the pipeline runs successfully. Log in to sonarqube and inspect the results. From the results we just pushed a poor quality code to the development environment. IN real world this shouldn’t be the case as we mneed to ensure the quality gates are being enforced and bad quality code are not deployed to production.

<img src="images/media/image81.png" style="width:4.8306in;height:2.83333in" />

**Implementing a sample git flow using a hotfix1 branch.**

We will achieve this by including a WHEN condition to run Quality Gate whenever the running branch is develop, hotfix, release or main.

Add also a timeout step to wait for SonarQube to complete analysis and finish the pipeline only when the code quality is accepatable.

<img src="images/media/image82.png" style="width:6.5in;height:1.67708in" />

Create a new branch to test the above scenario

<img src="images/media/image83.png" style="width:6.5in;height:2.40417in" />

Rerun the pipline the Sonar test webhook passes.

<img src="images/media/image84.png" style="width:6.5in;height:1.91181in" />

**Testing a failing Quality gate**
Created an new file inside  app/QualityGateDemo.php and added the code snippet.

<img src="images/media/fail1.png" style="width:6.5in;height:1.91181in" />

Then rerun the to-do pipeline to observe the behaviuor.The pipeline fails as this is a new coverage which is less than 80%. 

<img src="images/media/fail2.png" style="width:6.5in;height:1.91181in" />

fix the code and confirm the gate passes. Add a file inside test/QualityGateDemoTest.php

<img src="images/media/pass1.png" style="width:6.5in;height:1.91181in" />

Rerun the pipeline adn the step now completes
<img src="images/media/sonarsuccess.png" style="width:6.5in;height:1.91181in" />



**Add a second Build node on Jenkins**

<img src="images/media/image85.png" style="width:6.5in;height:2.14931in" />

Update the Jenkins pipeline to use the node.

<img src="images/media/image86.png" style="width:4.55934in;height:4.56894in" />

Rerun the pipeline again it the todo-pipeline should run on the slave or linux-agent.

**Deploy the application to all other environment prod,sit using the sane pipeline but you just have ato add the stages in the main pipeline.**

Deploy to all environment

<img src="images/media/image87.png" style="width:4.52107in;height:4.87525in" />

Deployed on dev
http://<public ip of appserver>
<img src="images/media/image64a.png" style="width:4.52107in;height:4.87525in" />


Deployed on Prod 
Pipeline

<img src="images/media/proddeploy.png" style="width:4.52107in;height:4.87525in" />

Pipeline

<img src="images/media/deployprod3.png" style="width:4.52107in;height:4.87525in" />

http://<public ip of appserver>

<img src="images/media/proddeploy2.png" style="width:4.52107in;height:4.87525in" />
