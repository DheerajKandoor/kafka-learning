# Kafka Delivery Boy System

A real-time location tracking system built with Spring Boot and Apache Kafka, simulating delivery location updates between a producer service and a consumer service.

## Overview

This project consists of two microservices:
- **Delivery Boy App (Producer)**: Generates and sends location updates to Kafka
- **End User App (Consumer)**: Consumes and displays location updates from Kafka

## Architecture

```
Delivery Boy Service (Port 8080)
        ↓
    Kafka Topic: location-update-topic
        ↓
End User Service (Port 8081)
```

## Prerequisites

- Java 17 or higher
- Apache Kafka (running on localhost:9092)
- Maven or Gradle
- Spring Boot 3.x

## Project Structure

### Delivery Boy Service (Producer)

```
deliveryboyapp/
├── config/
│   ├── AppConstants.java
│   └── KafkaConfig.java
├── controller/
│   └── LocationController.java
├── service/
│   └── KafkaService.java
└── DeliveryboyappApplication.java
```

### End User Service (Consumer)

```
enduser/
├── AppConstants.java
├── KafkaConfig.java
└── EnduserApplication.java
```

## Configuration

### Delivery Boy Service (application.properties)

```properties
spring.application.name=deliveryboyapp
spring.kafka.producer.bootstrap-servers=localhost:9092
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=org.apache.kafka.common.serialization.StringSerializer
```

### End User Service (application.properties)

```properties
spring.application.name=enduser
server.port=8081
spring.kafka.consumer.bootstrap-servers=localhost:9092
spring.kafka.consumer.group-id=group-1
spring.kafka.consumer.auto-offset-reset=earliest
spring.kafka.consumer.key-deserializer=org.apache.kafka.common.serialization.StringDeserializer
spring.kafka.consumer.value-deserializer=org.apache.kafka.common.serialization.StringDeserializer
```

## Setup Instructions

### 1. Start Apache Kafka

```bash
# Start Zookeeper
bin/zookeeper-server-start.sh config/zookeeper.properties

# Start Kafka Server
bin/kafka-server-start.sh config/server.properties
```

### 2. Start the End User Service (Consumer)

```bash
cd enduser
mvn spring-boot:run
```

The consumer service will start on port 8081 and begin listening for messages.

### 3. Start the Delivery Boy Service (Producer)

```bash
cd deliveryboyapp
mvn spring-boot:run
```

The producer service will start on port 8080.

## API Endpoints

### Delivery Boy Service

#### Update Location
- **URL**: `POST http://localhost:8080/location/update`
- **Description**: Generates 200,000 random location coordinates and sends them to Kafka
- **Response**:
```json
{
  "message": "Location Updated"
}
```

Example using curl:
```bash
curl -X POST http://localhost:8080/location/update
```

## How It Works

1. When you call the `/location/update` endpoint, the Delivery Boy service generates 200,000 random coordinates in the format `( x , y )`
2. Each coordinate is sent as a message to the Kafka topic `location-update-topic`
3. The End User service consumes these messages in real-time and prints them to the console
4. The consumer uses the `group-1` consumer group and reads from the earliest offset

## Key Components

### Producer Side

- **KafkaService**: Handles sending location updates to Kafka using `KafkaTemplate`
- **LocationController**: REST endpoint for triggering location updates
- **KafkaConfig**: Configures the Kafka topic with `TopicBuilder`

### Consumer Side

- **KafkaConfig**: Contains the `@KafkaListener` that automatically consumes messages from the topic

## Technologies Used

- Spring Boot
- Apache Kafka
- Spring Kafka
- SLF4J Logger

## Notes

- The current implementation sends 200,000 messages per request, which may take some time to process
- Location coordinates are randomly generated between 0 and 100
- Messages are consumed and printed to the console of the End User service
- The Kafka topic is automatically created when the producer starts

## Future Enhancements

- Add authentication and authorization
- Implement actual GPS coordinate format (latitude/longitude)
- Add database persistence for location history
- Create a web UI for real-time location visualization
- Add error handling and retry mechanisms
- Implement rate limiting on the producer

## Troubleshooting

- **Kafka Connection Error**: Ensure Kafka is running on localhost:9092
- **Topic Not Found**: The topic should be auto-created, but you can manually create it:
  ```bash
  bin/kafka-topics.sh --create --topic location-update-topic --bootstrap-server localhost:9092
  ```
- **Consumer Not Receiving Messages**: Check that both services are running and the Kafka broker is accessible

## License

This project is open source and available under the MIT License.