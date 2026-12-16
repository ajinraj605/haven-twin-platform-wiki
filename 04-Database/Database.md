# Application Database

The application database (Amazon DynamoDB) holds the platform's business records: devices, ownership, activation sessions, schedules, commands and audit history. It never holds authentication secrets or device private keys.

- [Database Design](Database-Design): how the database is used, including write rules, indexes and cost.
- [Database Schema](Database-Schema): schema diagram and field definitions.
