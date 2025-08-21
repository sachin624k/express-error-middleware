# Express Error Handling Middleware

A simple ExpressError.js API demonstrating custom error handling middleware and token-based route protection.

## Features

- Custom `ExpressError` class for structured error objects.
- Middleware to check for a token query parameter for route protection.
- Handles 401 Unauthorized and 500 Internal Server errors gracefully.
- Routes:
  - `/api` - Protected route requiring `?token=giveaccess`.
  - `/` - Root route with a simple welcome message.
  - `/random` - Returns a random string.
  - `/err` - Route that triggers a server error for testing error handling.

## Installation

1. Clone the repository  
git clone https://github.com/yourusername/express-error-middleware.git

2. Navigate into the project directory  
cd express-error-middleware

3. Install dependencies  
npm install express

## Usage

Start the server:

### Test the API

- Access the root:  
  `http://localhost:8080/`  
  Response: *Hi, I am a root.*

- Access protected API with token:  
  `http://localhost:8080/api?token=giveaccess`  
  Response: *data*

- Access protected API without or wrong token:  
  `http://localhost:8080/api`  
  Response: *ACCESS DENIED!* with 401 status code

- Access random route:  
  `http://localhost:8080/random`  
  Response: *This is a random page*

- Access error route to simulate server error:  
  `http://localhost:8080/err`  
  Response: *Some Error* with 500 status code

## Error Handling

Errors are caught and sent with proper HTTP status codes and messages using custom middleware and the `ExpressError` class.

## License

MIT License

---

Feel free to explore and extend this simple error handling example!
