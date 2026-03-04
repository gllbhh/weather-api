# Assignment: Understanding Runtime Validation in a Contract-First API

### Gleb Bulygin </br> DIN24S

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
