# Assignment: Understanding Runtime Validation in a Contract-First API

This assignment is based on a contract-first API project generated from an OpenAPI specification. The backend was created using OpenAPI Generator CLI (nodejs-express-server). Routing is based on OpenAPI. Request validation is implemented using AJV.

IMPORTANT: Do NOT remove OpenApiValidator.middleware. It is responsible for routing based on the OpenAPI specification. You will extend validation logic using AJV while keeping OpenAPI-based routing intact.

## 1. Architectural Context (Read Carefully)

OpenApiValidator.middleware has two responsibilities:

1.  It connects incoming requests to controllers using the OpenAPI specification (operationHandlers).
2.  It can validate requests against the OpenAPI schema (currently disabled with validateRequests: false).

Even though request validation is disabled at the framework level, routing must remain based on OpenAPI. This ensures:  
 • The OpenAPI specification remains the single source of truth.  
 • CI/CD pipelines can detect breaking changes.  
 • Generated clients stay aligned with backend behavior.  
 • Contract-first development is structurally enforced.

In this assignment, you will explore how runtime validation works in practice.

## 2. Runtime Trace Exercise (Hands-On)

You will observe how middleware execution works in practice.

### Step A – Add Console Tracing

Inside weatherValidateMw, add:

console.log('AJV middleware executed');

Inside the controller handling POST /weather, add:

console.log('Controller executed');

### Step B – Send a Valid Request

Restart the server and send a valid POST request.  
 Answer the following:

1. Which log appears first?

2. Which log appears second?

3. Why?

### Step C – Send an Invalid Request

Send an invalid payload.  
 Answer:

1. Does the controller execute?

2. Why or why not?

3. What does this prove about middleware order?

### Step D – Change Middleware Order

Move the AJV middleware registration below OpenApiValidator.middleware.  
 Restart the server and send the same valid request again.

Answer:

1. Does AJV execute?

2. Does the controller execute?

3. What changed?

4. Explain using Express middleware execution order reasoning.

## 3. Schema Validation vs Business Rules

Implement the following rule inside AJV middleware (NOT in the OpenAPI spec):

If cityCode == 'DXB', temperature must be &gt; 0.  
 If cityCode == 'HEL', temperature must be between -40 and 40.

Requirements:  
 • Preserve schema validation.  
 • Preserve custom error format.  
 • Do not modify OpenAPI spec for this rule.

Explain in writing:

• Why can this rule not be fully expressed using simple OpenAPI schema?

• Why is this considered business logic?

• Where would this rule live in a large enterprise system?

## 4. Advanced Task – Custom AJV Keyword (Optional for Higher Grade)

Create a custom AJV keyword called 'realisticTemperature'.  
 It must ensure temperature is between -90 and 60.

Requirements:  
 • Register the keyword before schema compilation.  
 • Apply it in the schema.  
 • Keep OpenAPI-based routing unchanged.

Explain:

• What is the advantage of a reusable validation keyword?

• In what kind of enterprise project would this approach be useful?

## 5. Final Reflection (1–2 pages)

In your own words, explain:  
 • Why OpenAPI-based routing must remain in this project.  
 • When framework-level validation is sufficient.  
 • When custom AJV validation is necessary.  
 • Why validation is an architectural decision.
