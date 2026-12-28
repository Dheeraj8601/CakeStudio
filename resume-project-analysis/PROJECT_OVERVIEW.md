# Project overview

## CakeStudio

CakeStudio is a portfolio e-commerce application for discovering cakes, maintaining carts, checking out, paying, and managing orders. The repository contains a React single-page frontend and an ASP.NET Core REST API backed by SQL Server through EF Core. The checked-in README says the portfolio uses Stripe Test Mode and lists the live demo as “Coming soon”; repository evidence does not establish a currently deployed environment.

## Business problem and workflows

The application models an online bakery storefront and its order lifecycle: catalog browsing and filtering; guest cart plus customer account/cart features; address selection; COD/card checkout; order and payment state; refunds; inventory; reviews and wishlists; admin management; invoice generation/download; and email notifications. Google sign-in, password recovery, and OTP password operations support account access.

## Technology actually evidenced

- Backend: C#, ASP.NET Core Web API targeting .NET 9, EF Core 9, SQL Server provider, DI, Serilog, Hangfire, MailKit, Stripe.net, Google.Apis.Auth, Playwright.
- Frontend: React 19, JavaScript, Vite 8, React Router, Axios, MUI, Formik/Yup, React Toastify, Recharts, Day.js.
- Tests: xUnit, Moq, FluentAssertions. One checked-in test source file contains seven `[Fact]` tests.
- No evidence in this repository of Docker, a CI/CD workflow, cloud hosting configuration, frontend deployment configuration, or EF migration files. `Microsoft.Playwright` is used by invoice generation; it does not establish browser end-to-end tests.

## Objectives and outcomes

The implementation aims to support a shopping-to-fulfillment cycle and demonstrate backend concerns beyond CRUD: payment processor selection, webhook-driven payment updates, cookie-based token transport and CSRF validation, background email work, PDF invoices, and admin workflows. Customer count, orders processed, conversion, revenue, uptime, and latency are not measured here.

## Repository map

- `CakeStudio_React/src/`: pages, components, route setup, contexts, hooks, and Axios service.
- `backend/CakeStudio.API/`: startup/middleware configuration and HTTP controllers.
- `backend/CakeStudio.Application/`: DTOs, contracts, exceptions, helper classes.
- `backend/CakeStudio.Domain/`: enums and domain project.
- `backend/CakeStudio.Persistence/`: EF entities and `CakeStudioDbContext` model configuration.
- `backend/CakeStudio.Infrastructure/`: services, repositories, security services, jobs, hosted service, integrations.
- `backend/CakeStudio.Tests/`: a small unit-test project.
- `docs/`: screenshots and README project documentation.

The working tree already had many modified/untracked generated build outputs, IDE files, runtime logs, and static assets before this analysis. They were left untouched and excluded from metrics. Reports are the only files added by this task.
