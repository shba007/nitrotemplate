# NitroTemplate

HTTP API and MCP server built on Nitro v3.

## Quick start

1. Start the target and select its environment.
2. Run `RESTful API` or `MCP` from Collections.

| Environment | Start with                  | `base_url`                                    |
| ----------- | --------------------------- | --------------------------------------------- |
| Development | `bun run dev`               | `http://localhost:3000`                       |
| Stage       | `docker compose up --build` | `http://localhost:3500`                       |
| Production  | Cloud Docker deployment     | Placeholder in Git; never commit the real URL |

## What is here

| Item                   | Purpose                                                     |
| ---------------------- | ----------------------------------------------------------- |
| Collection RESTful API | Runnable HTTP requests, tests, and response examples        |
| Collection MCP         | Native MCP requests against `/mcp`                          |
| Spec RESTful API       | OpenAPI contract for the HTTP routes                        |
| Mock RESTful API       | Local stand-in for the HTTP API, generated from the spec    |
| Toolset MCP            | Tool names, descriptions, and schemas with static responses |

## Run without the app

```bash
postman mock run "./postman/mocks/restful-api"
```

The mock listens on `http://localhost:4500`. Send `x-mock-response-code: 500` to get the error response.