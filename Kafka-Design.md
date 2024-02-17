# Kafka design

## Kafka for choreography pattern

* Single topic(name=order-topic) will be consume by all microservices, Each microservice will ignore the event that they don't want.
* Partitions ? -> Not yet decided.
* Consumer Groups should be added for each microservice, so multiple instances/replicas of microservice can receive only one message.
* Microservices needs to ignore the message if they are not consumers of that message.

## Kafka for orchestrator pattern
* How kafka fits in orchestration pattern ? -> Any one who are sending request to the orchestration ms, they need to send it to orchestrator kafka topic. So, it can be async and it will persist the message in broker if orchestration ms is down.
* orchestrator-topic is used in orchestrator pattern. Topic will only be consume by orchestrator ms.
