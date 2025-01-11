## Backend (Devices & Hubs, Message Broker, Microservices and Database)

### Smart Camera Video Streaming Feature: WebRTC, RTSP
[WIP, TODO] 

### Home Assistant
With respect to the stakeholder’s requirements and plans for first release(s); \
<br/>
Home Assistant (HA) plays a central role in our **home automation** infrastructure. It is a time-proven open-source platform that allows users to control and automate a wide range of smart devices and services within their homes, such as lights, sensors, switches, and thermostats. HA is compatible with various hardware platforms and can be installed on **both local machines and cloud servers**. \
<br/>
One of HA's key strengths is its **ability to integrate with third-party services, gateways and devices**, offering a unified interface to manage the entire smart home system. Through its automation features, users can create rules that trigger specific actions—like turning off lights when leaving the house or adjusting the thermostat based on real-time weather data. \
<br/>
In our project, we leverage HA’s REST and WebSocket APIs to interface with the data it manages. The **WebSocket API allows us to receive real-time updates** on device state changes and statistics, while the **REST API enables sending commands to control devices or trigger actions** within the system. \
To make HA more accessible; especially for users who may not be as tech-savvy; and for ease of use, we are **implementing layer(s) of abstraction on top of HA**. This simplifies interactions with the system and makes it easier to use the automation features without needing to dive into HA’s more complex configurations. \
<br/>
An **HA daemon will be running on the Hub server components** (Raspberry Pi (RPI) or any Linux-driven centra processing unit, **one per household**) and this is where our layered implementation of Hubs comes in and acts as an interface of HA to the rest of our system. 
> *For more details about HA, visit the [official Home Assistant website](https://www.home-assistant.io/).*

### Docker & DockerSwarm
Docker containerization plays a crucial role in the home automation project by encapsulating each component, such as individual hub servers and management tools, within lightweight, portable containers. This approach ensures consistent environments across development, testing, and production, allowing for easy deployment and scaling of services that manage the smart and IoT devices like bulbs and thermostats. By isolating dependencies and configurations Docker enhances the reliability and maintainability of the system, simplifies the management of updates, and facilitates inter-container communications while still keeping them encapsulated. Our Dockerfile (and Images they generate) for hubs would contain the Home Assistant software, any device drivers, communication protocols for messages and servers, etc…
</br>
Container manager / Main orchestration tool will be Docker Swarm. It ensures home automation Docker containers (hubs) are deployed, monitored, and scaled as needed. Our container manager will eventually integrate DevOps practices such as CI/CD Docker pipelines to automatically build, test and deploy new versions of either hubs or backend services to any households.
> Docs on Swarm mode: *https://docs.docker.com/engine/swarm/*
</br>

**Key Points & Role of Docker Swarm**
- **Simplicity, Resource Optimization**: Docker Swarm is lightweight, easy to set up and use, especially for users already familiar with Docker. Swarm allocates resources efficiently across clusters household hubs to avoid performance issues in intra-cluster communications.
- **High Availability, Self-Healing & Replicas**: Swarm automatically redistributes workloads across nodes if a container fails, ensuring continuous service; It restarts failed containers or migrates them to maintain hub availability; easy to replace crashed containers or nodes using replicas’ container instances’ image(s).
- **Load Balancing, Updates, Scaling**: Traffic is distributed evenly across containers to prevent overloading any single hub. Swarm mode simplifies container updates and maintenance, makes scaling and extensibility seamless for owners of a cluster of hubs, and load balancing across multiple hubs from a single point.
- **Security**: Swarm provides encrypted communication between nodes and supports role-based access control (RBAC).
- **Centralized Management, internally and externally**: Swarm leverages overlay Docker networks that enables communication between containers running on different nodes in the Swarm cluster (and for them to effectively horizontally scale). This ensures that services distributed across nodes can communicate as if they were on the same network, regardless of physical location.
- **Auto deployment from Registry, Rolling updates**: Auto deployment in Docker Swarm enables continuous deployment by automatically updating services when new container images are pushed from a Docker registry, using CI/CD pipelines. Swarm ensures no downtime rolling  updates (of existing hubs) and deployments (of new hubs), maintaining service availability, usability, supportability; and providing new hubs or updates quickly, readily and flexibly accessible to end-users.

### RabbitMQ

> Official website: *https://www.rabbitmq.com/*

Role: RabbitMQ serves as the message broker in our home automation project, facilitating communication between various backend services, databases/persistence layers, apis, gateways, clients, and hubs; It relies on asynchronous message/event-driven interactions in a naturally distributed architecture of exchanges and ordered priority queues.

#### Key RabbitMQ Concepts in project scope:
- **AMQP**: The Advanced Message Queuing Protocol (AMQP) underpins RabbitMQ, providing a standardized messaging protocol (instead of something like HTTP) that ensures reliable, secure, and efficient message transmission between producers and consumers.
- **Messages**: A bit like AMQP Packets. A message consists of: 1. Payload (actual data) , 2. Properties/Metadata (Priority, timestamp, expiration,etc..) 3. Headers (extra routing, pre/post-processing,etc..). Messages in our system; From Producers: smart/IoT device events, HA commands, device status and statistics updates; To consumers as: Alerts, notifications, internal triggers, Rest API routes request, logs request, auth request.
- **Queues**: Messages are stored in queues until they are processed by consumers. This mechanism allows for asynchronous communication and decouples the services involved.
- **Exchanges**: RabbitMQ uses exchanges to route messages to the appropriate queues based on specific routing rules. This flexibility supports various routing strategies, including direct, topic, and fan-out exchanges. Specifically, Topics Exchanges will be useful for our project as it will allow for easy pattern based filtering of messages based on their binding and routing keys, which will put messages in the right queues, with the right priorities and with the right durability / persistence. 
- **Producers and Consumers**: Producers are the services generating messages (e.g., alert notifications from sensors), while consumers process these messages (e.g., a logging service or a database handler).

#### RabbitMQ/AMQP Advantages for our requirements:
- **Reliable Event and Request Acknowledgment**: RabbitMQ ensures messages are acknowledged upon receipt, preventing data loss and ensuring reliability in event-driven processes. Examples; ACKs: In your system, this ensures that if a hub or backend fails to process a message (e.g., due to a network error), the message is not lost and can be reprocessed. Prefetch Counts: If a hub can only process one command at a time, you would set the prefetch count to 1 to ensure that the hub does not receive more than one command simultaneously. 
- **Queue-Based Architecture, Priority and Ordering, Responsiveness**: The queue-based model supports low latency and real-time processing, making it ideal for handling quick responses in a home automation environment. Queues support message ordering and priority, allowing us to manage the sequence in which messages are processed based on their importance. By assigning priority levels to messages, we can ensure that critical alerts, such as water leaks or smoke detections, are addressed promptly before less urgent notifications.
- **Efficient Handling of Low to Mid Volume**: RabbitMQ excels in scenarios with low to moderate message volumes, allowing for fast processing and efficient resource use in the case of our hubs cluster.
- **Persistence and Durability Use cases**:  I. Durable Queue without Persistent Messages: "A durable queue receives real-time sensor updates; if the server crashes, queue config is save but the messages are lost. II. " Persistent Messages in a Non-Durable Queue: "A non-durable queue holds battery level notifications marked as persistent, but they are lost if the queue is deleted or the broker restarts." III. Durable Queue with Persistent Messages: "A durable queue captures critical water leak alerts with persistent messages, ensuring they are saved and retrievable even after a broker failure."
- **Simpler Implementation**: The straightforward API and rich documentation make RabbitMQ easier to implement compared to more complex messaging systems.
- **Flexible Routing**: With support for fan-out exchanges, RabbitMQ can distribute messages to multiple handlers (e.g., alerting, logging, persistence) simultaneously, enhancing the system’s responsiveness and versatility. Also support topics exchanges, with allow for pattern based bindings between exchanges and queues; allowing to easily differentiate the intents and needs on a per-message basis efficiently.

#### Specific RabbitMQ Features to leverage for some important use cases
- **Virtual Hosts (vHosts)**: Virtual hosts provide logical isolation between different systems using the same RabbitMQ instance. They are like virtual environments distributed from a single physical running RabbitMQ daemon/Instance. They allow you to have multiple, independent messaging environments within the same RabbitMQ server (centralized in our message broker backend). **In our home automation system, we could use different virtual hosts for each household, but also for different dev environments (i.e., development, testing, and production).**

- **Dead Letter Exchanges (DLX)** : **Could be used for Error/Timeout/Canceled Logs**. A dead letter exchange is an exchange where messages are sent when they cannot be delivered to the intended queue (e.g., because the queue is full, the message expired, or it was rejected by the consumer). Example: DLXs could inherently be useful for canceled or rejected tickets, for error logs when there is any malfunction in communication or stability of IoT devices or even Hub hardware, for error logs of important alerts or notifications that couldn’t be delivered in moments of high traffic or high demand on our system from users
- **Streams for advanced data collection and logging**: RabbitMQ Streams are a recent feature designed for high-throughput, log-like storage of messages, ideal for handling large volumes of data in real-time. Unlike standard queues that delete messages after consumption, streams retain messages for a configurable duration or based on storage limits, allowing consumers to read from any point in the sequence. This is particularly useful in home automation for storing and analyzing events such as sensor readings and device status changes over time, enabling message replay for further analysis.

- **Channels**: RabbitMQ Channels provide a lightweight virtual connection within a single TCP connection to the RabbitMQ broker, allowing multiple operations (many threads and processes) to occur concurrently without the overhead of establishing multiple actual physical connections **(Similar in design to buffered channels in Golang and how they are designed for goroutine concurrent communication)**. In the context of home automation, a single connection from a hub to RabbitMQ can utilize multiple channels for distinct tasks, such as sending device updates and receiving commands simultaneously, optimizing resource use and efficiency.

### Database: PostgreSQL on Supabase


#### Online Hosting
In order to ease the development process the database will be hosted online. This offers several advantages:

- **Easy Access**: It allows frontend and backend developers to access the database from anywhere without any setup and port-forwarding like in local databases. It also makes it easier to integrate with cloud-based development environments.
- **Real-time Collaboration**: All team members work with the same dataset simultaneously. This solves the consistency issues that come with working from separate local copies such as data inconsistencies when two devlopper adds a column/table locally for same tasks with different names.
- **Simplified Setup**: Member can quickly connect without any complex local configurations and disruption from their system. All they need is the database credential and they are able to access the system. It also simplifies the docker setup as we will no longer need a make docker compose file for database setup, for CI/CD pipelines and reduce required resources in developper's computer.

#### Relational Database Choice
Our decision to use a relational database is based on several factors:

- **Complex Data Relationships**: Our system requires joining multiple tables for creating sophisticated queries while maintaining consistency. In comparison, NoSQL databases requires multiple queries and join at application-level which can lead to data duplication.
- **ACID Compliance** : ACID (Atomicity, Consistency, Isolation, Durability) is essential for our project as the hubs events are considerent as critical operations. We need to ensure that our system either complete a transaction or it does not/rollback (Atomicity). In addition, we want to update the state of our system upon receiving an event from the hub (consistency). Furthermore, our system will be interacting with multiple sensors in concurrent operations and since we don't want them to interfere with each other (Isolation). At last, we want to keep track of a an event when it is committed to the database so it remains stored (durability). 
- **Scalability**: While relational databases scale vertically, they can easily handle ~100 million rows before any significant latency issues starts happening. This far exceeds our requirements.
- **Stakeholder Preference**: Our stakeholders who have plans on working on this system after our project are familiar with relational database. Using a relational database can make it easier for stakeholders to move foward with the project.
- **Considerations**: In case where the stakeholders system expands beyond ~100 million rows (not in scope of our project), switching to NoSQL database might be beneficial. 

#### Why PostgreSQL over MySQL?
There are several reasons why we opted for PostgresSQL over MySQL when it comes to picking a database. Here are the 2 main reasons:

- **Open Source**: Unlike MySQL, PostgreSQL is fully open-source. Therefore, we won't need to purchase a license which reduces costs.
- **Feature-Rich**: Offers advanced features like:
    - Full-text search: PostgreSQL offer full-text search with advanced features like phrase search and language-specific stemming where as MySQL can perform full-text search but with limited operations provided by MyISAM and InnoDB storage engines making PostgresSQL a better choice.
    - JSON support: Both databases support Json data but PostgreSQL offer a better indexing and complex query support than MySQL making it ideal for web applications.

### Hubs & Broker related backend: Golang programming language
> Welcome page, docs, playground, tour for Go: *https://go.dev/doc/*

> Relevant samples of code and justification of Go design will appear here once project codebase is further developed 

## Frontend
We have selected the following libraries and tools based on stakeholder preferences.

###  [NextJS](https://nextjs.org/docs?utm_source=create-next-app&utm_medium=appdir-template-tw&utm_campaign=create-next-app)
Next.js is our chosen React framework for building the frontend. Its built-in server-side rendering (SSR) and static site generation (SSG) provide improved performance and SEO, aligning with our goal of delivering a fast, responsive user interface. Next.js also simplifies routing and API handling, making it a robust choice for our dynamic frontend needs.

###  [Tailwind](https://tailwindcss.com/)
TailwindCSS offers utility-first CSS to design highly customizable, responsive user interfaces efficiently. Its lightweight, responsive framework allows developers to style elements directly within HTML, speeding up the design process while maintaining a clean, manageable stylesheet, ideal for crafting our project’s modern UI.

###  [Typescript](https://www.typescriptlang.org/)
TypeScript brings static typing to our project, reducing the likelihood of runtime errors and improving overall code quality. Its integration with JavaScript allows for seamless code refactoring, making it easier to scale and maintain our codebase over time, especially with the increasing complexity of our frontend.

###  [ESLint](https://eslint.org/)
ESLint ensures our code adheres to best practices by enforcing a consistent code style and detecting potential errors early in the development process. By catching issues like unused variables or deprecated functions, ESLint helps maintain code cleanliness, contributing to better overall project quality.
