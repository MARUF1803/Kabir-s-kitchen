# Kabir's Kitchen

Kabir's Kitchen is a full-stack restaurant ordering and management platform with a customer storefront, branch-based order processing, inventory, procurement, promotions, campaigns, cashier operations, and administration.

![Status](https://img.shields.io/badge/status-active-success)
![Frontend](https://img.shields.io/badge/frontend-React%2019%20%7C%20Vite-blue)
![Backend](https://img.shields.io/badge/backend-.NET%2010-purple)
![Database](https://img.shields.io/badge/database-SQL%20Server-red)

## Features

### Customer

- Browse products and categories
- Place regular and custom cake orders
- Use the shopping cart and checkout
- Select and order from branches
- Track guest orders
- Download guest invoices
- View active promotions and campaigns
- Use a responsive mobile-friendly interface

### Administration

- Manage orders
- Manage users and staff
- Apply branch-based authorization
- Configure promotions and hero banners
- Monitor inventory and stock
- Create procurement records and GRNs
- Manage cash shifts
- View reports and operational data

## Technology Stack

### Frontend

- React 19
- Vite
- Ant Design
- Lucide React
- Axios
- Node.js test runner
- OXLint

### Backend

- ASP.NET Core 10
- Entity Framework Core
- SQL Server
- Serilog
- Swagger/OpenAPI
- JWT authentication
- Clean architecture

## Project Structure

```text
Kabir-s-kitchen/
├── frontend/                 # React frontend
├── src/
│   ├── KabirKitchen.Api/     # ASP.NET Core API
│   ├── KabirKitchen.Application/
│   ├── KabirKitchen.Domain/
│   └── KabirKitchen.Infrastructure/
├── tests/
│   └── KabirKitchen.Tests/
├── docker-compose.yml
├── Dockerfile
├── HANDOVER.md
└── KabirKitchen.slnx
```

## Requirements

- .NET SDK 10
- Node.js 20 or later
- npm
- SQL Server
- Docker Desktop (optional)

## Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/MARUF1803/Kabir-s-kitchen.git
cd Kabir-s-kitchen
```

### 2. Configure the Backend

Copy the configuration template and provide environment-specific values:

```powershell
Copy-Item src\KabirKitchen.Api\appsettings.example.json src\KabirKitchen.Api\appsettings.Development.json
```

Use environment variables or the hosting platform's secret store for database and JWT configuration:

```text
ConnectionStrings__DefaultConnection
Jwt__SecretKey
Jwt__Issuer
Jwt__Audience
```

The JWT secret should contain at least 32 UTF-8 bytes.

### 3. Run Backend Tests

```powershell
dotnet test tests\KabirKitchen.Tests\KabirKitchen.Tests.csproj
```

### 4. Start the API

```powershell
dotnet run --project src\KabirKitchen.Api\KabirKitchen.Api.csproj
```

The development API is available at:

```text
http://localhost:5143
```

Swagger is available at:

```text
http://localhost:5143/swagger
```

### 5. Start the Frontend

```powershell
cd frontend
npm install
npm run dev
```

The frontend development server is normally available at:

```text
http://localhost:5173
```

## Frontend Configuration

Development:

```text
VITE_API_BASE_URL=http://localhost:5143/api
```

Production:

```text
VITE_API_BASE_URL=https://api.example.com/api
```

The production frontend build requires an absolute HTTPS API URL. Set this before running `npm run build`.

## Docker

```powershell
docker compose up --build
```

Replace demo passwords and secrets before using Docker outside a local development environment.

## Testing

### Backend

```powershell
dotnet test tests\KabirKitchen.Tests\KabirKitchen.Tests.csproj
```

### Frontend

```powershell
cd frontend
npm test
npm run lint
npm run build
```

## Deployment Notes

- Configure production SQL Server.
- Configure HTTPS and exact CORS origins.
- Store secrets outside Git.
- Configure persistent storage for uploaded banner files.
- Test database migrations on staging before production.
- Test payment provider callbacks before enabling online payments.
- Configure SMS and courier providers if required.
- Create authorized branch staff accounts before launch.

## Security

- Never commit passwords, private keys, or JWT secrets.
- Use environment variables or a secret manager.
- Keep development, staging, and production databases separate.
- Restrict staff permissions by role and branch.
- Use HTTPS in production.
- Rotate exposed or demo secrets.

## Known Limitations

- Real payment gateways require merchant credentials and callback configuration.
- SMS and courier providers are not configured.
- Table reservation requires a backend API and has not been implemented.
- Production SQL Server, hosted deployment, and real provider callbacks have not been end-to-end verified.

## Documentation

Additional project status and deployment guidance is available in [HANDOVER.md](HANDOVER.md).

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Create a pull request.

## License

Add a license before publishing if you want other users to know how the project may be used or distributed.
