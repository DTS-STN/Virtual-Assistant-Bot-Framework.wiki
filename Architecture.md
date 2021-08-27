# [Project] Software Architecture

We plan to build the application using [Architecture] style. 

## Architecture Diagram

<img width="1309" alt="Screen Shot 2021-08-25 at 1 33 34 PM" src="https://user-images.githubusercontent.com/9325038/131073702-c3ee81d2-d735-4b13-9f24-9efd67ebbe58.png">)

## Technologies

The list of technologies we will use to build the application are as follows:

| Technology          | Purpose                | Version  |
| ------------------- | ---------------------- | -------- |
| [Java]              | [Programming Language] | [11.0.9] |
| [Postgres]          | [Database]             | [13.1]   |
| [Backend Framework] | [Spring Boot]          | [2.4.1]  |
| [Frontend]          | [React]                | [17.0.1] |

## Non-functional Requirements

Non-functional requirement for the project are:

| Quality Attribute | Description                                                  | Target                                                       |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| [Performance]     | [Transaction Response Time]                                  | [2 seconds]                                                  |
| [Availability]    | [System Uptime]                                              | [99.9]                                                       |
| [Throughput]      | [Number of requests/transactions per second at peak time]    | [1000 RPS]                                                   |
| [Auditability]    | [Ability of the application to show what has happened to it, who did it and when] | [A log file that captures the event with the timestamp]      |
| [Reliability]     | [Mean time to recovery]                                      | [System should be able to recover from failure under 5 mins] |
| [Usability]       | [Usability can be described as the capacity of a system to provide a condition for its users to perform the tasks safely, effectively, and efficiently while enjoying the experience] | [Browsers: Chrome, IE, Firefox] <br />[Screen Size]          |

