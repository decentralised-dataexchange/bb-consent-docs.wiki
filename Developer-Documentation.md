# GovStack Consent BB - Developer Documentation

**Version** 2.0

**Abstract:** This is the developer guide to integrating the consent building block into an application. This ensures user data is handled with transparency and adherence to regulatory standards. From an overview of the key components involved in Consent BB to installing and integrating, this document provides all the necessary resources to seamlessly embed and configure the Consent BB in an application.

## Version History

<table>
  <tr>
   <td><strong>Version</strong>
   </td>
   <td><strong>Authors</strong>
   </td>
   <td><strong>Comments</strong>
   </td>
  </tr>
  <tr>
   <td>v1.0
   </td>
   <td>Kashish Malik, George Padayatti, Lal Chandran
   </td>
   <td>Pre-release, 8-Nov-2023
   </td>
  </tr>
  <tr>
   <td>v.1.1
   </td>
   <td>George Padayatti, Lal Chandran
   </td>
   <td>GovStack release, 15-Nov-2023
   </td>
  </tr>
  <tr>
   <td>v.1.2
   </td>
   <td>George Padayatti, Lal Chandran
   </td>
   <td>Updated with docker release, 16-Nov-2023
   </td>
  </tr>
  <tr>
   <td>v.2.0
   </td>
   <td>George Padayatti, Lal Chandran
   </td>
   <td>Aligned with the latest released version, 13-Mar-2024
   </td>
  </tr>
</table>

## Table of Contents

<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [1.0	Introduction](#10introduction)
- [2.0	System architecture](#20system-architecture)
   * [2.1	Key actors and use cases](#21key-actors-and-use-cases)
   * [2.2	Consent BB microservice architecture](#22consent-bb-microservice-architecture)
   * [2.3	API authentication](#23api-authentication)
- [3.0	Server installation guideline](#30-server-installation-guideline)
   * [3.1 Application programming interface server](#31-application-programming-interface-server)
      + [3.1.1 Keycloak](#311-keycloak)
      + [3.1.2 MongoDB](#312-mongodb)
   * [3.2 Admin Dashboard](#32-admin-dashboard)
- [4.0	Client SDK integration guideline](#40-client-sdk-integration-guideline)
   * [4.1	Privacy dashboard (Web client)](#41-privacy-dashboard-web-client)
      + [4.1.1	Deployment from admin dashboard](#411-deployment-from-admin-dashboard)
      + [4.1.2	Deploying the docker image to the Kubernetes cluster](#412-deploying-the-docker-image-to-the-kubernetes-cluster)
   * [4.2	Privacy dashboard - mobile SDK (Android)](#42-privacy-dashboard---mobile-sdk-android)
      + [4.2.1	Configuration](#421-configuration)
      + [4.2.2	Integration](#422-integration)
   * [4.3	Privacy dashboard - mobile SDK (iOS)](#43-privacy-dashboard---mobile-sdk-ios)
      + [4.3.1	Configuration](#431-configuration)
      + [4.3.2	Integration](#432-integration)
- [5.0	Developer workflows with APIs](#50-developer-workflows-with-apis)
   * [5.1	Pre-registration workflow](#51-pre-registration-workflow)
   * [5.2	Post-registration workflow](#52-post-registration-workflow)
   * [5.3	Consent verification workflow](#53-consent-verification-workflow)
- [6.0	API specifications](#60-api-specifications)
- [Appendix A: Reference application - Data4Diabetes](#appendix-a-reference-application---data4diabetes)
   * [A.1	Introduction](#a1-introduction)
   * [A.2	Privacy dashboard integration](#a2-privacy-dashboard-integration)
      + [A.2.1 Integration in Android](#a21-integration-in-android)
      + [A.2.2 Integration in iOS](#a22-integration-in-ios)
- [Appendix B: Postman API collection](#appendix-b-postman-api-collection)
- [Appendix C: Admin configurations via the admin dashboard](#appendix-c-admin-configurations-via-the-admin-dashboard)
- [Appendix D: Kubernetes deployment user guide](#appendix-d-kubernetes-deployment-user-guide)
   * [D.1	Minimum Kubernetes deployment ](#d1-minimum-kubernetes-deployment)
   * [D.2	Kubernetes Cluster Pre-requisites](#d2-kubernetes-cluster-pre-requisites)
   * [D.3	Software Pre-requisites](#d3-software-pre-requisites)
   * [D.4	Steps to deploy](#d4-steps-to-deploy)
- [References](#references)

# 1.0	Introduction

The Consent Building Block (BB) empowers individuals to approve utilising their personal data by establishing a comprehensive framework that outlines an information system's principles, functions and architectural components. Concurrently, it provides organisations engaged in personal data processing the means to ascertain an individual's intent and lawfully manage such personal data. 

This document is intended for application developers to support their integration of Consent BB into their existing applications within their organisations. This document contains detailed API endpoint descriptions, sample code snippets, and step-by-step integration guides aimed at simplifying the development process. Whether troubleshooting, exploring functionalities, or building new applications, this documentation is your go-to reference, providing the essential tools and insights to leverage our technology in your projects efficiently.

<img src="https://github.com/decentralised-dataexchange/bb-consent-docs/assets/455274/bf0d569a-4683-42e4-806b-29cc1272bdad.type" width=60%/>

_Figure 01: Consent BB software component architecture and interactions_

The Consent BB server comprises the following components: 

1. A backend microservice accessible through RESTful APIs
2. An internal database for persistence 
3. Administrative dashboard for configurations
4. Data sharing UI component 

These are bundled together as installable components, described further in section 2.0, while section 3.0 details getting it up and running in the server. 

Section 4.0 provides guidelines for adopting the Consent BB privacy dashboard SDKs for Android and iOS. It also provides guidelines for application developers to integrate and access the WebClient. 

# 2.0	System architecture
## 2.1	Key actors and use cases

Three actors in the Consent BB system have distinct roles, contributing to specific use cases that implement the desired functionality. These actors, illustrated in Figure 02, form the fundamental dynamics of the ecosystem:

1. The organisational (data controller or PII controller) **Administrator** representing an organisation processing personal data, relies on the Consent BB to facilitate compliance with consent-related regulations and ethical practices. They seek agreement (consent being one of the lawful bases) from individuals, outlining the envisaged data processing activities. The Administrator also ensures that data usage aligns with the provisions stated in the granted consent and adjusts operations in response to any alterations in individual preferences.

<img src="https://github.com/decentralised-dataexchange/bb-consent-docs/assets/455274/3c051d0d-6e74-4025-89dd-497f7d8ea222.type" width=40%/>

_Figure 02: Key actors and use cases_

2. **Individuals** (or data subject or PII principle) are the primary proprietors of their personal data and have the authority to grant or withhold consent for its use if the lawful basis of the process is of the type of consent, contract or legitimate interest. Their engagement entails initiating consent requests, scrutinising data processing intentions, and ultimately bestowing or retracting consent. Through this active involvement, individuals exercise control over their personal information and affirm their preferences.

3. A data processing **Auditor**(or regulatory body) oversees and assures adherence to legal and regulatory requisites within the system. The Auditor oversees the consent process to verify that organisations and individuals engage in transparent, compliant and responsible practices. By maintaining a vigilant stance, the Auditor upholds the integrity of the consent ecosystem, fostering trust between individuals and data processors.

These three actors collectively establish a harmonious and responsible consent system where transparency, individual autonomy and regulatory compliance converge to shape data processing parameters. 

## 2.2	Consent BB microservice architecture

The software stack for consent BB is based on a microservice architecture. This architecture allows the designing of loosely coupled, independently deployed software components with well-known external interfaces that enable seamless interactions. Using containers (microservices) is at the core of the software architecture. 

<img src="https://github.com/decentralised-dataexchange/bb-consent-docs/assets/455274/072b8ba6-c368-4bba-8bac-501011698fd6.type" width=60%/>

_Figure 03: Consent BB microservice reference end-to-end architecture_

The container technology allows building self-contained, small and independently deployable software components on a chosen platform, across platform(s) or on-premise. These components are illustrated in Figure 01. They can be deployed as containers (on docker) for local development during software development and be deployed on Kubernetes for production. High availability, resilience and service continuity are at the heart of the architecture. The Kubernetes platform provides the orchestration and management of containerised components. These components are always deployed with multiple instances and clustering for the database components (e.g. 3+1 deployment configuration in commercial environments). When an instance of the microservice fails, other instances can serve the requests, thus avoiding any single point of failure. The platform with probes monitors the containerised application and takes corrective action, including spinning up new instances when failures are detected. For the database, there are always an odd number of cases (3, 5 or more) that allow the database to tolerate instance failures and use their clustering mode to distribute the persistent data and allow data integrity at all times. A reverse proxy is set up to route traffic to the appropriate building block. This allows client applications like web or mobile applications to interact with the Consent BB microservice through the reverse proxy.

The software upgrade of the components can be done in a rolling fashion to ensure continuous service availability and to avoid multiple instances going down at the same time that might result in service failure and downtime.

## 2.3	API authentication

In the Consent BB microservice architecture, the authentication mechanisms confirm the identity of users or services to allow the use of APIs. It allows the configuration of OpenID-Connect-based ID providers for authentication. It provides a standardised method for user authentication through tokens, enhancing security and the user experience. JSON web tokens (JWT) ensure the integrity and authenticity of the information exchanged during authentication, strengthening the system's overall security posture. The reference implementation is configured using KeyCloak-based identity and access management (IAM) and accommodates third-party authentication integration. The Consent BB could also employ user authentication, part of the GovStack solution based on OpenID Connect. The API always expects the JWT token embedded in the API calls to identify the user and ensure the security of the Consent BB solution.

# 3.0 Server installation guideline

The server installation includes the following components to be deployed: 

1. Application programming interface server
    1. Keycloak
    2. MongoDB
    3. Data sharing UI component
2. Administrative Dashboard

### 3.1 Application programming interface server

The Consent BB server can be deployed to a target Kubernetes cluster by applying the manifest files using **<code>kubectl</code></strong>. Refer to [Appendix D](#appendix-d-kubernetes-deployment-user-guide-27) for details. 

It is an HTTP REST server written in Go. This instance is configured by passing a configuration file in JSON during the application startup. The different fields and values required in the configuration are given below. These parameters are defined in the config-development.json file.

<table>
  <tr>
   <td><strong>Configuration name</strong>
   </td>
   <td><strong>Value</strong>
   </td>
  </tr>
  <tr>
   <td><strong><code>database</code></strong>
   </td>
   <td>Defines the details needed to connect with the MongoDB database. A sample value is given below:
<p>
<strong><code>{</code></strong>
<strong><code>  "hosts": [""],</code></strong>
<strong><code>  "name": "",</code></strong>
<strong><code>  "username": "",</code></strong>
<strong><code>  "password": ""</code></strong>
<strong><code>}</code></strong>
   </td>
  </tr>
  <tr>
   <td><strong><code>applicationMode</code></strong>
   </td>
   <td>Defines the mode in which the application should start. There are two modes available:
<ol>

<li><strong><code>single-tenant</code></strong>

<li><strong><code>multi-tenant.</code></strong>

In single-tenant mode, the application only supports a single organisation; in multi-tenant mode, the application supports multiple organisations.
</li>
</ol>
   </td>
  </tr>
  <tr>
   <td><strong><code>organisation</code></strong>
   </td>
   <td>Defines the details required for instantiating the root organisation. A sample value is given below:
<p>
<strong><code>{</code></strong>
<strong><code>  "name": "",</code></strong>
<strong><code>  "location": "",</code></strong>
<strong><code>  "description": "",</code></strong>
<strong><code>  "eulaUrl": ""</code></strong>
<strong><code>}</code></strong>
   </td>
  </tr>
  <tr>
   <td><strong><code>user</code></strong>
   </td>
   <td>Defines the details required for instantiating the root user. A sample value is given below:
<p>
<strong><code>{</code></strong>
<strong><code>  "username": "",</code></strong>
<strong><code>  "password": ""</code></strong>
<strong><code>}</code></strong>
   </td>
  </tr>
  <tr>
   <td><strong><code>type</code></strong>
   </td>
   <td>Defines the details required for instantiating the organisation type or sector. A sample value is given below:
<p>
<strong><code>{</code></strong>
<strong><code>  "name": "Healthcare"</code></strong>
<strong><code>}</code></strong>
   </td>
  </tr>
  <tr>
   <td><strong><code>iam</code></strong>
   </td>
   <td>Defines the details required to connect with Keycloak IAM. A sample value is given below:
<p>
<strong><code>{</code></strong>
<strong><code>  "url": "",</code></strong>
<strong><code>  "realm": "",</code></strong>
<strong><code>  "jwks": {</code></strong>
<strong><code>    "rsaRawN": "",</code></strong>
<strong><code>    "rsaRawE": ""</code></strong>
<strong><code>  },</code></strong>
<strong><code>  "adminUser": "",</code></strong>
<strong><code>  "adminPassword": "",</code></strong>
<strong><code>  "timeout": 5</code></strong>
<strong><code>}</code></strong>
   </td>
  </tr>
  <tr>
   <td><strong><code>smtp</code></strong>
   </td>
   <td>Defines the details required to connect with SMTP server. A sample value is given below:
<p>
<strong><code>{</code></strong>
<strong><code>  "username": "",</code></strong>
<strong><code>  "password": "",</code></strong>
<strong><code>  "host": "",</code></strong>
<strong><code>  "port": 587,</code></strong>
<strong><code>  "adminEmail": ""</code></strong>
<strong><code>}</code></strong>
   </td>
  </tr>
  <tr>
   <td><strong><code>twilio</code></strong>
   </td>
   <td>Defines the details required to connect with Twilio. A sample value is given below:
<p>
<strong><code>{</code></strong>
<strong><code>  "accountSid": "",</code></strong>
<strong><code>  "authToken": ""</code></strong>
<strong><code>}</code></strong>
   </td>
  </tr>
  <tr>
   <td><strong><code>webhook</code></strong>
   </td>
   <td>Defines the details required to configure webhooks. The sample value is given below:
<p>
<strong><code>{</code></strong>
<strong><code>  "events": []</code></strong>
<strong><code>}</code></strong>
   </td>
  </tr>
  <tr>
   <td><strong><code>privacyDashboard</code></strong>
   </td>
   <td>Defines the details required to deploy the privacy dashboard (web client). A sample value is given below:
<p>
<strong><code>{</code></strong>
<strong><code>  "kubernetesClusterIp": "",</code></strong>
<strong><code>  "dockerRegistryApiUrl": "",</code></strong>
<strong><code>  "googleProjectId": "",</code></strong>
<strong><code>  "dockerImageName": ""</code></strong>
<strong><code>}</code></strong>
   </td>
  </tr>
</table>

You can also run the API server locally or any server for internal tests by following the instructions below. Please refer to the README.md file in the[ Consent BB API server repository](https://github.com/decentralised-dataexchange/bb-consent-api) for the latest version. The prerequisites for getting the server up and running are as follows: 

1. The Configuration file described above is filled in with all default parameters.
2. Docker is up and running on your server. You can use the command `docker ps` to check.
3. Pre-install jq (Available at: [https://jqlang.github.io/jq](https://jqlang.github.io/jq)), a lightweight and flexible command-line JSON processor for parsing and manipulating JSON data.

You can request a pre-defined configuration file and skip the following steps by contacting [support@igrant.io](mailto:support@igrant.io). Please specify the desired admin username in your request. Alternatively, you can proceed with steps 3 and 4 for manually installing and configuring yourself. 

4. Install keycloak and use the parameters in step 4 configurations.
5. The configuration parameters used by the Consent BB API server are created at `<server>/bb-consent-api/resources/config/config-development.json`. This sets up the default parameters for the Consent BB server instance, such as organisation details, admin access security (with keycloak, etc. This can also be modified later but would require building the server again.

> **_NOTE:_** It is recommended to remove all container instances and volumes running using `docker container rm -f $(docker container ls -aq)` and `docker volume rm $(docker volume ls -q)`. If any of the steps below need to be repeated, we recommend this step to ensure a clean environment.

Now, follow the steps below to get the ConsentBB API server up and running: 

1. Clone this repository to your local server using `git clone`.
2. Check out the latest release or any available release you wish to run. E.g. `git checkout tags/2023.10.4`.
3. Execute `make setup`. This sets up the necessary dependencies and configurations for running the Consent BB API server instance.
4. Execute `make build`. The compiles and assembles source code into executable files or libraries, following the instructions specified in the Makefile of Consent BB API server instance.
5. Execute <code>make <strong>run</strong></code>.  This executes a predefined set of instructions in the  Makefile to launch or run the compiled Consent BB API server instance.

The server is up and running now locally at [https://api.bb-consent.dev/v2](https://api.bb-consent.dev/v2). You can use openAPIs (Refer to [Appendix B](#appendix-b-postman-api-collection-24)) or the admin dashboard (Refer to Chapter [3.2 Administrative Dashboard](#3-2-administrative-dashboard-11)) to interact with the Consent BB API server instance.

You may also run the docker image directly as described here: https://hub.docker.com/r/igrantio/bb-consent-api.

### 3.1.1 Keycloak

Keycloak is an opensource tool for identity and access management. Consent BB leverages Keycloak for authentication of individuals and organisation admin. Keycloak instance is configured using the Kubernetes manifest files provided. You can use the trial keycloak instance or install a local instance from [https://www.keycloak.org/](https://www.keycloak.org/), as mentioned in prerequisites after step 2.

### 3.1.2 MongoDB

MongoDB is a NoSQL database Consent BB uses to store data agreements, consent records, policies, etc. MongoDB instance is configured using the Kubernetes manifest files provided.

### 3.2 Admin Dashboard

The Admin Dashboard can be deployed to a target Kubernetes cluster by applying the manifest files using **<code>kubectl</code></strong>. Refer to [Appendix D](#appendix-d-kubernetes-deployment-user-guide-27) for details. 

The admin dashboard is a ReactJS-based portal for organisation admins to configure a consent BB instance. It is configured using the Kubernetes manifest files provided. Follow the steps below to get the admin dashboard up and running locally.
Follow the steps below to get the admin dashboard up and running locally.

1. Clone this repository to your local server using `git clone`.
2. Check out the latest release or any available release you wish to run.
3. Modify the <code>public/config/config.json</code> file attribute <code>baseUrl</code> in the root folder to point to the Consent BB API server instance.
4. Execute <code>make setup</code>. This establishes the necessary dependencies and configurations for running the admin dashboard instance.
5. Execute <code>make build</code>. The compiles and assembles source code into executable files or libraries, following the instructions specified in the Makefile of the admin dashboard instance.
6. Execute <code>make <strong>run</strong></code>.  This executes a predefined set of instructions in the  Makefile to launch or run the compiled admin dashboard server instance.

The admin dashboard can now be accessed at [https://dashboard.bb-consent.dev](https://dashboard.bb-consent.dev). 

**Note:** If you have security issues with your browser, you may install a self-signed certificate from the [ConsentBB GitHub repo](https://github.com/decentralised-dataexchange/bb-consent-admin-dashboard/blob/main/resources/ssl/development/scripts/docker-proxy/certs/ca.pem) as an alternative to fix the issue.

You may also run the docker image directly as described here: https://hub.docker.com/r/igrantio/bb-consent-admin-dashboard.

# 4.0 Client SDK integration guideline

## 4.1 Privacy dashboard (Web client)

These are ReactJS-based portals organisations can deploy for individuals once the data agreement models are defined in the admin dashboard. In the privacy dashboard, individuals can view all data agreements regardless of their lawful purposes. If the lawful purpose of processing defined in the data agreement is consent or legitimate use, they can opt in or out of the agreement at any time.

```
Technology stack: React.js and Typescript
Version - According to release guidelines here.
Repository: https://github.com/decentralised-dataexchange/bb-consent-privacy-dashboard
```

You may run the docker image directly as described here: https://hub.docker.com/r/igrantio/bb-consent-privacy-dashboard.

### 4.1.1 Deployment from admin dashboard

The Consent BB admin dashboard provides functionality for the organisation admin to manage the privacy dashboard instance and see the deployment details. Organisation admin can deploy an instance of a privacy dashboard to a Kubernetes cluster. During deployment, it is possible to specify the docker image version to be deployed and the domain URL using which the privacy dashboard can be accessed from the internet.

### 4.1.2 Deploying the docker image to the Kubernetes cluster

The privacy dashboard can be manually deployed to a Kubernetes cluster by applying the Kubernetes manifest files.

## 4.2 Privacy dashboard - mobile SDK (Android)

The privacy dashboard is available as a mobile SDK (Android) to manage consent for the individual. These support multiple languages, English being the default. 

<table>
  <tr>
   <td>Android SDKs
   </td>
   <td><strong>Gradle Dependency</strong> - &lt;Group name>.&lt;Library name>.&lt;version>
<p>
<strong>Group name</strong> - <code>com.github.decentralised-dataexchange</code>
<p>
<strong>Library name</strong> - PrivacyDashboard (this is changeable)
<p>
<strong>Version </strong>- According to <a href="https://github.com/decentralised-dataexchange/bb-consent-docs/wiki/release-guidelines">https://github.com/decentralised-dataexchange/bb-consent-docs/wiki/release-guidelines</a>
<p>
<strong>Package manager</strong> - Jitpack
<p>
<strong>Repository</strong>- <a href="https://github.com/decentralised-dataexchange/bb-consent-android-privacy-dashboard">https://github.com/decentralised-dataexchange/bb-consent-android-privacy-dashboard</a>
   </td>
  </tr>
</table>

### 4.2.1 Configuration

Gradle:

```
dependencies {
  implementation 'com.github.decentralised-dataexchange:bb-consent-android-privacy-dashboard:<latest release>'
}
```
Maven:
```
<dependency>
  <groupId>com.github.decentralised-dataexchange</groupId>
  <artifactId>bb-consent-android-privacy-dashboard</artifactId>
  <version><latest release></version>
</dependency>
```

### 4.2.2 Integration

We can initiate the privacy dashboard by calling the below.

```
PrivacyDashboard.showPrivacyDashboard().withApiKey(<API key>)
                .withUserId(<User ID>)
                .withOrgId(<Org ID>)
                .withBaseUrl(<Base URL>).start(this)
```

To set the language, we just need to add the following before the `start(this)`

```
.withLocale(<language code>)
```

To enable user requests, we just need to add the following before the `start(this)`

```
.enableUserRequest()
```

To enable Ask Me, we just need to add the following before the `start(this)`

```
.enableAskMe()
```
## 4.3 Privacy dashboard - mobile SDK (iOS)

The privacy dashboard is available as mobile SDKs (iOS) to manage consent for the individual. These support multiple languages, English being the default. 

<table>
  <tr>
   <td>iOS SDKs
   </td>
   <td><strong>Library name</strong> - PrivacyDashboardiOS 
<p>
<strong>Version </strong>- According to <a href="https://github.com/decentralised-dataexchange/bb-consent-docs/wiki/release-guidelines">https://github.com/decentralised-dataexchange/bb-consent-docs/wiki/release-guidelines</a>
<p>
<strong>Package manager </strong>- <a href="https://cocoapods.org/">Cocoapods</a> \
 \
<strong>Repository:</strong> <a href="https://github.com/decentralised-dataexchange/bb-consent-ios-privacy-dashboard">https://github.com/decentralised-dataexchange/bb-consent-ios-privacy-dashboard</a>
   </td>
  </tr>
</table>

### 4.3.1 Configuration

PrivacyDashboardiOS is available through [CocoaPods](https://cocoapods.org/pods/PrivacyDashboardiOS). To install it, simply add the following line to your Podfile:

```
pod 'PrivacyDashboardiOS'
```

### 4.3.2 Integration

We can initiate the privacy dashboard using the code below in the **ViewDidAppear** method to invoke the SDK.

```
#import PrivacyDashboardiOS

BBConsentPrivacyDashboardiOS.shared.show(organisationId: <Org ID>, apiKey: <API key>, userId: <User ID>)
```

To enable User requests, add the following line:

```
BBConsentPrivacyDashboardiOS.shared.turnOnUserRequests = true
```

To enable the “Ask me” section in the attribute detail screen, add the following line:

```
  BBConsentPrivacyDashboardiOS.shared.turnOnAskMeSection = true
```

To disable PrivacyDashBoardiOS presenting animation, invoke SDK as shown:

```
#import PrivacyDashboardiOS

BBConsentPrivacyDashboardiOS.shared.show(organisationId: <Org ID>, apiKey: <API key>, userId: <User ID>, animate: false)
```

> **Note:** By default, this will be turned on.

# 5.0 Developer workflows with APIs

Once the consent BB server is installed and up and running as described in section [3.0 Server installation guideline](#3-0-server-installation-guideline-7), the application developer will need to integrate the SDKs either in the end-user mobile apps or end-user web application as described in section [4.0 Client SDK integration guideline](#4-0-client-sdk-integration-guideline-12). 

This section describes the key APIs the developers can integrate within the application on their server application. There are three broad categories of workflows possible from a DUS and DS perspective:

1. Pre-registration workflow: Here, the user is not yet defined in the application. 
2. Post-registration workflow: This scenario applies when the application user is signed into the system and is triggering a real-time consent check. 
3. Consent verification workflow: Here, the organisational IT function can check if a data agreement record exists (e.g., consent record, if the lawful basis is consent).

Consent may or may not be with data sharing. In cases where a DS (Data Source) needs to expose data based on a request from a DUS, the Data Sharing UI is triggered. In this case, there are three possible scenarios based on whether Consent BB is deployed in the data-sharing organisations (DS and DUS):

1. Only DS has deployed Consent BB: Here, the DS application (Resource Server) knows the data agreement and redirects the DUS (Relying Party) workflows to a data sharing agreement screen if the consent does not exist in DS Consent BB. An example is as shown in Figure 4a. 

2. Only DUS has deployed Consent BB: Here, the DUS must obtain consent to fetch data from a third-party provider. The individual is shown the data agreement screen to obtain consent the first time. Subsequent consents are managed via data agreement using the privacy dashboard offline. An example is shown in Figure 4b.

3. DS and DUS have deployed Consent BB: This is a combination of scenarios 1 and 2 where both parties store and manage consents. Only the DS screen is shown if the consent doesnt exist, and this is decided by the DUS application to ensure a seamless user experience. The DUS consent BB is updated based on the user interactions. Subsequent consents are managed by both parties (DS and DUS) using the privacy dashboard offline. An example is shown in Figure 4c.

## 5.1 Pre-registration workflow

This section explains the end-user interaction when the client UI SDKs are integrated with the third-party applications (APPLICATION) during a pre-registration workflow. 

<img src="https://github.com/decentralised-dataexchange/bb-consent-docs/assets/455274/94f7ce42-d1be-4371-ad14-fde869f20239.type" width=60%/>

_Figure 04a: Data sharing during pre-registration workflow (Only DS has Consent BB)_ 

Figure 4a is a pre-registration workflow when Consent BB exists only in DS. In contrast, Figure 4b below shows when Consent BB exists only in the DUS application.

<img src="https://github.com/decentralised-dataexchange/bb-consent-docs/assets/455274/34b2b561-94bc-44f9-ba2b-c0fad7eb291b.type" width=60%/>

_Figure 04b: Data sharing during pre-registration workflow (Only DUS has Consent BB)_ 

A third pre-registration scenario is when Consent BB exists in DS and DUS.

<img src="https://github.com/decentralised-dataexchange/bb-consent-docs/assets/455274/7c3fff16-cbb4-43ef-8f49-1a22cdfd0075.type" width=60%/>

_Figure 04c: Data sharing during pre-registration workflow (Conbsent BB in both DS and the Application/DUS)_

In all three scenarios above, the user can preview the exchanged attributes depending on the data agreement configurations. Once the individual accepts the data agreement, the pre-registration flow continues. For example, if Data4Diabtes consumes data from an (external) APPLICATION, it defines a data agreement as a data-using service. The individual, in this case, is presented with a data-sharing request for consent (For lawful basis consent) or authorisation for the data exchange. The individual can view the agreement details by clicking the “data agreement details” link, as shown in Figure 05. Here, the data agreement is shown as a pop-up with the details configured in the data agreement by the Data4Diabetes application provider.

<img src="https://github.com/decentralised-dataexchange/bb-consent-docs/assets/455274/4b685e10-0092-45d0-ba3a-a8a1480c3866.type" width=60%/>

_Figure 05: The data agreement details screen shows if the user wishes for details._

<img src="https://github.com/decentralised-dataexchange/bb-consent-docs/assets/455274/3e010d27-724c-4390-8155-6b6303575c76.type" width=60%/>

_Figure 06: The mobile version of data sharing and details screen._

## 5.2 Post-registration workflow

This section explains the end-user interaction when the client UI SDKs are integrated with the end applications (APPLICATION) during a post-registration workflow.

<img src="https://github.com/decentralised-dataexchange/bb-consent-docs/assets/455274/7ea3662c-c9bf-47ec-8874-89c806f1611f.type" width=60%/>

_Figure 07: Data sharing during post-registration workflow._

The steps in the post-registration workflow are below:

1. The privacy dashboard knows the required data agreements and related objects (Controller) and is fetched from consent BB.
2. The privacy dashboard fetches the individual from consent BB using foundational or functional ID.
3. The privacy dashboard fetches the consent record for a data agreement.
4. If a consent record doesn't exist, the privacy dashboard shows the data sharing UI to the individual.
5. And proceeds to repeat steps 3 to 5 in the pre-registration workflow.

## 5.3 Consent verification workflow

This section explains how the application performs consent verification by fetching consent records for an individual from the Consent BB.

<img src="https://github.com/decentralised-dataexchange/bb-consent-docs/assets/455274/59876e65-51ec-43dc-89e3-87ca410413d6.type" width=60%/>

_Figure 08: Consent verification workflow_

The steps in the consent verification workflow are as given below:

1. The application fetches the latest active consent record and signature for verification using the data agreement ID and individual ID. Typically, this is handled by a workflow function.
2. The application checks if the consent exists and proceeds with the necessary action.

# 6.0 API specifications

The APIs are listed at [https://consent-bb-swagger.igrant.io](https://consent-bb-swagger.igrant.io/v2023.8.2/index.html). Appendix B provides information on using the developer API collections for tests.

# Appendix A: Reference application - Data4Diabetes

## A.1 Introduction

Empowering individuals with diabetes to take control of their health, Data4Diabetes is a cutting-edge app with decentralised capabilities. It serves as a powerful data intermediary within a secure dataspace ecosystem, connecting and sharing personal data from various sources to help individuals maintain their blood sugar levels in line with official recommendations. By leveraging a sophisticated Software Development Kit (SDK) that includes the 'Consent Building Block' (BB), Data4Diabetes allows users to determine what data they share based on MyData principles. This puts individuals in control of their personal health information while also providing the opportunity to contribute to valuable diabetes research. With a comprehensive framework that outlines principles, functions, and architectural components, this app ensures that personal data is managed lawfully and by the user's intent, ultimately promoting better diabetes management and data privacy.

## A.2 Privacy dashboard integration

### A.2.1 Integration in Android

**Configuration: **In the app module's **<code>build.gradle</code></strong> (Module-level), add a dependency to include the bb-consent-android-privacy-dashboard SDK. Be sure to replace "latest_version"

```
dependencies { implementation 'com.github.decentralised-dataexchange:bb-consent-android-privacy-dashboard:<latest release>'
}
```

To enable data binding, add the following code snippet.

```
buildFeatures { 
dataBinding = true 
}
```

**Integration**: Initiate the privacy dashboard by calling the below inside the MainActivity file.

```
PrivacyDashboard.showPrivacyDashboard().withApiKey(<API key>)
                .withUserId(<User ID>)
                .withOrgId(<Org ID>)
                .withBaseUrl(<Base URL>).start(this)
```

### A.2.2 Integration in iOS

**Configuration:** Add the following code line inside the pod file to include bb-consent-ios-privacy-dashboard SDK.

(Note: The following code snippet will automatically execute the latest version of the SDK, so there's no need to specify the SDK version number.)

```
pod 'PrivacyDashboardiOS'
```

**Integration:** Add the following code inside the AppDelegate file to invoke Privacy Dashboard 

```
#import PrivacyDashboardiOS
BBConsentPrivacyDashboardiOS.shared.show(organisationId: <Org ID>, apiKey: <API key>, userId: <User ID>)
```
# Appendix B: Postman API collection

All APIs are published at [https://consent-bb-swagger.igrant.io/](https://consent-bb-swagger.igrant.io/). If you wish to test it locally in Postman, follow the instructions below:

1. Select the version you wish to test against. 
2. Download the open API spec.
3. Import the downloaded openAPI spec to your Postman collection.
4. Click View import settings as shown below.

**<IMAGE-01>**

5. Choose “tags” that will organise APIs by tags in a proper manner.

**<IMAGE-02>**

6. Return to the previous screen and click import to import the APIs locally. You can now see the APIs grouped into tags, audit, config, onboard and service, as shown.

**<IMAGE-03>**

7. You can now continue testing the APIs against your local server by cloning the repo [git@github.com](mailto:git@github.com):decentralised-dataexchange/bb-consent-api.git locally. Please contact [support@igrant.io](mailto:support@igrant.io) to obtain the required configuration files that you need to use to get your local server up and running.

```
Note: jq is a pre-requisites for running consent BB locally.
```

Alternatively, you can run the APIs from [https://consent-bb-swagger.igrant.io/v2023.8.2/index.html](https://consent-bb-swagger.igrant.io/v2023.8.2/index.html). This requires the installation of a self-signed SSL certificate in the browser where you are running the APIs from. You can install the ca.pem from the [consent bb cert repo](https://github.com/decentralised-dataexchange/bb-consent-api/tree/main/resources/ssl/development/scripts/docker-proxy/certs).

# Appendix C: Admin configurations via the admin dashboard

The table below summarises key Administrator tasks performed as part of the consent/ agreement lifecycle from the provided admin dashboard page. The same actions can be performed using the config APIs ([https://consent-bb-swagger.igrant.io/](https://consent-bb-swagger.igrant.io/)).

<table>
  <tr>
   <td>Getting started
   </td>
   <td>The Administrator can configure the organisation, including the images (logos, cover images, etc.) used during a data exchange or in end-user panels.
   </td>
  </tr>
  <tr>
   <td>Data agreements
   </td>
   <td>The Administrator can perform all CRUD operations. This includes viewing, updating, and downloading a data agreement as a JSON file and deleting a published data agreement. 
   </td>
  </tr>
  <tr>
   <td>Personal data
   </td>
   <td>The Administrator can view all data processed in the organisation defined in the data agreement. This is read-only.
   </td>
  </tr>
  <tr>
   <td>Manage consents
   </td>
   <td>The Administrator can manage end-user consents.
   </td>
  </tr>
  <tr>
   <td>
    Consent records
   </td>
   <td>The Administrator can view consents and use filters, etc.
   </td>
  </tr>
  <tr>
   <td>
    Subscription
   </td>
   <td>The Administrator can onboard existing Individuals (subscribers) to the organisation. This is useful for legacy applications.
   </td>
  </tr>
  <tr>
   <td>Privacy Dashboard
   </td>
   <td>The Administrator can configure and deploy the privacy dashboard via this panel. 
   </td>
  </tr>
  <tr>
   <td>Account
   </td>
   <td>The Administrator can manage their account in the Consent BB using this panel.
   </td>
  </tr>
  <tr>
   <td>
    Manage admin
   </td>
   <td>The Administrator can manage their user account, password, etc., via this panel. 
   </td>
  </tr>
  <tr>
   <td>
    Developer APIs
   </td>
   <td>Organisations can view the endpoints, tokens, etc, here.
   </td>
  </tr>
  <tr>
   <td>
    View logs
   </td>
   <td>The Administrator can view all administrative logs via this panel. 
   </td>
  </tr>
  <tr>
   <td>
    Webhooks
   </td>
   <td>Here, the Administrator can configure webhooks. 
   </td>
  </tr>
</table>

## Appendix D: Kubernetes deployment user guide

### D.1 Minimum Kubernetes deployment 

<table>
  <tr>
   <td>Number of nodes in the cluster
   </td>
   <td>2
   </td>
  </tr>
  <tr>
   <td>vCPU
   </td>
   <td>2 dedicated
   </td>
  </tr>
  <tr>
   <td>RAM 
   </td>
   <td>4GB
   </td>
  </tr>
  <tr>
   <td>Disk size
   </td>
   <td>100 GB
   </td>
  </tr>
</table>

### D.2 Kubernetes Cluster Pre-requisites

To expose HTTP or HTTPS traffic from the outside world to the building block, an ingress must be present in the cluster. Recommended ingress is Nginx ingress from Kubernetes. The TLS secret containing the SSL certificate must also be present to enable secure HTTPS communication. A namespace must be available to deploy the building block isolatedly.

### D.3 Software Pre-requisites

To ensure proper installation, install these pre-requisites manually:
1. `Git`
2. `Kubectl`
3. `Helm`

### D.4 Steps to deploy

**Step 1:** Clone [this](https://github.com/decentralised-dataexchange/bb-consent-infrastructure/tree/main) repository containing the Kubernetes manifest files for Consent BB installation. The README.md file in the repository contains detailed instructions on deploying each component. This repository contains 5 folders:

1. `keycloak`
2. `mongo`
3. `bb-consent-api`
4. `bb-consent-admin-dashboard`
5. `bb-consent-privacy-dashboard`

**Step 2:** Each folder holds one file named `deploy.yaml` which contains manifests for Kubernetes deployment, service, ingress, config map, and persistent volume claims.
**Step 3:** Make the changes to the manifests and apply them using `kubectl` by executing `kubectl apply -f deploy.yaml` command.
**Step 4:** The building block should be up and running, and the deployment status can be checked using the `kubectl get pod -n &lt;namespace>` command.

# References

[1]	GovStack: Consent BB - Software Design Specification, v1.1