## API Journeys (Choreography Pattern)

### 1) Place a order with wallet payment mode
* ~~The user initiates the order, and the request goes through the API gateway to the Order MS.~~
* The Order microservice receives a request to create an order. It creates an order with the status "Initiated" and publishes an "OrderInitiated" event.
* The Payment microservice listens for the "OrderInitiated" event. Upon receiving the event, it attempts to process the payment by calling HTTP call to the Wallet microservice. If the payment is successful, it publishes a "PaymentSucceeded" event. If the payment fails, it publishes a "PaymentFailed" event with a reason.
* The Payment MS communicates with the Wallet MS to check if the wallet has enough balance. If so, it subtracts the required amount and confirms the payment.
* Payment MS then publishes an event to Kafka, which both the Order MS and Inventory MS(Need to check for inventory) listen to.
* The Order microservice listens for both the "PaymentSucceeded" and "PaymentFailed" events. If it receives a "PaymentSucceeded" event, it updates the order status to "PaymentDone". If it receives a "PaymentFailed" event, it updates the order status to "Failed" and stores the reason for the failure.

### 2) Insufficient fund flow for wallet payment mode (Insufficient fund while placing order) -
* Wallet MS throws error to payment MS with insufficent fund
* ~~Payment MS will trigger event to kafa and order MS will receive event with insufficent flow~~
* Payment MS will just return API call to order MS.
* Order MS will update status of order. Either by email or SSE.

### 3) Inventory Reserved flow after payment success -
* When payment is done, then payment ms will create event PaymentSucceeded which will listen by order ms and inventory ms.
* The Inventory microservice listens for the "PaymentSucceeded" event. Upon receiving the event, it checks if there is enough stock for the ordered product. If there is enough stock, it reserves the items for the order and publishes an "InventoryReserved" event. If there isn't enough stock, it publishes an "InventoryInsufficient" event.
* The Order microservice listens for the "InventoryReserved", "InventoryInsufficient", and "PaymentFailed" events. It updates the order status accordingly:
"InventoryReserved": updates the order status to "Placed".
"InventoryInsufficient": updates the order status to "Failed" and stores the reason for the failure (insufficient inventory).
"PaymentFailed": updates the order status to "Failed" and stores the reason for the failure (payment-related issues).

### 4) Inventory insufficient flow and refund payment -
* When the Inventory microservice publishes the "InventoryInsufficient" event, the Payment microservice listens for this event.
* Upon receiving the "InventoryInsufficient" event, the Payment microservice initiates a refund process by calling the Wallet microservice to credit the amount back to the user's wallet. Once the refund is successful, the Payment microservice publishes a "RefundSucceeded" event. If the refund fails for any reason, it publishes a "RefundFailed" event with a reason.
* The Order microservice listens for "InventoryInsufficient" event, the Order microservice will update order with Payment Refund initiated. And Order microservice should notified via
SMS That inventory insufficient.
* The Order microservice listens for the "RefundSucceeded" and "RefundFailed" events. If it receives a "RefundSucceeded" event, it updates the order status to "Failed" with a reason indicating that the inventory was insufficient, and the refund was successful. And it should notified via SMS that refund is done. If it receives a "RefundFailed" event, it updates the order status to "Failed" and stores the reason for the failure (inventory insufficiency and refund-related issues). Refund failed is critical and it need to check.



## Events payload
### ORDER_INITIATED Event
* payload
```
{
  "eventId": "550e8400-e29b-41d4-a716-446655440000",
  "correlationId": "8a2e2d59-9d36-4b87-8ae0-2a4eef15b7f6",
  "eventName": "ORDER_INITIATED",
  "version": "1.0",
  "timestamp": "2023-05-01T12:34:56Z",
  "orderId": "12345",
   "userId": "67890",
   "orderStatus": "INITIATED",
   "paymentType": "WALLET",
   "productId" : "123asf-sfa-2a"
   "productQuantity": 2,
   "price": 1000
}
```
* triggered by = Order MS
* Listen by = Payment MS

### PAYMENT_DONE event
* payload
```
{
  "eventId": "550e8400-e29b-41d4-a716-446655440000",
  "correlationId": "8a2e2d59-9d36-4b87-8ae0-2a4eef7f6",
  "eventName": "PAYMENT_DONE",
  "version": "1.0",
  "timestamp": "2023-05-01T12:34:56Z",
   "orderId": "12345",
   "userId": "67890",
   "orderStatus": "PAYMENT_DONE",
   "paymentType": "WALLET",
   "transactionId": "550sf1100-e29b-41d4-a716-446655440000",
   "productId" : "123asf-sfa-2a"
   "productQuantity": 2
}
```
* triggered by = Payment MS
* Listen by = Order MS, Inventory MS

### PAYMENT_FAIL event
* payload
```
{
  "eventId": "550e8400-e29b-41d4-a716-446655440000",
  "correlationId": "8a2e2d59-9d36-4b87-8ae0-2a4eef7f6",
  "eventName": "PAYMENT_FAIL",
  "version": "1.0",
  "timestamp": "2023-05-01T12:34:56Z",
  "orderId": "12345",
  "userId": "67890",
  "orderStatus": "PAYMENT_FAIL",
  "paymentType": "WALLET",
  "transactionId": "550sf1100-e29b-41d4-a716-446655440000"
  "failReason": "insufficientFund" or "serverError"
}
```
* triggered by = Payment MS
* Listen by = Order MS

### INVENTORY_RESERVERVED event
* payload
```
{
  "eventId": "550e8400-e29b-41d4-a716-446655440000",
  "correlationId": "8a2e2d59-9d36-4b87-8ae0-2a4eef7f6",
  "eventName": "INVENTORY_RESERVERVED",
  "version": "1.0",
  "timestamp": "2023-05-01T12:34:56Z",
  "orderId": "12345",
  "userId": "67890",
  "orderStatus": "INVENTORY_RESERVERVED",
  "paymentType": "WALLET",
  "transactionId": "550sf1100-e29b-41d4-a716-446655440000",
   "productId" : "123asf-sfa-2a",
   "productQuantity": 2
}
```
* triggered by = Inventory MS
* Listen by = Order MS

### INVENTORY_INSUFFICIENT event
* payload
```
{
  "eventId": "550e8400-e29b-41d4-a716-446655440000",
  "correlationId": "8a2e2d59-9d36-4b87-8ae0-2a4eef7f6",
  "eventName": "INVENTORY_INSUFFICIENT",
  "version": "1.0",
  "timestamp": "2023-05-01T12:34:56Z",
  "orderId": "12345",
  "userId": "67890",
  "orderStatus": "INVENTORY_INSUFFICIENT",
  "paymentType": "WALLET",
  "transactionId": "550sf1100-e29b-41d4-a716-446655440000",
  "productId" : "123asf-sfa-2a",
  "productQuantity": 2,
  "inventoryFailReason": "INVENTORY NOT AVAILABLE"
}
```
* triggered by = Inventory MS
* Listen by = Order MS, Payment MS

### REFUND_INITIATED event
* payload
```
{
  "eventId": "550e8400-e29b-41d4-a716-446655440000",
  "correlationId": "8a2e2d59-9d36-4b87-8ae0-2a4eef7f6",
  "eventName": "REFUND_INITIATED",
  "version": "1.0",
  "timestamp": "2023-05-01T12:34:56Z",
  "orderId": "12345",
  "userId": "67890",
  "orderStatus": "ORDER_FAIL",
  "paymentType": "WALLET",
  "transactionId": "550sf1100-e29b-41d4-a716-446655440000",
  "productId" : "123asf-sfa-2a",
  "productQuantity": 2,
  "isPartialOrder": false // Indicates when some amount of quantity is available
}
```
* triggered by = Payment MS
* Listen by = Order MS, Notification MS

### REFUND_DONE event
* payload
```
{
  "eventId": "550e8400-e29b-41d4-a716-446655440000",
  "correlationId": "8a2e2d59-9d36-4b87-8ae0-2a4eef7f6",
  "eventName": "REFUND_DONE",
  "version": "1.0",
  "timestamp": "2023-05-01T12:34:56Z",
  "orderId": "12345",
  "userId": "67890",
  "orderStatus": "ORDER_FAIL",
  "paymentType": "WALLET",
  "transactionId": "550sf1100-e29b-41d4-a716-446655440000",
  "productId" : "123asf-sfa-2a",
  "productQuantity": 2,
  "isPartialOrder": false // Indicates when some amount of quantity is available
}
```
* triggered by = Payment MS
* Listen by = Order MS, Notification MS

## Kafka design
* Single topic -> Yes order-topic. Each microservice will ignore the event that they don't want.
* Partitions ? -> Not yet decided.
* Consumer Groups for each microservice, so multiple instances/replicas of microservice can receive only one message.
* Application needs to ignore the message if they are not consumers of that message, and those eventTypes or eventName will be configurable outside code.
