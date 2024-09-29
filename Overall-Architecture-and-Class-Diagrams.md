### 1. Overarching Architecture:

![image](https://github.com/user-attachments/assets/382f9ce1-3624-494a-a643-63986809b39b)

- Our overarching architecture starts with the producers. Producers are entities that create messages. I.e. the hubs, the website, and the mobile app. Messages can be smart home device events, alerts, notifications, or announcements. Messages are sent to the message broker. 
- The message broker contains queues for consumers to retrieve messages asynchronously, ensuring that they can process data at their own pace while allowing producers to continue sending messages without waiting for consumers to be ready. It contains an event broker that facilitates the routing of messages to their appropriate queues (exchange). The relationship between the exchange and the queue is called binding. It defines the rules based on routing keys and patterns.
- Queues are subscribed by managers(consumers) contained in the message broker. Consumers will consist of persistence, alert service, log manager, notification manager, chat messages, and announcements. Not all services scale in parallel the same way and have different runtime so we need these systems decoupled through the message broker; each consumer can retrieve their appropriate data individually and process the information independently.
- While the message broker can manage asynchronous communication between our different components and services, some data must have persistence. RabbitMQ has limited persistence and thus, a PostgreSQL database is required to store these appropriate data. Both persistence, from the message broker, and the web application will make requests to a REST api that manages this database.

### 2. Components:

#### 2.1 Senders
Senders consists of:
1. **Hubs**
2. **Website**
3. **Mobile App**

#### 2.2 Message broker 
Message broker consists of:
1. **Exchange**: Determines how messages are routed to different queues.
2. **Bindings**: Rules that define the relationship between exchanges and queues.
3. **Queues**: The channels where messages are stored until consumed by a service.

#### 2.3 Consumers
Consumers consists of:
1. **Persistence**
2. **Alert Manager**
3. **Log Manager**
4. **Notification Manager**
5. **Chat Message Manager**
5. **Announcements Manager**

#### 2.4 Database
PostgreSQL database to store long-term data.

### 3. Layers of Our System:

#### 3.1 Presentation Layer
- **Components**: Hubs, Website, Mobile App (producers)
- **Function**: This layer consists of the user interface and APIs (RPI) that interact with the system. The producers in this layer generate and send messages to the message broker.

#### 3.2 Application Layer
- **Components**: Message Broker
- **Function**: Manages message routing and delivery, decoupling the senders from the consumers. It controls how messages are managed and routed to their appropriate destinations.

#### 3.3 Microservice Layer
- **Components**: Persistence, Alert Service, Log Manager, Notification Manager, Chat Messages, Announcements (consumers)
- **Function**: Processes messages received from the queues and executes the necessary business logic.

#### 3.4 Infrastructure Layer
- **Components**: Message Broker infrastructure, Database, Networking
- **Function**: Provides the underlying support and resources (e.g., networking, data storage, messaging infrastructure) required by other layers to function efficiently.



