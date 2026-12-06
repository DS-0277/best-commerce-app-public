# Best Commerce: Progress Update

## Project Overview

Best Commerce is a single-store e-commerce platform designed for both web and mobile applications. Customers can browse and search products, manage a shopping cart, complete checkout, save shipping addresses, and view order history.

The platform also includes administrator functionality for managing products, categories, inventory, and order statuses. Both client applications use a shared backend API and database so that business logic remains consistent across platforms.

## My Role

I am the sole developer of Best Commerce. I designed, implemented, tested, documented, and refined the application independently.

## Recent Work Completed

During this progress period, I focused on refining the platform’s business logic, visual layout, and overall user experience. My work included:

- Added a customer wishlist shared across web and mobile, with product saving and removal.

- Refined the web storefront layout and visual design.
- Improved product catalog presentation, category filtering, search, and pagination.
- Refined product and category imagery across the web and mobile experiences.
- Improved saved-address selection during checkout.
- Refined administrator order-status badges, search, and filtering.
- Continued improving the mobile storefront using React Native and Expo.
- Reviewed customer flows such as authentication, cart management, checkout, and order history.
- Performed quality, security, regression, and release-readiness checks.
- Updated project documentation and development notes.

## Technical Architecture

The project uses a monorepo structure with separate web, mobile, and API applications.

- **Web frontend:** React, TypeScript, Vite, React Router, and Tailwind CSS
- **Mobile frontend:** React Native, TypeScript, Expo, Expo Router, and Expo Secure Store
- **Backend API:** Node.js, Express, TypeScript, REST API, Zod, bcrypt, and JWT
- **Database:** PostgreSQL, Prisma ORM, and Supabase
- **Deployment:** Vercel for the web application, Render for the API, and Supabase for PostgreSQL

A major architectural decision was to use one shared backend API for both the web and mobile applications. This keeps authentication, product data, cart rules, checkout logic, inventory validation, and order processing in one centralized location.

## Challenge and Solution

One of my main challenges was becoming more familiar with the business domain of e-commerce. Features such as inventory management, shopping carts, checkout, order creation, saved addresses, and administrator workflows involve many connected rules.

To address this challenge, I researched common e-commerce workflows and broke the system into smaller feature modules. I then documented the requirements and implemented the platform incrementally, validating each area before moving to the next. This helped me better understand how customer actions, inventory, orders, and administrative operations affect one another.

## Key Learnings

This project helped me strengthen my understanding of:

- Designing a multi-client application around a shared REST API.
- Modeling e-commerce entities and relationships with PostgreSQL and Prisma.
- Applying authentication and role-based authorization with JWT.
- Validating API input with Zod.
- Protecting business logic on the backend instead of duplicating it in client applications.
- Handling inventory and checkout rules safely.
- Maintaining consistent user experiences across web and mobile platforms.
- Using documentation, testing, and incremental development to manage a large solo project.

The project also reinforced the importance of understanding the business workflow before implementing technical solutions.

## Project Links

- [Best Commerce public repository](https://github.com/DS-0277/best-commerce-app-public)
- [Best Commerce web application](https://bestcommerce-web.vercel.app/)

This project is still an ongoing learning and development project, and I plan to continue improving its features, usability, testing, and deployment readiness.
