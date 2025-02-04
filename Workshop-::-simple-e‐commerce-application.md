# Workshop :: simple e-commerce application

## Target Audience
* Software testers and QA engineers
* Developers new to structured testing approaches
* Product owners or project managers interested in formal testing models

## Objectives
* Understand how requirements, architecture, design, and development phases map to acceptance, integration, functional, and unit testing in an e-commerce context.
* Experience creating test cases early, ensuring traceability from requirements to deployment.
* Practice with small exercises that reinforce each phase/test activity.
* Emphasize traceability and early test planning.

## Phase 1: Requirements & Acceptance Test
* Emphasize clarity, specificity, and testability.
* Check for ambiguities or missing details (e.g., “What if no payment method is selected?”).

### Example of requirements
* A user must be able to create an account with a valid email and password.
* A user must be able to add one or more items to a cart before checkout.
* A user must be able to select a shipping address and payment method to complete the order.

### Acceptance tests ?
* Acceptance tests ensure the system meets end-user needs and business requirements.
* Mapping: Acceptance Test <-> Requirements.
  * Success cases ?
  * Failure cases ?

### Example of acceptance test case
```
Test Case Name: Successful Order Placement
Pre-conditions: Valid user account, product available in the inventory.
Steps:
  1. Log in with valid credentials.
  2. Search for “Laptop”.
  3. Add laptop to cart.
  4. Proceed to checkout.
  5. Enter valid payment info.
  6. Submit order.
  7. Received notification

Expected Result: 
Order is confirmed, user sees confirmation screen with order details.
```

## Phase 2: Architecture & Integration Test

### High-Level Architecture View
* Frontend
* Backend
  * Customer service
  * Product service
  * Cart service
  * Payment service
  * Order service
  * Notification service
* Database
* External services

### Integration test
* Cart service -> payment service
* Payment service -> Bank's payment gateway(external)

### Example of Integration Test:
```
Name: Cart to Payment Service Integration
Objective: Ensure that the payment service receives correct cart total, user info, and processes payment.
Steps:
  1. The user clicks “Checkout”.
  2. The cart system calculates total and sends it to the payment service.
  3. Payment service contacts external gateway (mock or sandbox).
  4. Payment is approved, response is sent back.

Expected Result: Properly formatted request/response, correct status code, success message.
```
## Phase 3: Design & Functional Test


## Phase 4: Development & Unit Test

