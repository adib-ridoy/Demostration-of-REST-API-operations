# REST APIs Project

A Node.js Express application demonstrating REST API operations (CRUD) using the Secrets API. This project showcases all HTTP methods: GET, POST, PUT, PATCH, and DELETE.

## Features

- **GET Request**: Retrieve a secret by ID
- **POST Request**: Create a new secret
- **PUT Request**: Replace an entire secret resource
- **PATCH Request**: Partially update a secret resource
- **DELETE Request**: Delete a secret by ID
- Bearer token authentication for secure API access

## Technologies Used

- Node.js
- Express.js
- Axios
- Body-Parser
- EJS (Embedded JavaScript templates)

## Prerequisites

- Node.js installed on your machine
- npm (Node Package Manager)
- A valid Bearer token from the Secrets API

## Installation

1. Clone or download the project
2. Navigate to the project directory:
   ```bash
   cd "Your project directory"
   ```
3. Install dependencies:
   ```bash
   npm install
   ```

## Configuration

Update the Bearer token in `index.js` with your own token:

```javascript
const yourBearerToken = "your_bearer_token_here";
```

You can obtain a Bearer token from the [Secrets API](https://secrets-api.appbrewery.com/).

## Running the Application

### Using Node:
```bash
node index.js
```

### Using Nodemon (for development):
```bash
nodemon index.js
```

The server will start on `http://localhost:3000`

## API Endpoints

### 1. Home Page
- **URL**: `/`
- **Method**: GET
- **Description**: Displays the home page with initial content

### 2. Get Secret
- **URL**: `/get-secret`
- **Method**: POST
- **Description**: Retrieves a secret by its ID
- **Request Body**: 
  ```json
  {
    "id": 1
  }
  ```
- **Requires**: Valid Bearer token

### 3. Create Secret (Post)
- **URL**: `/post-secret`
- **Method**: POST
- **Description**: Creates a new secret in the API
- **Request Body**: 
  ```json
  {
    "secret": "Your secret text",
    "score": 5
  }
  ```
- **Requires**: Valid Bearer token

### 4. Update Secret (Put)
- **URL**: `/put-secret`
- **Method**: PUT
- **Description**: Completely replaces a secret with new data
- **Request Body**: 
  ```json
  {
    "id": 1,
    "secret": "Updated secret text",
    "score": 8
  }
  ```
- **Requires**: Valid Bearer token

### 5. Partial Update Secret (Patch)
- **URL**: `/patch-secret`
- **Method**: PATCH
- **Description**: Partially updates a secret (only specified fields)
- **Request Body**: 
  ```json
  {
    "id": 1,
    "secret": "Partially updated text"
  }
  ```
- **Requires**: Valid Bearer token

### 6. Delete Secret
- **URL**: `/delete-secret`
- **Method**: POST
- **Description**: Deletes a secret by its ID
- **Request Body**: 
  ```json
  {
    "id": 1
  }
  ```
- **Requires**: Valid Bearer token

## External API

This project uses the Secrets API for CRUD operations:
- **Base URL**: `https://secrets-api.appbrewery.com`
- **Documentation**: [https://secrets-api.appbrewery.com/](https://secrets-api.appbrewery.com/)

## Project Structure

```
5.5 REST APIs/
├── node_modules/
├── views/
│   └── index.ejs
├── .gitignore
├── index.js
├── package.json
├── package-lock.json
└── README.md
```

## Dependencies

- **express**: ^4.18.2 - Web framework for Node.js
- **axios**: ^1.4.0 - Promise-based HTTP client for API requests
- **body-parser**: ^1.20.2 - Middleware to parse request bodies
- **ejs**: ^3.1.9 - Template engine for rendering views

## REST API Methods Explained

| Method | Purpose | Use Case |
|--------|---------|----------|
| GET | Retrieve data | Fetch existing resources |
| POST | Create data | Add new resources |
| PUT | Replace entire resource | Update all fields of a resource |
| PATCH | Partial update | Update specific fields only |
| DELETE | Remove data | Delete resources |

## Testing the API

You can test the endpoints using:
- **Postman**: API testing tool
- **cURL**: Command-line tool
- **VS Code REST Client Extension**: Install and use `.http` files

Example cURL command:
```bash
curl -X POST http://localhost:3000/get-secret \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "id=1"
```

## Troubleshooting

### Bearer Token Error
- Ensure your Bearer token is valid and not expired
- Generate a new token from the Secrets API website

### Connection Errors
- Verify the API server is accessible
- Check your internet connection
- Ensure no firewall is blocking requests

### Request Body Not Being Parsed
- Make sure body-parser middleware is properly configured
- Verify form data is being sent with correct Content-Type header

## Learning Outcomes

By completing this project, you'll understand:
- How to make HTTP requests using Axios
- How to implement all CRUD operations
- How to use Bearer token authentication
- How to handle request bodies with Express and body-parser
- How to work with REST APIs

## License

ISC

## Author

Created as part of a web development course project.
