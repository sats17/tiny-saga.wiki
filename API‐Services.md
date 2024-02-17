# Services

### 1) API Gateway
The API gateway acts as a single entry point for client requests, providing load balancing, authentication, and rate limiting.

### 2) Order Microservice (Order MS)
This microservice is responsible for managing orders, including their creation, updating, and retrieval. It also handles order status updates, tracking information, and order history.

Key operations:
* Create order
* Update order
* Get order details
* Update order status

### 3) Payment Microservice (Payment MS)
The Payment MS is responsible for processing payments, including traditional payments made using a wallet.

Key operations:
* Process payment
* Verify wallet balance
* Send notification to user about payment.

### 4) Wallet Microservice (Wallet MS)
This microservice manages user wallets, including checking the available balance and updating the wallet upon successful payment.

Key operations:
* Get wallet balance
* Update wallet balance

### 5) Inventory Microservice (Inventory MS)
The Inventory MS manages stock levels and product availability.
Key operations:
* Check product availability
* Update stock levels

### 6) Orchestrator Service
Service performs orchestration for entire flow. Used in orchestrator pattern.

### 7) Notification Microservice
This microservice is responsible for sending notification to users


