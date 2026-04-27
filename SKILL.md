---
name: generate-postman-collection
description: "Generate or update a Postman API collection by analyzing Rails routes, controllers, and RSpec test specs. Use when creating API documentation, onboarding new developers to an API, or keeping Postman collections in sync with Rails code changes."
user-invocable: true
triggers:
  - postman
  - api collection
  - generate postman
  - postman collection
  - api documentation
---

# Generate Postman Collection

Generate or update `postman_collection.json` by analyzing the current state of a Rails API — routes, controllers, and test specs.

## Steps

### 1. Check for API changes

If `postman_collection.json` does not exist, skip to step 2.

```bash
git diff main -- config/routes.rb app/controllers/api/ spec/requests/api/
git diff --cached -- config/routes.rb app/controllers/api/ spec/requests/api/
```

- If both commands produce no output, respond "No API changes detected — skipping Postman collection update" and stop
- Otherwise continue to step 2

### 2. Read Rails routes

```bash
rails routes --grep api
# or parse config/routes.rb directly if rails is unavailable
```

Identify all API endpoints, HTTP methods, and route helpers. Record each route's verb, path, and controller#action.

### 3. Analyze API controllers

```bash
find app/controllers/api/ -name "*.rb" -type f
```

For each controller, read the source and extract:

- `params.require` / `params.permit` calls → required and optional parameters
- `render json:` responses → response structure and status codes
- `before_action` filters → authentication requirements (e.g., `authenticate_user!`)

### 4. Review RSpec tests

```bash
find spec/requests/api/ -name "*_spec.rb" -type f
```

Extract from each spec file:

- `let` / `params` blocks → example request bodies
- `expect(response)` / `expect(json)` → expected responses and status codes
- Context descriptions → validation rules and edge cases

### 5. Generate the Postman collection

Create or update `postman_collection.json` in Postman Collection v2.1 format. Follow this skeleton structure:

```json
{
  "info": {
    "name": "postman_collection",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Folder Name",
      "item": [
        {
          "name": "Endpoint Name",
          "request": {
            "method": "POST",
            "header": [{ "key": "Authorization", "value": "Bearer {{api_token}}" }],
            "body": { "mode": "raw", "raw": "{}", "options": { "raw": { "language": "json" } } },
            "url": { "raw": "{{base_url}}/api/v1/resource", "host": ["{{base_url}}"], "path": ["api","v1","resource"] }
          }
        }
      ]
    }
  ],
  "variable": [
    { "key": "base_url", "value": "http://localhost:3000" },
    { "key": "api_token", "value": "" }
  ]
}
```

Include for every endpoint:

- Logical folder grouping
- Request body examples from RSpec tests (source of truth)
- Query parameters and `Authorization` header where needed
- Test scripts that auto-save the API token after successful login

When updating an existing collection, preserve: collection name (`postman_collection`), variables (`base_url`, `api_token`), folder organization, and the login token auto-save script.

### 6. Validate output

After generating the collection, verify:

1. Parse the JSON to confirm no syntax errors
2. Every route in `config/routes.rb` has a corresponding request
3. Request count matches route count — flag mismatches
4. Authentication requirements are indicated on protected endpoints

If mismatches or ambiguities exist, list them in the summary and ask the user for clarification before finalizing.

### 7. Write and summarize

Write the collection to `postman_collection.json`, then report:

- Total endpoints documented
- New endpoints added
- Endpoints removed or modified
- Any unresolved issues or ambiguities

Notify the user to commit the changes.
