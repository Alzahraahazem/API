# API

A Talabat-style delivery API built with ASP.NET Core Web API on .NET 8, organized in Clean Architecture.

## Structure

- `Core` — domain layer, service interfaces and service implementations
- `Infrastrucure` — persistence layer and presentation
- `Sahred` — shared DTOs, query parameters and pagination helpers
- `TalabatDemo` — the Web API project (controllers, models, Program.cs)

## Built with

- ASP.NET Core Web API (.NET 8)
- Entity Framework Core 8 and SQL Server
- Swagger (Swashbuckle)
