# MCP Server

A Model Context Protocol (MCP) server implementation that provides tools for OpenAI clients to execute server-side functions. This project includes a time service tool that allows AI models to query current time information for different cities.

## Features

- **Express-based MCP Server**: RESTful server running on port 3000
- **OpenAI Integration**: Client implementation using OpenAI SDK
- **Time Service Tool**: Get current time for any city
- **Tool Execution**: Server-side execution of tools with proper routing and logging

## Project Structure

```
├── src/
│   ├── server.js           # Main MCP server
│   └── routes/
│       └── toolRoutes.js   # Tool execution routes
├── tools/
│   ├── getTime.js          # Time service tool
│   └── index.js            # Tool exports
├── services/
│   └── timeService.js      # Time service implementation
├── config/
│   └── config.js           # Configuration
├── utils/
│   └── logger.js           # Logging utility
├── openai-client.js        # OpenAI client implementation
├── package.json            # Project dependencies
└── README.md              # This file
```

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the root directory with your OpenAI API key:
   ```
   OPENAI_API_KEY=your_api_key_here
   ```

## Running the Application

### Start the Server

```bash
node src/server.js
```

The server will start on `http://localhost:3000`

### Run the Client

In a separate terminal:

```bash
node openai-client.js
```

## Dependencies

- **express** - Web framework for the MCP server
- **openai** - OpenAI SDK for client implementation
- **dotenv** - Environment variable management

## Usage

1. Start the MCP server (handles tool execution requests)
2. Run the OpenAI client (communicates with OpenAI and your MCP server)
3. The client will use OpenAI to process requests and call server tools as needed

## API Endpoints

- `POST /execute` - Execute a tool with arguments
- `/` - Tool route handlers

## Tools Available

- **get_time** - Get current time for a specified city
  - Parameters:
    - `city` (string, required): Name of the city

## Notes

- Ensure the server is running before starting the client
- The OpenAI API key must be set in the `.env` file
- The server listens on port 3000 by default
