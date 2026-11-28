
# Enterprise Cloud Service Catalog

## Project Description

This project is a Node.js web application developed using the Express framework. It provides a cloud service catalog interface with two JSON API endpoints: /api/services and /api/status. It displays cloud services such as Amazon EC2, AWS Lambda, Amazon S3, and Google Cloud Run.

## Port Configuration

Locally, the application uses port 8080 as its default port. Users can access it through http://localhost:8080. In production, Vercel manages the deployment environment and provides the appropriate runtime port. The application uses process.env.PORT || 8080 to support both environments. This allows the same application to run locally and in the cloud without manually changing the port configuration.

## Technologies Used

- Node.js
- Express.js
- HTML and CSS
- GitHub
- Vercel
