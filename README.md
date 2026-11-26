# CST8915 Full-stack Cloud-native Development: Deploying and Managing the Algonquin Pet Store (On Steroids) - Lab 8

- Name: Jane Akinyi Odhiambo<br />
- Student ID: 041268593

---

## Demo Video

[YouTube Link](https://youtu.be/6vOPfzKUlTQ)

---

## Project Overview

The demo application consisted of a group of containerized microservices that could be easily deployed into a Kubernetes cluster. It demonstrated a realistic scenario using a polyglot architecture, event-driven design, and common open source back-end services (eg - RabbitMQ, MongoDB). 

The application also leveraged OpenAI models to generate product descriptions and images, which was done using Azure OpenAI.

---

## Task 2: Azure Managed Services

Investigate what Azure managed services could replace self-hosted MongoDB and RabbitMQ.

### 1. Azure Cosmos DB

Azure Cosmos DB is Microsoft's fully managed, globally distributed NoSQL and vector database service that can be used to replace self-hosted MongoDB.

#### Benefits:

- No need to manage MongoDB servers or Kubernetes pods
- Provides automatic scaling and high availability
- Reduces database maintenance and backup management

### 2. Azure Service Bus

Azure Service Bus is a fully managed cloud messaging service that allows apps and services communicate with each other, and can be used to replace self-hosted RabbitMQ.

#### Benefits:

- Provides reliable communication between microservices
- Supports queues and asynchronous messaging
- Reduces RabbitMQ maintainance and monitoring requirements