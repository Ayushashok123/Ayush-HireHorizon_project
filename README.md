# Hire Horizon – Job Portal System

Hire Horizon is a job portal backend application developed using ASP.NET Core Web API and C#. The application provides functionality for job seekers and job providers, allowing users to manage job-related activities through RESTful APIs.

The project focuses on backend development, authentication, database management, and API design.

## Technologies Used

- Backend: C#, ASP.NET Core 8 Web API
- Database: Microsoft SQL Server
- ORM: Entity Framework Core
- Authentication: JWT (JSON Web Token)
- Email Service: MailKit
- Architecture: Web API and Domain projects

## Key Features

### Authentication and Authorization
- JWT-based user authentication.
- Separate roles for Job Seekers and Job Providers.
- Secure access to protected API endpoints.
- Email verification functionality using MailKit.

### Job Seeker
- Job seeker registration and login.
- Profile management.
- Browse and apply for available jobs.
- Manage job applications.

### Job Provider
- Job provider authentication.
- Job posting and management.
- Manage job-related activities.

## Project Structure

The solution is organized into separate projects, including:

- HireHorizonWebApi:Handles HTTP requests, API endpoints, and application functionality.
- Domain: Contains domain-related components and business models.

## Database

The application uses Microsoft SQL Server for data storage and Entity Framework Core for database operations.

The database is managed using the Entity Framework Core Code First approach.

## Getting Started

### Prerequisites

- .NET 8 SDK
- Microsoft SQL Server
- Visual Studio 2022 or Visual Studio Code
- Git

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Ayushashok123/Ayush-HireHorizon_project.git
   ```

2. Open the solution in Visual Studio or navigate to the Web API project directory.

3. Configure the SQL Server connection string in the application's configuration file.

4. Restore the NuGet packages:

   ```bash
   dotnet restore
   ```

5. Build the project:

   ```bash
   dotnet build
   ```

6. Run the Web API project from Visual Studio or using the .NET CLI.

Note: Configure the required database connection and email settings before running the application. Keep passwords, API keys, and other sensitive credentials out of source control.

## API

The application exposes RESTful API endpoints for authentication and job-related operations.

Example endpoint:

```http
POST /api/v1/JobSeeker/Login
```

API endpoints can be explored and tested using Swagger when enabled in the application.

## Author

Ayush K

GitHub: [Ayushashok123](https://github.com/Ayushashok123)
