# AWS Step Functions: Ecommerce Order Submission

## What is AWS Step Functions?

AWS Step Functions is a serverless workflow orchestration service. It coordinates multiple steps in an application, controls the order in which they run, passes data between them, and handles retries, timeouts, branching, parallel work, and failures.

A workflow is called a **state machine**. Each step is a **state**. State machines are commonly defined with Amazon States Language (ASL), a JSON-based definition language.

Step Functions is useful when a business process spans multiple services and needs explicit orchestration, visibility, and recovery behavior.

## Ecommerce order submission: reference architecture

![Ecommerce order submission orchestrated by AWS Step Functions](../images/step-functions-ecommerce-order.svg)

The example uses an asynchronous order-submission API and a saga-style workflow. The API acknowledges that the order was accepted for processing; the workflow then coordinates inventory, payment, and fulfillment.

### Request and workflow flow

1. **Customer submits an order.** The web or mobile client sends the cart, customer reference, shipping selection, and an idempotency key to the order API.
2. **API Gateway receives the request.** It routes the request to an Order API Lambda function.
3. **Create the order record.** The Lambda validates the request, checks the idempotency key, creates an order with a status such as `PENDING` in DynamoDB, and starts a Step Functions execution with the order ID and required order data.
4. **Acknowledge the request.** The API returns an accepted response (commonly HTTP 202) with the order ID. The customer can use that ID to check order status.
5. **Reserve inventory.** The workflow asks the inventory service to reserve the requested quantities. If stock cannot be reserved, the order is marked as rejected or failed; payment has not yet been authorized.
6. **Authorize payment.** The workflow requests a payment authorization. Authorization reserves/approves funds; it is not necessarily the same as capturing the payment.
7. **Create fulfillment.** The workflow asks the fulfillment or shipping service to create the fulfillment request.
8. **Confirm the order.** When required steps succeed, the workflow updates the order to `CONFIRMED` (or `PROCESSING`, depending on the business definition) and publishes an order-confirmed event/notification.

### Failure handling and compensation

This is a **saga** pattern: each successful business action that may need to be undone has a corresponding compensating action.

| Failure point | Example handling |
|---|---|
| Inventory reservation fails | Mark the order `REJECTED`; do not attempt payment. |
| Payment authorization fails | Release the inventory reservation, then mark the order `PAYMENT_FAILED`. |
| Fulfillment creation fails after payment authorization | Void the payment authorization, release inventory, and mark the order `FULFILLMENT_FAILED` or route it for manual review. |
| A transient service error occurs | Retry with bounded attempts and backoff; after retries are exhausted, follow the relevant failure/compensation path. |

Compensation is business logic, not a database rollback. A void/refund or inventory release can itself fail, so production workflows should retry safely and route unresolved compensation to an alert/manual-recovery path.

## Main AWS components and responsibilities

| Component | Responsibility |
|---|---|
| Amazon API Gateway | Public HTTPS endpoint for order submission and status queries. |
| AWS Lambda — Order API | Validates input, enforces idempotency, creates the order record, and starts the workflow. |
| AWS Step Functions | Orchestrates the order lifecycle, branching, retries, error handling, and compensation. |
| AWS Lambda or service integrations | Performs individual business actions such as inventory reservation, payment authorization, and fulfillment creation. |
| Amazon DynamoDB | Stores the order record, idempotency key, and current order status. |
| Amazon EventBridge or Amazon SNS | Publishes order lifecycle events or sends notifications to downstream consumers. |
| CloudWatch | Stores workflow logs and supports metrics, alarms, and operational investigation. |

The inventory, payment, and fulfillment services may be internal microservices, Lambda functions, or external provider APIs. Keep payment credentials and sensitive payment data in approved secure systems; do not pass raw card data through workflow state.

## Choosing a workflow type

| Type | Typical fit | Key consideration |
|---|---|---|
| **Standard** | Order processing, approvals, fulfillment, and workflows that may run for a long time | Durable execution history and support for long-running workflows. A good default for this order lifecycle. |
| **Express** | High-volume, short-duration event processing | Designed for high-throughput, short-lived workflows; choose it when its execution semantics and observability model fit the use case. |

For an ecommerce order lifecycle with multiple external systems, retries, compensation, and a need to inspect individual executions, **Standard Workflows are usually the natural starting point**.

## Important Step Functions concepts

- **Task:** Performs work, such as invoking Lambda or calling an AWS service integration.
- **Choice:** Branches based on workflow data, such as whether inventory was reserved.
- **Parallel:** Runs independent branches at the same time.
- **Map:** Processes a collection, such as order line items. Use distributed processing only when the scale and design require it.
- **Wait:** Pauses for a specified duration or until a timestamp.
- **Pass:** Passes or transforms data without calling an external service.
- **Succeed / Fail:** Ends an execution successfully or unsuccessfully.
- **Retry:** Re-attempts a task for configured errors, with controls such as interval, backoff rate, and maximum attempts.
- **Catch:** Routes an error to a recovery or compensation state.
- **Timeout:** Limits how long a task or execution can run.

## Design considerations

### Make tasks safe to retry

A task can be attempted again after a timeout or transient error. Each business operation should therefore be idempotent where possible. For example, use an order ID plus an operation name as an idempotency key when reserving inventory or creating a fulfillment request.

Do not assume that a timeout means the downstream operation did not happen. The service may have completed the operation while its response was lost. Query/reconcile by idempotency key before repeating a non-idempotent action.

### Keep workflow state small and intentional

Pass identifiers and the minimum data required by each step. Store larger order details and sensitive data in the appropriate data store, then pass references such as `orderId` through the workflow. Avoid putting secrets, payment credentials, or unnecessary personal data in execution input or logs.

### Configure retries and catches deliberately

- Retry transient errors such as throttling and temporary service unavailability.
- Use bounded attempts and exponential backoff.
- Do not blindly retry validation errors, insufficient inventory, or declined payments.
- Add Catch paths for expected business failures and technical failures.
- Make compensation operations independently retryable and observable.

### Separate order status from execution status

Step Functions execution status (for example, RUNNING, SUCCEEDED, or FAILED) is not the same as the business order status. Maintain an explicit order status in DynamoDB, such as `PENDING`, `PAYMENT_AUTHORIZED`, `CONFIRMED`, `REJECTED`, or `COMPENSATION_REQUIRED`.

### Consider event-driven integration

After confirmation, publish an event such as `OrderConfirmed` through EventBridge or SNS. Other systems—email, analytics, loyalty, and customer notifications—can react without being tightly coupled to the order workflow. Consider an outbox or equivalent reliable-publishing pattern if the order database update and event publication must be coordinated.

## AWS Console walkthrough

1. Open **AWS Step Functions → State machines**.
2. Select the order state machine and review its definition and configuration.
3. Open **Start execution** and provide a test input containing a sample order ID and line items. Use non-production test services and values.
4. Open the execution details to inspect the visual workflow graph, current state, input/output, timestamps, and any error details.
5. Select a failed Task state to inspect the error and cause, then compare the execution path with the configured Retry and Catch behavior.
6. Review **CloudWatch Logs** and metrics for correlated application/service errors. Use the order ID or execution ARN as a correlation identifier.

Console labels and available views can vary as the AWS console evolves. The diagram in this guide is an illustrative architecture, not a screenshot from a live AWS account.

## Example execution input

This is a simplified example. In production, prefer passing only the data needed by the workflow and references to protected records.

```json
{
  "orderId": "ORD-100045",
  "customerId": "CUST-204",
  "idempotencyKey": "checkout-8f41c2",
  "items": [
    { "sku": "SKU-RED-01", "quantity": 2 },
    { "sku": "SKU-BLU-03", "quantity": 1 }
  ],
  "currency": "USD",
  "totalAmount": 129.97,
  "shippingMethod": "STANDARD"
}
```

## Operational checklist

- [ ] Use a Standard workflow unless a measured requirement favors Express.
- [ ] Make order submission idempotent so client retries do not create duplicate orders.
- [ ] Make inventory, payment, and fulfillment operations safe to retry.
- [ ] Set task timeouts and bounded retry/backoff policies.
- [ ] Define Catch and compensation paths for every important side effect.
- [ ] Persist business order status independently of Step Functions execution status.
- [ ] Alert on failed executions and unresolved compensation.
- [ ] Correlate API requests, order IDs, workflow executions, and downstream service logs.
- [ ] Restrict access to execution input/output and logs that may contain customer information.
- [ ] Test success, business rejection, timeout, duplicate submission, and compensation-failure scenarios.
