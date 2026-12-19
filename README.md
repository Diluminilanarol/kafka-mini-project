# Apache Kafka Mini Project 🚀

A beginner-friendly hands-on project demonstrating real-time message streaming using **Apache Kafka, Python, and Docker**.

This project explores the fundamental Producer–Consumer architecture of Apache Kafka. A Python Producer sends a sample hardcoded message to a Kafka topic, and a Python Consumer receives and displays that message.

The Kafka environment is managed using Docker Compose, with Kafka UI for monitoring and managing Kafka activities.

## 🎯 Project Objectives

- Understand the fundamentals of Apache Kafka.
- Learn the Producer–Consumer architecture.
- Set up Apache Kafka using Docker Compose.
- Create and manage Kafka topics.
- Send messages using a Python Producer.
- Receive messages using a Python Consumer.
- Monitor Kafka activities through Kafka UI.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Implementing Producer and Consumer |
| Apache Kafka 4.1.2 | Message streaming platform |
| kafka-python | Python Kafka client library |
| Docker | Running Kafka containers |
| Docker Compose | Managing Kafka services |
| Kafka UI | Monitoring Kafka activities |
| VS Code | Development environment |

## 🏗️ Project Architecture

```text
       Python Producer
              |
              | Send Message
              v
       Apache Kafka
              |
         network_packets
              |
              | Receive Message
              v
       Python Consumer
              |
              v
       Display Message
```

Kafka UI is used separately to monitor the Kafka environment.

## 📁 Project Structure

```text
kafka-learning/
│
├── docker-compose.yml
├── README.md
│
├── producer/
│   └── producer.py
│
├── consumer/
│   └── consumer.py
│
└── screenshots/
    └── kafka-producer.png
```

*Note: Virtual environment folders are local development environments and do not need to be uploaded to GitHub.*

## ⚙️ Setup and Installation

### 1. Prerequisites

Install the following:

- [Python](https://www.python.org/downloads/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Visual Studio Code](https://code.visualstudio.com/)

### 2. Clone the Repository

```bash
git clone https://github.com/Diluminilanarol/kafka-mini-project.git
```

Navigate to the project directory:

```bash
cd kafka-mini-project
```

### 3. Start Kafka Using Docker Compose

```bash
docker compose up -d
```

Check running containers:

```bash
docker compose ps
```

### 4. Access Kafka UI

Open your browser:

http://localhost:8080

Use Kafka UI to explore the Kafka broker, topics, and messages.

## 🐍 Python Producer Setup

Navigate to the producer directory:

```bash
cd producer
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment (Windows PowerShell):

```powershell
.\venv\Scripts\Activate
```

Install the Kafka Python library:

```bash
pip install kafka-python
```

Run the producer:

```bash
python producer.py
```

The producer sends a sample hardcoded message to the `network_packets` Kafka topic.

Example terminal output:

```text
Message sent!
Topic: network_packets
Partition: 0
Offset: 0
```

## 📥 Python Consumer Setup

Open another terminal and navigate to the consumer directory:

```bash
cd consumer
```

Create and activate a virtual environment:

```bash
python -m venv venv
```

```powershell
.\venv\Scripts\Activate
```

Install the Kafka Python library:

```bash
pip install kafka-python
```

Run the consumer:

```bash
python consumer.py
```

The consumer listens to the Kafka topic and displays messages published by the producer.

## 📊 Kafka UI

Kafka UI provides a graphical interface to monitor the Kafka environment.

Features explored:

- Viewing Kafka brokers.
- Exploring Kafka topics.
- Inspecting topic partitions.
- Viewing published messages.

Access Kafka UI at:

http://localhost:8080

## 🧠 Key Concepts Learned

Through this project, I gained practical experience with:

- Apache Kafka fundamentals.
- Producer–Consumer architecture.
- Kafka topics and partitions.
- Message publishing and consumption.
- Python integration with Kafka.
- Docker and Docker Compose.
- Kafka broker configuration.
- Real-time message streaming concepts.

## 🌱 Future Improvements

- Implement continuous message production.
- Explore multiple producers and consumers.
- Experiment with different Kafka topics.
- Integrate Kafka with real-world data sources.
- Explore database integration and stream processing.

## 👩‍💻 Author

**Dilumini Lanarol**

Computer Science Undergraduate  
University of Colombo School of Computing (UCSC)

- GitHub: [Diluminilanarol](https://github.com/Diluminilanarol)

---

⭐ A hands-on learning project to understand Apache Kafka and real-time message streaming.


## 📸 Project Demonstration

The following screenshot shows the Kafka environment running through Docker Compose and a Python Producer successfully publishing a message to the `network_packets` topic.

![Kafka Producer Execution](screenshots/kafka-producer.png)

