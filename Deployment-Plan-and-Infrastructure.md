As discussed in the tools & infrastructure page, the backend tools consist of Hubs running on Raspberry Pi or any Linux-driven central processing unit, Docker for containerization, RabbitMQ as a message broker, Rest APIs in javascript and PostgreSQL database. As for frontend, it consists of Next JS app which contains all of the necessary libraries.  For more details refer to the Infrastructure and Tools section. In this we will be talking about deployment plans for these infrastructure, as well as release dates and strategy. 


### 1. Infrastructure Deployment & Release Strategy:

We will be deploying all of our technologies to the cloud eventually. However some deployments take priority over others and some will be deployed from the start of the project while others will be deployed later in the project and some will be deployed at the end of the project or near the release of the product for stakeholders. 

#### A. Database deployment: On Supabase

Database is the most important deployment as it allows to store/load all data from message brokers,it communicates with Rest APIs directly. We decided to deploy our PostgreSQL database on supabase. A deployed database allows all of the capstone team to have a streamlined database which will make it easier to maintain consistency. More details are described in section infrastructure and tools. 

Supabase allows for easy transfer of databases by assigning them as the leader of the organisation (currently capstone team). Furthermore, the stakeholders are familiar with Supabase and prefer it’s user-friendly interface. The completed project will be handed to our stakeholders from where they will take over to add additional features.

As database setup is essential for all User Stories and tasks, it will be deployed by the end of first iteration (september 29th).

#### B. Message broker RabbitMQ: On AWS

Initially, RabbitMQ will be hosted locally for development. This is because of the high cost associated with deploying the system online. Further down the line, the stakeholder may provide us the budget for deploying the message broker online. It is possible that the stakeholders may run their system on their own server which is why local development is beneficial. Furthermore, most of the capstone team will not be interacting with RabbitMQ and therefore having changes for message brokers will be much easier to manage. RabbitMQ will be contained separately.

The choice for online deployment is possible and we have taken this into consideration. We will be using Amazon MQ in AWS which supports RabbitMQ.

#### C. Backend Server and RestAPI: On AWS & Vercel

The backend consists of all codebase used to manage RabbitMQ and RestAPIs connecting database, frontend and backend together. For development, these will not be deployed until the first release for the stakeholders. This is associated with the cost of running the system on the server. We will contain the system in docker to ensure easy and streamlined setup.

For the release of the product to the stakeholder, the deployment will be made in AWS for simplicity. The deployment will be easy as we will only have to set our environment from development to production.


#### D. Frontend hosting: On Vercel

The frontend app will be mostly static and not require server side rendering. We will be going with vercel for their streamlined process of hosting next.js app as they are the creator of next.js

### 2. Deployment diagram

The deployment diagram is represented below. As we can see, we will have a separate container for frontend, backend and message broker. This allows each container to scale independently from another making it more optimal for deploying.

![image](https://github.com/user-attachments/assets/e7d4b3df-5335-4d99-baf2-62f5dbc5b52f)


### 3. Release Plan

- **Release 1 (Nov 10th)**: By this release we have the database deployed on the cloud. We  have all of our containers setup and some user stories completed.

- **Release 2 (Jan 26)**: We will be done with core elements of the project. We will likely have these deployed on cloud except our RabbitMQ (Message broker). The product will be released to the stakeholders during this date to collect feedback. Moving forward for next releases, the stakeholders feedback will be taken into consideration.

- **Release 3 (February 16th)**: The product will be released to family and friends to try out. It will consist of hubs provided to us by stakeholders and they will test the efficiency. We will continue with the development of less prioritized features and fix any encountered bugs/errors for previous release(s).

- **Release 4 (March 2nd)**: Alpha Release. The product will be ready to release for stakeholder’s trusted clients. We will communicate with the stakeholders to get continuous feedback. We will continue with the development of less prioritized features and fix any encountered bugs/errors for previous release(s).

- **Release 5 (March 16th)**: Beta release. The product will be released to a set of early users. We will communicate with the stakeholders to get continuous feedback. We will start finalizing the development of the project as a whole and fix remaining (ideally) encountered bugs/errors for previous release(s).

- **Release 6 (March 30th)**: Full release. The general release will be published to stakeholders. A plan will be discussed with stakeholders on how they should go forward with the system and list potential remaining bugs if present.
