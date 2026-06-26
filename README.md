# Data Redundancy Removal System

## Team Members

   Rajkumar Rajendran,
   Harshinidevi Rajkumar,
   Dhivashyajos David

---

## Project Overview

A serverless cloud-based student registration system built using AWS serverless services and Cloudflare Pages. The application prevents duplicate student records by validating email addresses before storing data in Amazon DynamoDB.

## Technologies Used

* Cloudflare Pages
* Amazon API Gateway
* AWS Lambda
* Amazon DynamoDB
* GitHub

## Architecture

```text
User
   │
   ▼
Cloudflare Pages (HTTPS)
   │
   ▼
Amazon API Gateway
   │
   ▼
AWS Lambda
   │
   ▼
Amazon DynamoDB
```

## Features

* Student Registration Form
* Duplicate Data Detection
* Serverless Backend
* Secure HTTPS Frontend
* Automatic Deployment from GitHub
* Cloud Database Storage

## Workflow

1. User opens the application hosted on Cloudflare Pages.
2. User enters student details.
3. The frontend sends the data to Amazon API Gateway.
4. AWS Lambda validates the request.
5. Lambda checks DynamoDB for an existing email address.
6. If the email already exists:

   * **Student Already Exists**
7. Otherwise:

   * Store the new record in DynamoDB.
   * Return **Student Registered Successfully**.

## Project Architecture

### Frontend

* Cloudflare Pages
* HTML
* JavaScript

### Backend

* Amazon API Gateway
* AWS Lambda
* Amazon DynamoDB

## Task Requirements Satisfied

* ✔ Identify redundant data
* ✔ Validate new data against existing records
* ✔ Prevent duplicate entries
* ✔ Store only unique records
* ✔ Serverless cloud deployment
* ✔ HTTPS-enabled frontend

## Live Demo

🌐 **Website**

https://codealpha-data-redundancy-removal-system-harshini.harshinidevir-d20.workers.dev/

## Repository

Source code is maintained on GitHub and deployed automatically to Cloudflare Pages.

## Conclusion

This project demonstrates a modern serverless architecture where the frontend is hosted on Cloudflare Pages while the backend uses Amazon API Gateway, AWS Lambda, and Amazon DynamoDB. The application efficiently prevents duplicate student registrations and stores only unique records in the database.
