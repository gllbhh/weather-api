# Assignment: Understanding Runtime Validation in a Contract-First API

### Gleb Bulygin </br> DIN24S

### [https://github.com/gllbhh/weather-api](https://github.com/gllbhh/weather-api)

---

## 2. Runtime Trace Exercise

![](./img/correct_request.png)

Fig 1. Correct request

![](./img/1.png)

Fig 2. Middleware was executed first

The Middlware runs before the Controller.

![](./img/incorrect_request.png)

Fig 3. Incorrect request

![](./img/2.png)

Fig 4. Only middleware was executed after sending incorrect request.

The middleware is executed befeore the Controller. If the request was incorrect the controller woun't be executed.

![](./img/3.png)

Fig 5. After moving AJV registration below OpenApiValidator.middleware the AJV was not executed

1. _Does AJV execute?_ — No, the AJV middleware does NOT execute (confirmed by no console log)
2. _Does the controller execute?_ — Yes, the controller DOES execute (confirmed in console)
3. _What changed?_ — OpenApiValidator routes to controller -> controller executes -> AJV never runs
4. - OpenApiValidator.middleware is registered first using app.use() - this is global middleware that runs for all routes
   - AJV middleware is registered second using app.post('/weather', weatherValidateMw) - this is route-specific middleware

<div style="page-break-after: always;"></div>

## 3. Schema Validation vs Business Rules

### Modified weather validation

```js
const validateWeather = ajv.compile(weatherSchema);

const weatherValidateMw = (req, res, next) => {
	console.log("AJV middleware executed");
	const ok = validateWeather(req.body);

	const t = req.body?.temperature;
	const cityCode = req.body?.cityCode;
	if (ok && typeof t === "number" && (t < -60 || t > 60)) {
		return res.status(400).json({
			error: "VALIDATION_FAILED",
			message: "temperature must be between -60 and 60",
			details: [{ path: "/temperature", message: "out of allowed range" }],
		});
	}
	if (ok && cityCode === "DXB" && t <= 0) {
		return res.status(400).json({
			error: "VALIDATION_FAILED",
			message: "temperature greater than 0 for city code DXB",
			details: [{ path: "/temperature", message: "out of allowed range" }],
		});
	}
	if (ok && cityCode === "HEL" && (t < -40 || t > 40)) {
		return res.status(400).json({
			error: "VALIDATION_FAILED",
			message: "temperature must be between -40 and 40 for city code HEL",
			details: [{ path: "/temperature", message: "out of allowed range" }],
		});
	}
	if (!ok) {
		return res.status(400).json({
			error: "VALIDATION_FAILED",
			message: "Invalid weather payload",
			details: (validateWeather.errors || []).map((e) => ({
				path: e.instancePath || e.schemaPath,
				message: e.message,
			})),
		});
	}
	next();
};
```

![](./img/4.png)

Fig 6. Request with temperature out of range

![](./img/5.png)

Fig 7. The request with temperature out of range was denided. The Controller never was executed.

1.  _Why can this rule not be fully expressed using simple OpenAPI schema?_
    - OpenAPI schema (JSON Schema) cannot express conditional relationships between different fields. The temperature validation depends on the cityCode value:
      - If cityCode === 'DXB', then temperature > 0
      - If cityCode === 'HEL', then -40 < temperature < 40

2.  _Why is this considered business logic?_
    - Business logic = rules specific to your domain/business requirements, not just data structure.

      Schema validation checks:

            - Is temperature a number?
            - Is cityCode a string?
            - Are required fields present?

      Business logic enforces:

            - Domain-specific constraints: "Dubai (DXB) never goes below freezing"
            - Contextual rules: Temperature validity depends on location
            - Real-world knowledge: Different cities have different climate constraints

      This is knowledge about the business domain (meteorology, geography), not just data types.

3.  _Where would this rule live in a large enterprise system?_
    - Separate validation service: WeatherValidationService. `validateCityTemperature(cityCode, temperature)`
    - Not in controllers or middleware
    - Reusable across different entry points (REST API, GraphQL, message queues)

## 4. Advanced Task – Custom AJV Keyword (Optional for Higher Grade)

```js
ajv.addKeyword({
	keyword: "realisticTemperature",
	type: "number",
	schemaType: "boolean",
	validate: function validate(schema, data) {
		if (!schema) return true; // keyword not active
		if (data < -90 || data > 60) {
			validate.errors = [
				{
					keyword: "realisticTemperature",
					message: "must be between -90 and 60",
					params: { min: -90, max: 60 },
				},
			];
			return false;
		}
		return true;
	},
});
```

![](./img/6.png)

Fig 8. Request rejected from custom keyword

<div style="page-break-after: always;"></div>

### _What is the advantage of a reusable validation keyword?_

DRY (do not repeat yourself) - define validation logic once apply many times

Easier to understand Schema. The code becomes more readable

Centralized Validation logic. In this way error messages will be consistent across the whole applicaton

### _In what kind of enterprise project would this approach be useful?_

- Multi-Domain Data Platforms
- Microservices Architectures
- Multi-Channel Applications
- Regulated Industries
- SaaS Platforms with Customizable Schemas

## 5.Final Reflection

## 1. Why OpenAPI-based routing must remain in this project

OpenAPI-based routing means the API routes (URLs + HTTP methods) are created from the OpenAPI specification file, not manually coded one by one.

It must remain because:

- **Single source of truth:** The OpenAPI document becomes the “master plan” for the API. If the spec says an endpoint exists, the server has it. If the spec changes, the server updates with it. This prevents the code and documentation from drifting apart.
- **Consistency and fewer mistakes:** When routes are generated from the spec, you avoid common human errors like wrong paths, missing parameters, or mismatched request/response shapes.
- **Better teamwork:** Frontend, backend, and testers can all rely on the same contract. People can develop and test in parallel because the API shape is clearly defined.
- **Easier testing and tooling:** Many tools work directly with OpenAPI (mock servers, client generators, API docs, contract tests). Keeping OpenAPI routing allows you to use these tools without extra work.
- **Cleaner architecture:** The project stays organized around contracts and interfaces, not around “whatever was coded first.” That’s important as the API grows.

In short: OpenAPI routing is not just a nice extra—it's the structure that keeps the API reliable, documented, and scalable.

## 2. When framework-level validation is sufficient

Framework-level validation means using what your web framework already provides (often automatically) to validate requests based on types/schemas. For example: validating required fields, data types, and basic formats.

It is sufficient when:

- **You only need basic checks**, like:
  - required vs optional fields
  - string/number/boolean types
  - min/max length or range
  - simple pattern checks (like an email format)

- **The validation rules match OpenAPI/JSON Schema well**, and there are no complex special rules.
- **You want fast development**, and the framework already handles errors in a clean way.
- **The data is not “tricky”**, meaning there’s no deep conditional logic.

Example:  
A `POST /users` request that requires `{ name: string, age: number }` with basic constraints. The framework validation is usually enough.

## 3. When custom AJV validation is necessary

AJV is a powerful JSON Schema validator. Custom AJV validation is necessary when you need validation that the framework cannot do well, or when you need more control.

You need custom AJV validation when:

- **Complex rules are required**, such as:
  - “If `type` is `student`, then `schoolId` is required; otherwise it must be missing.”
  - “At least one of these fields must be present.”
  - “This array must contain unique objects by a specific property.”

- **Deep nested validation needs to be strict**, especially for large or complex payloads.
- **Custom formats or special checks** are needed, like:
  - validating a country-specific ID format
  - validating a custom date format
  - validating business rules that are still “schema-like”

- **You need consistent validation in multiple places**, not just at HTTP request time:
  - validating messages from a queue
  - validating data loaded from files
  - validating objects before saving to a database

- **You need better control of error messages or error structure**, especially if your API requires a specific error response format.
- **You want strict schema behavior**, like rejecting unknown fields (`additionalProperties: false`) everywhere, in a consistent way.

Example:  
A `POST /orders` request where the rules depend on payment type, shipping method, and country—framework-level validation might not cover all these conditions cleanly.

## 4. Why validation is an architectural decision

Validation is not just “checking inputs.” It affects how your whole system behaves and how safe it is.

It’s an architectural decision because it impacts:

- **Security:** Good validation reduces risk from bad inputs (like unexpected fields, wrong types, or malicious payloads).
- **Data quality:** If invalid data gets into your system, it spreads—into logs, databases, integrations, and reports. Fixing later is harder than blocking early.
- **Where responsibility lives:** Architecture decides _where_ validation happens:
  - at the API gateway
  - at the controller layer
  - inside services
  - at database boundaries
  - or at multiple layers

- **Consistency across services:** In bigger systems, you need consistent rules. If each part validates differently, bugs and mismatches appear.
- **Developer experience:** Clear validation makes APIs easier to use and debug. Bad validation causes confusing errors and slower development.
- **Performance and scalability:** Heavy validation everywhere can slow the system. Too little validation can cause expensive failures later. Architecture balances this.

So validation choices shape the system’s reliability, maintainability, and safety—this is why it belongs in architecture planning, not just “add it later” coding.
