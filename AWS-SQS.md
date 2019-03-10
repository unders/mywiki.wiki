* [aws-lambda-sqs-serverless-integration](https://serverless.com/blog/aws-lambda-sqs-serverless-integration/)
* [aws-lambda-adds-amazon-simple-queue-service-to-supported-event-sources](https://aws.amazon.com/blogs/aws/aws-lambda-adds-amazon-simple-queue-service-to-supported-event-sources/)
* [with-sqs-create-package](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs-create-package.html)
* [Using AWS Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
* [API_ReceiveMessage.html](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_ReceiveMessage.html)
* [SQS Pricing](https://aws.amazon.com/sqs/pricing/)
* [configure-aws-sqs-messages-to-trigger-lambda-function](https://cabbagetech.blog/2018/08/09/configure-aws-sqs-messages-to-trigger-lambda-function/)
* [Simple Queue Service API Reference](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/Welcome.html)
* [Amazon Simple Queue Service API Reference](https://docs.aws.amazon.com/cli/latest/reference/sqs/index.html)
* [API_SendMessage](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_SendMessage.html)
* [CommonErrors.html](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/CommonErrors.html)
* [sqs-client-side-buffering-request-batching](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-client-side-buffering-request-batching.html)
* [FAQ](https://aws.amazon.com/sqs/faqs/)
* [sqs-server-side-encryption](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-server-side-encryption.html)
* [amazon-sqs-java-extended-client-lib](https://github.com/awslabs/amazon-sqs-java-extended-client-lib)
* [What Is Amazon Simple Queue Service?](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
* [sqs-how-it-works](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-how-it-works.html)
* [sqs-s3-messages](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-s3-messages.html)
* [sqs-throughput-horizontal-scaling-and-batching](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-throughput-horizontal-scaling-and-batching.html)
* [aws-sqs-simple-queue-service](https://mylearningsonline.com/aws-services/aws-sqs-simple-queue-service/)

### Duplication
* [using-many-consumers-in-sqs-queue](https://stackoverflow.com/questions/37472129/using-many-consumers-in-sqs-queue#38290017)

### Go
* [lambda-go-how-to-create-deployment-package](https://docs.aws.amazon.com/lambda/latest/dg/lambda-go-how-to-create-deployment-package.html)
* [go-programming-model](https://docs.aws.amazon.com/lambda/latest/dg/go-programming-model.html)

### SQS -> Lambda
* Just as a quick note here, our Lambda function timeout has to be lower than the queue’s visibility timeout in order to create the event mapping from SQS to Lambda.
* Standard queues provide at-least-once delivery, which means that each message is delivered at least once.
*  By grouping messages into batches, you can reduce your Amazon SQS costs.
* Instead of trying to process failing messages until they expire, it is better to move them to a dead-letter queue after a few processing attempts.
* Typical latencies for SendMessage, ReceiveMessage, and DeleteMessage API requests are in the tens or low hundreds of milliseconds.
* Amazon SQS long polling results in higher performance at reduced cost in the majority of use cases. 
* The AmazonSQSBufferedAsyncClient for Java provides an implementation of the AmazonSQSAsyncClient interface and adds several important features: Prefetching of messages into a local buffer that allows your application to immediately process messages from Amazon SQS without waiting for the messages to be retrieved
*  This attribute specifies the limit on bytes that an Amazon SQS message can contain. Set this limit to a value between 1,024 bytes (1 KB), and 262,144 bytes (256 KB)
* However, there is a 120,000 limit for the number of inflight messages for a standard queue
* At-Least-Once Delivery – A message is delivered at least once, but occasionally more than one copy of a message is delivered.
* For example, if the latency from an Amazon EC2-based client to Amazon SQS in the same region averages 20 ms, the maximum throughput from a single thread over a single connection averages 50 TPS.
* For example, by default, instances of the AWS SDK for Java AmazonSQSClient class maintain at most 50 connections to Amazon SQS.
* Batching performs more work during each round trip to the service (for example, when you send multiple messages with a single SendMessageBatch request). 
* Because ReceiveMessage can process 10 messages at a time, there is no ReceiveMessageBatch action.
* Because each round trip carries more work, batch requests make more efficient use of threads and connections, improving throughput.
* You can use batched Amazon SQS actions to send, receive, or delete up to 10 messages at a time. Because Amazon SQS charges by the request, batching can substantially reduce your costs.
* delay queue allows the user to set a default delay on a queue such that delivery of all messages enqueued is postponed for that time duration
* Each message receives a system-assigned message ID that SQS returns to with the SendMessage response.
* Consumer should delete the message within the Visibility timeout. If the consumer fails to delete the message before the visibility timeout expires, the message is visible again for other consumers.
* Pricing adds insult to the injury of performance in these services.
If we wanted to scale this application to 1 million messages a second,
the SQS request rate alone would cost $1,584 per hour. Note that this
does not account for the Lambda execution costs. T

### Papers
* [p119-hellerstein-cidr19](http://cidrdb.org/cidr2019/papers/p119-hellerstein-cidr19.pdf)
* [2019/02/goodbye-docker-and-thanks-for-all-fish](https://technodrone.blogspot.com/2019/02/goodbye-docker-and-thanks-for-all-fish.html)
* [azure-container-service-will-retire-on-january-31-2020](https://azure.microsoft.com/en-us/updates/azure-container-service-will-retire-on-january-31-2020/)
* [kubernetes-the-hard-way](https://github.com/kelseyhightower/kubernetes-the-hard-way)

### Kubernetes
* [Azure Kubernetes Service (AKS)](https://docs.microsoft.com/en-us/azure/aks/)
* [KUBERNETES ENGINE](https://cloud.google.com/kubernetes-engine/)
* [Amazon Elastic Container Service for Kubernetes (Amazon EKS)](https://aws.amazon.com/eks/)
* [Alibabacloud - kubernetes](https://www.alibabacloud.com/product/kubernetes)

### Cloud Agnostic
* [gcdk-whats-new-in-march-2019](https://blog.golang.org/gcdk-whats-new-in-march-2019)
* [samples/guestbook](https://github.com/google/go-cloud/tree/master/samples/guestbook)
* [Building Go Applications for the Open Cloud (Cloud Next '18)](https://www.youtube.com/watch?v=_2ZwhvIkgek)