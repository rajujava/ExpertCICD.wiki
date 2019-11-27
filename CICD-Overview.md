SoftwareX - 10 Modules
ManagerX---
Dev - 10
QA - 5
IT - 1
DB - 1

Integrate the code? -- PersonX --> Git
===============================================
Source to binary -- Build Integration  - PersonX - Ant, Maven, MSBuild
	1. Multiple tech Java, C+, Ruby,
	2. Multiple Modules
	2. Multiple Compiler
	2. Multiple Config
	3. Internal Dependency
	4. External Dependency
	5. BUild infrastructure
====================================
	30 times in a day
Packagaing Mgtm - -- personx - rpmbuild, deb, installanywhere, installshidled, 
		Diff OS - Windows, Linux( Ubanntu, Centos)
		Diff App Server - Jobss, Weblogic, WS, Tomcat
		Diff config
		Diff System Architec
==============================================
Release, SNapshot, 
==============================================
Where are you going to store the package ---
repository mgtm system - PersonX ---> Nexus | Artifactory | Nuget | Archiva
		1. Prcess to store the artifact
		2. Clean is easy
		3. Artifact security
		4. Artifact integrity
		5. Available on demand
		
===============================================
How can you deploy the package with so much of challenges?
	1. 100s server
	2. Each server is having diff set of OS
	3. Diff set of App Server (Tomcat, Jboss, WL, WS)
	4. Diff database
	5. DEV,QA, PRE PROD, INT, PROD
	6. Diff
=========================================
	minimal time...in one go...
		Personx - Chef | puppet | Ansible | Salt

EARLIER
WATERFALL
Burn the CD, Diff Release version
yearly Release | Once in six month
DEV, QA, ------

Agile 
=================
DEV --> QA -- 2Weeks

How do you improve the productity????
CI - Cont Integration (Buld+testing+feedback)
CD - Cont Delivery
Static Code Anaysis - Automated way of code review- SonarQube
Test Coverage - Automated way to find the Test results - Jacoco, Cobertura

Purpose- 
QUality Release | reduce the time | Cost saving


CI tools - Jenkins 


What is CI?
	Continous Integration
	Continous
	Integration

Software Development Process

Plan-> Coding -> SCA -> Build -> UT -> Pack -> Dep2Repo -> Dep2QA -> AT -> CC -> REL
-------------------------------------Integrat---------------------------------------
				IMMEDIATE FEEDBACK

WaterFall -> Once in a while --- 1 days/2 Days / 1 w / 1M / 1 Y
DevOps -> Every Code Commit / 1 hour

- Every Code Commit should be the release candidate 

CI is process/concept
	AUTO B + AUTO TES + Imm Feedback

===================================================
Jenkins is CI tool
teamcity is CI tool
Bamboo is CI tool
==============================================
Jenkins help you to do everything automated/integrated/Immediate feedback
Plan-> Coding -> SCA -> Build -> UT -> Pack -> Dep2Repo -> Dep2QA -> AT -> CC -> REL

Plan - Jira, TFS, Trello		- JIRA
Coding- Git, SVN, CC, p4,		- GIT
SCA - 100S (SonarQube)			- SonarQube
Build - Maven, Ant, Gradle, MSBu,	- Maven
UNITTEST - JUnit, Nunit, Rspec		- Jnuit
Dep2Repo - Nexus, Artifactory,Nuget 	- Nexus
Dep2QA -> Chef, Puppet, Ansible, Docker	- Puppet
AT - Sel, QTP, HPQC			- Sel
CC - Jacoco, Cobetura coverity		- Jacoc
================================================================
			JENKINS

What is Jenkins?
=============================
	CI tool	
	Free
	OS
	Dumb Tool
	BUT with 1000 plugins - its become superman
	Dev by Community
	Dev using JAVA

How to Install Jenkins?
	JDK OR JRE
==============================================
How to setup a job in Jenkins?
	
	Where is your source code? - GIT(PATH) - SVN - CVS - TFS
	What is your compiler - JDK - DOTNET - PY - PER - RUBY

	What is your builder?
				Maven - pom.xml
				Ant - build.xml
				MS - default.msbuild
				GRa - default.gradle
				Shell
				Batch

=====================================================
	JOB 1 - 
	Where is your source code? 
	GIT - 


	What is your compiler
	JDK 8

	What is your builder?
	mvn compile
	mvn test
	mvn package


How to integrate 
	Jenkins ---> JIRA
	GIT --> Jira
	Jenkins --> Git
	Jenkins -> SonarQube
			Server
			Scanner
			Source Code
	jenkins --> Maven
	Jenkins --> Maven --> Junut
			mvn test
	jenkins -> Packaging
	
		pom.xml	- Yo gave the URL of nexus repo
		setting.xml --> user id n pass
				"mvn deploy" using jenkins
	jenkins --> Maven --> nexus

	Dep2QA	- 300 SERVER
	Jenkins ->

	QA --> Sel
		QTP
		  HP
	Jenkins ---> pom.xml
		How to integrate maven+sele

	Jenkins --- JAcoco
==========================================================================
IMMEDIATE FEEDBACK
	EMAIL	
		SMTP	
		Email Template 
		WHOM
	SMS	
		
	CHAT
		WATSAPP
		HIP
		Slake
	DASHBOARD
		PIPELINE
