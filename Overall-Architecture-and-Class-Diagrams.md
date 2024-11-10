### 1. Overarching Architecture:

![Smartess(2)](https://github.com/user-attachments/assets/c4a590b1-27d8-4ab1-89d7-110ec1608ea6)

- Our overarching architecture starts with the producers. Producers are entities that create messages. I.e. the hubs, the website, and the mobile app. Messages can be smart home device events, alerts, notifications, or announcements. Messages are sent to the message broker. 
- The message broker contains queues for consumers to retrieve messages asynchronously, ensuring that they can process data at their own pace while allowing producers to continue sending messages without waiting for consumers to be ready. It contains an event broker that facilitates the routing of messages to their appropriate queues (exchange). The relationship between the exchange and the queue is called binding. It defines the rules based on routing keys and patterns.
- Queues are subscribed by managers(consumers) contained in the message broker. Consumers will consist of persistence, alert service, log manager, notification manager, chat messages, and announcements. Not all services scale in parallel the same way and have different runtime so we need these systems decoupled through the message broker; each consumer can retrieve their appropriate data individually and process the information independently.
- While the message broker can manage asynchronous communication between our different components and services, some data must have persistence. RabbitMQ has limited persistence and thus, a PostgreSQL database is required to store these appropriate data. Both persistence, from the message broker, and the web application will make requests to a REST api that manages this database.

**Role of Message Broker**:<br/>
A message broker facilitates the real-time event processing by decoupling of systems. It acts as an intermediary between applications and services, eliminating interaction with each other. Services can go offline without affecting the entire system. It also introduces asynchronous communication, which is important for performance in high-latency or resource-constrained environments. The message broker is more suited for horizontal scaling. It has fault tolerance with its buffers from the queue and balances load by distributing messages to consumers.

<br/>

### 2. Components:

#### 2.1 Senders
Senders consists of:
1. **Hubs**: Raspberry Pi with connected smart home devices.
2. **Website**: Owner Portal for hub user owners to view information about their units(s).
3. **Mobile App**: Application for tenants to control their smart home devices.

#### 2.2 Message broker 
Message broker consists of:
1. **Exchange**: Determines how messages are routed to different queues.
2. **Bindings**: Rules that define the relationship between exchanges and queues.
3. **Queues**: The channels where messages are stored until consumed by a service.

#### 2.3 Consumers
Consumers consists of:
1. **Persistence**: Long-term data service
2. **Alert Manager**: Alerts for mobile users
3. **Log Manager**: Logs for whole system
4. **Notification Manager**: Notifications for website and mobile users
5. **Chat Message Manager**: Private messages between website users and organizations
5. **Announcements Manager**: Different announcements for all types of website users

#### 2.4 Database
PostgreSQL database to store long-term/persistent data.
MongoDB to store unstructured data.

<br/>

### 3. Layers of Our System:

#### 3.1 Presentation Layer
- **Components**: Hubs, Website, Mobile App (producers)
- **Function**: User interface and RPI that sends messages to the message broker. This layer consists of producers that create messages to send to the message broker.

#### 3.2 Application Layer
- **Components**: Message Broker
- **Function**: Manages message routing and delivery, decoupling the senders from the consumers. How messages are managed and routed.

#### 3.3 Microservice Layer
- **Components**: Persistence, Alert Service, Log Manager, Notification Manager, Chat Messages, Announcements (consumers)
- **Function**: Processes messages received from the queues and executes business logic.

#### 3.4 Infrastructure Layer
- **Components**: Message Broker infrastructure, Database, Networking
- **Function**: Provides support and resources for other layers.

<br/>

### 4. Domain Model
![image](https://github.com/user-attachments/assets/9e42b746-d7af-441b-8495-f5684c583b7c)


### 5. Database Schema
<img width="918" alt="Smartess_db" src="https://github.com/user-attachments/assets/d5954964-5b92-4862-a913-6649181ec514">



