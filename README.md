# INS205 Web Application

## Overview
This project is a Task Manager web application developed using Node.js and Express. It allows users to add, complete, and delete tasks through a simple and responsive interface.

## Features
- Add new tasks
- Mark tasks as completed
- Delete tasks
- Responsive user interface

## Technologies Used
- HTML
- CSS
- JavaScript
- Node.js
- Express.js
- Docker

## Running Locally

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the application:
   ```bash
   npm start
   ```

3. Open:
   http://localhost:3000

## Docker

Build the image:

```bash
docker build -t ins205-webapp .
```

Run the container:

```bash
docker run -p 3000:3000 ins205-webapp
```

## Author

Emmanuel Ikechukwu Chomini