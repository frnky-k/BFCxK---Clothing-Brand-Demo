# BFCxK — Beyond Formal Concepts x Kinetic

A full-stack demo e-commerce site for a fictional premium clothing brand, built as a portfolio project. It features a Next.js storefront, a FastAPI backend, PostgreSQL storage, cookie-based JWT authentication, and an admin area protected by role-based access control.

> **🚧 Work in progress.** This project is under active development and is not ready for public use or testing. BFCxK is a demo brand: no real products are sold and no real payments are processed.



## Features

**Storefront**
- Product browsing with a variant system (size, color, etc.)
- Account registration and login
- Address management [in progress]
- Order creation flow [in progress]

**Admin**
- Role-based access control (RBAC) on admin routes
- Product management with soft delete (products are hidden, not erased)

**Backend and security**
- JWT authentication stored in httpOnly cookies, using a custom `Oauth2PasswordCookieBearer`
- Password hashing with bcrypt
- Separate Pydantic input and output schemas
- 7 relational tables managed through SQLAlchemy


## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 15 (App Router), React |
| Backend | FastAPI, SQLAlchemy, Pydantic |
| Database | PostgreSQL |
| Auth | JWT in httpOnly cookies |
| Deployment | Railway (Docker for the backend) |



## Status

- [x] Authentication and role-based access control
- [x] Product and variant management
- [x] Address management and order creation
- [ ] Remaining features and polish (in progress)
- [ ] Setup guide and screenshots



## AI Assistance

- **Me:** project concept, architecture, feature design, implementation, and testing
- **Claude (Anthropic):** debugging help, explanations of errors, code review suggestions


## Documentation

![Project_Documentation](documentation/home.png)
![Project_Documentation](documentation/product.png)
![Project_Documentation](documentation/order.png)
![Project_Documentation](documentation/users.png)
![Project_Documentation](documentation/admin_dashboard.png)
![Project_Documentation](documentation/add_.png)
![Project_Documentation](documentation/add_variant.png)
![Project_Documentation](documentation/delete.png)
![Project_Documentation](documentation/table.png)
![Project_Documentation](documentation/update.png)
