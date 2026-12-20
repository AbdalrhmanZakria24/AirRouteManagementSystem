
# Air Route Management System

![ASP.NET Core](https://img.shields.io/badge/ASP.NET-Core-512BD4)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-red)
![SignalR](https://img.shields.io/badge/Real--Time-SignalR-blue)
![REST API](https://img.shields.io/badge/API-REST-green)

## Overview

An airline booking and flight management backend developed using ASP.NET Core.

The application combines flight and reservation management with authentication, real-time customer support, and AI-powered customer interaction.

## Key Features

- Flight scheduling and management
- Airline reservation and booking workflows
- JWT authentication and refresh tokens
- AI-powered customer chatbot
- Real-time customer support using SignalR
- Database persistence using Entity Framework Core
- RESTful API integration

## Architecture & Design Patterns

- Layered application structure
- Repository Pattern
- Unit of Work
- Dependency Injection
- Data Transfer Objects
- Separation of business logic and data access

## Technology Stack

| Category | Technologies |
| --- | --- |
| Backend | C#, ASP.NET Core |
| Database | SQL Server, Entity Framework Core |
| Authentication | JWT, Refresh Tokens |
| Real-Time Communication | SignalR |
| Client Integration | RESTful APIs |

## Repository Structure

```text
AirRouteManagementSystem/
├── AirRouteManagementSystem/
│   ├── Areas/
│   ├── DTOs/
│   ├── DataAccess/
│   ├── Model/
│   ├── Repository/
│   ├── Services/
│   ├── SignalR/
│   ├── UnitOfWork/
│   └── Utilities/
├── Images/
└── AirRouteManagementSystem.sln
```

## Getting Started

```bash
git clone https://github.com/AbdalrhmanZakria24/AirRouteManagementSystem.git
cd AirRouteManagementSystem
dotnet restore
```

Configure the database connection string and any external service credentials in your local development environment.

```bash
dotnet run --project AirRouteManagementSystem
```

## Author

**Abdalrhman Mohamed Zakaria**

.NET Backend Developer

[Portfolio](https://abdalrhmanzakria24.github.io/abdalrhman-portfolio/) | [GitHub](https://github.com/AbdalrhmanZakria24)
