# CST8915-Lab7
# Akash Nadackanal Vinod
### YouTube video link: https://youtu.be/0rfvjnyg_VI

### Whether RabbitMQ is a stateless or stateful application
Rabbitmq is STATEFUL. it keeps message queues, durable messages, exchanges, bindings, and internal metadata but if we dont use a persistant storage to store data, the results will be erased after the deletion of the pod.

### The implications of running RabbitMQ without persistent storage
Since there is no storage for saving anything, all messages are lost when the RabbitMQ pod restarts. Data cannot be stored in persistent queues without a physical disk. Messages that were being handled also vanish. RabbitMQ is ultimately treated by Kubernetes as a transient, stateless container, which is incorrect for a message broker. This results in message loss and disrupts systems that rely on RabbitMQ for dependable message delivery and storage.

### What happens when the RabbitMQ pod is deleted or restarted?
When the RabbitMQ pod is deleted or restarted, a new instance comes up completely empty, with all queues, messages, and bindings wiped out. The Order Service and Product Service lose access to the previous state they depended on, causing the overall application to behave inconsistently or even fail.

### Potential solutions to this problem (research-based)
The RabbitMQ problem may be resolved by providing it with appropriate persistent storage via a PersistentVolume and PersistentVolumeClaim, as well as by operating it as a StatefulSet rather than a standard Deployment to ensure that its data endures restarts. Using the RabbitMQ Cluster Operator, which manages persistence, high availability, scalability, and recovery automatically, provides an additional choice. Additionally, in order to minimize data loss, production installations usually operate at least three nodes with quorum queues rather than a single solitary RabbitMQ server in AKS. Lastly, by choosing a managed messaging service like Azure Service Bus, which takes care of durability and dependability without requiring any storage or cluster configuration, you may completely avoid these issues.

### Does using Azure Service Bus solve the issues identified with RabbitMQ Configuration in this Lab?
Because Azure Service Bus is a fully managed messaging service that takes care of all dependability and durability issues for you, it resolves the RabbitMQ persistence issue. Messages won't be lost because of container restarts or cluster failures, and there are no storage volumes to set up or pods to manage. With automated replication and built-in high availability, it ensures message longevity with no maintenance on your part.

### Lessons Learned
Canada Central region was not working during deployment, so I used a different region to complete the lab.
