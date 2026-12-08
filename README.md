# Modern School - AWS Serverless Student Management App

A web app to add students and view all students, built without managing any server.

## Architecture
```
Browser --> S3 (static website: HTML, CSS, JS)
Browser --> API Gateway (REST API) --> Lambda (Python) --> DynamoDB
IAM role: gives Lambda access to DynamoDB
```

## AWS Services
| Service | Use |
|---|---|
| S3 | Hosts the frontend |
| API Gateway | GET and POST endpoints, CORS |
| Lambda | insertStudentData and getStudentData |
| DynamoDB | `studentData` table, partition key `studentid` (String) |
| IAM | Lambda execution role |

## Project Structure
```
frontend/   index.html, add_student.html, fetch_all_students.html, scripts.js
lambda/     insertStudentData.py, getStudentData.py
docs/       setup.md
```

## Setup
See [docs/setup.md](docs/setup.md). Region used: ap-south-1.

## Limitations and Future Improvements
- No login: anyone with the API URL can read and add data. Use dummy data only. Next step: Amazon Cognito.
- Add HTTPS for the website using CloudFront.
- Replace DynamoDB full access with least-privilege permissions.
- Block duplicate student IDs and add update/delete.
- Automate deployment with AWS SAM or Terraform and a CI/CD pipeline.

## Author
Yash
