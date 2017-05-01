The budget application has three layers:

![architecture diagram](https://github.com/jimtyhurst/team-budget/blob/architecture-diagram/docs/design/architecture.png)

Dependencies between components exist is only one direction: The UI depends on the Web Service and the Web Service depends on the Database.

## Technology
| Role  | Technology | Framework
| ------------- | ------------- |---|
| User Interface  | JavaScript  | React |
| Web Service  | Python 3.5  | Django |
| Database | PostgreSQL 9.5.5 | (Relational DBMS) |

## Deployment
The three components are deployed separately on AWS EC2 instances. The web service is deployed as a Docker image.
