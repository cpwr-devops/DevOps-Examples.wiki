# Welcome to the Compuware Mainframe DevOps-Examples wiki!

This repository contains examples of using Compuware's Topaz and ISPW Products in modern CI/CD pipelines.  

This repository contains several areas that demonstrate how to integrate Mainframe applications with modern DevOps processes and technology

## Jenkinsfile
Under the Jenkinsfile directory, you will see examples of Mainframe CI/CD pipelines in the Jenkins Scripted Pipeline groovy syntax.  

The following examples are present:
### [Mainframe-CI-Example-pipeline.jenkinsfile](https://github.com/cpwr-devops/DevOps-Examples/blob/master/Jenkinsfile/Mainframe-CI-Example-pipeline.jenkinsfile)
An example pipeline that integrates:
* Cobol code stored in ISPW
* [Topaz for Total Test](https://compuware.com/topaz-for-total-test-automation/) stored in Github
* [Xpediter](https://compuware.com/xpediter-mainframe-debugging-tools/) Code Coverage data for the executed tests
* [SonarSource's](https://www.sonarsource.com/)SonarQube static analysis of Cobol code along with the quality metrics produced from Topaz and Xpediter
* [XebiaLabs](https://xebialabs.com/)'s XL Release is triggered at the end of the Jenkins CI process is the SonarQube Quality Gate is passed



