

# 🏫 School Registration System - AWS Serverless Application

A complete serverless full-stack application built using:

- AWS Lambda
- Amazon API Gateway
- Amazon DynamoDB
- IAM Roles
- HTML/CSS/JavaScript

The application allows users to register students and view student records.

---

# Architecture

             Browser
                |
                |
                v

          API Gateway

                |
    -------------------------
    |                       |
    v                       v

Frontend Lambda Backend Lambda

(HTML Page) ------------------
| |
v v

              GET Lambda       POST Lambda

                   |                |

                   --------+-------

                          |

                          v

                   DynamoDB Table

                   StudentsTable

---

# AWS Services Used

## 1. DynamoDB

DynamoDB is used as the database.

It stores student information.

Example:

```json
{
 "studentId":"uuid",
 "name":"Ravi",
 "class":"8",
 "age":13,
 "gender":"Male",
 "createdAt":"2026-06-16"
}
Creating DynamoDB Table
Step 1

Open:

AWS Console
→ DynamoDB
→ Tables
→ Create Table

Enter:

Table name:

StudentsTable

Partition key:

studentId

Type:

String

Settings:

Capacity mode:
On-demand

Click:

Create table
2. IAM Role Creation

Lambda needs permission to access DynamoDB.

Go:

IAM
→ Roles
→ Create Role

Select:

AWS Service

Use case:

Lambda

Attach policies:

AmazonDynamoDBFullAccess

AWSLambdaBasicExecutionRole

Create role:

Example:

LambdaStudentRole

This role allows:

Lambda logs to CloudWatch
Lambda access to DynamoDB
3. Create Lambda Functions

We created 3 Lambda functions.

Lambda 1: Frontend

Name:

index

Runtime:

Python 3.x

Role:

LambdaStudentRole

Purpose:

Returns HTML page
Shows registration UI
Calls API Gateway

Code returns:

HTML + CSS + JavaScript
Lambda 2: Create Student

Name:

createStudentLambda

Runtime:

Python 3.x

Purpose:

Receives POST request.

Flow:

Frontend

   |
   |
POST student data

   |
   v

API Gateway

   |
   v

createStudentLambda

   |
   v

DynamoDB

Example input:

{
"name":"Ravi",
"class":"8",
"age":"13",
"gender":"Male"
}

It creates:

studentId
createdAt

and saves into DynamoDB.

Lambda 3: Get Students

Name:

getStudentsLambda

Purpose:

Reads all students.

Flow:

Browser

 |

GET

 |

API Gateway

 |

getStudentsLambda

 |

DynamoDB


Returns:

[
 {
 "name":"Ravi",
 "class":"8"
 }
]
4. Create API Gateway

Open:

AWS Console
→ API Gateway
→ Create API

Choose:

REST API

Create:

StudentAPI
Create Resources

Create:

/

Create methods:

GET Method
GET /

Integration:

Lambda Function

Choose:

getStudentsLambda

Enable:

Lambda Proxy Integration
POST Method

Create:

POST /

Integration:

Lambda Function

Choose:

createStudentLambda

Enable:

Lambda Proxy Integration
Frontend Route

Create resource:

/app

Method:

GET

Integration:

index Lambda
5. Enable CORS

For:

/

Enable CORS.

Allow:

GET
POST
OPTIONS
6. Deploy API

Click:

Deploy API

Create stage:

dev

After deployment you get:

Example:

https://xxxx.execute-api.us-east-1.amazonaws.com/dev
7. Connecting Frontend to Backend

Inside frontend Lambda HTML:

JavaScript contains:

const API =
"https://xxxx.execute-api.us-east-1.amazonaws.com/dev";

This URL is API Gateway URL.

Frontend uses it:

GET:

fetch(API)

POST:

fetch(API,{
 method:"POST",
 body:JSON.stringify(student)
})
8. Testing Application

Open browser:

https://xxxx.execute-api.us-east-1.amazonaws.com/dev/app

You see:

School Registration Dashboard

Enter:

Name: Ravi
Class: 8
Age: 13
Gender: Male

Click:

Register Student
Verify Data

Go:

DynamoDB

→ StudentsTable

→ Explore items

New record appears.

Complete Request Flow

Register Student:

Browser

 |

POST JSON

 |

API Gateway

 |

createStudentLambda

 |

put_item()

 |

DynamoDB


View Students:

Browser

 |

GET

 |

API Gateway

 |

getStudentsLambda

 |

scan()

 |

DynamoDB

Project Result

Implemented:

✅ Serverless frontend
✅ Serverless backend
✅ REST API
✅ No EC2 servers
✅ DynamoDB database
✅ IAM security
✅ Full AWS deployment

Future Improvements
Delete student
Update student
Login with Cognito
S3 + CloudFront frontend hosting
CloudWatch monitoring
CI/CD pipeline

