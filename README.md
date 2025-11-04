# Blog CMS with GraphQL API

A modern, full-featured Blog Content Management System built with NestJS and GraphQL, demonstrating advanced understanding of REST and GraphQL APIs, complex data relationships, and modern web development practices.

## 🚀 Features

### Core Functionality
- **Nest GraphQL (Code-First Approach)**: Type-safe GraphQL API using decorators and TypeScript
- **Prisma ORM**: Modern database toolkit with type-safe database access
- **JWT Authentication**: Secure authentication system with JSON Web Tokens
- **Custom Guards**: Flexible authorization guards for role-based access control
- **Pagination, Filtering & Sorting**: Advanced query capabilities for efficient data retrieval
- **Image Upload**: Support for cloud storage services (AWS S3 / Cloudinary)
- **Admin Panel**: Optional Next.js-based admin interface for content management

## 🏗️ Architecture

This project demonstrates:
- Understanding of both REST and GraphQL paradigms
- Complex data relationships and database modeling
- Modern authentication and authorization patterns
- Scalable file upload and storage solutions
- Separation of concerns with a modular architecture

## 📋 Technology Stack

- **Backend Framework**: NestJS
- **API**: GraphQL (Code-First)
- **ORM**: Prisma
- **Authentication**: JWT
- **Storage**: AWS S3 / Cloudinary
- **Admin Panel**: Next.js (Optional)

## 🛠️ Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- PostgreSQL / MySQL / SQLite (depending on your database choice)
- AWS S3 account or Cloudinary account (for image uploads)

## 📦 Installation

```bash
# Clone the repository
git clone <repository-url>

# Navigate to project directory
cd blog-cms-nestjs

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env

# Configure your database and service credentials in .env

# Run Prisma migrations
npx prisma migrate dev

# Generate Prisma Client
npx prisma generate

# Start the development server
npm run start:dev
```

## 🔧 Environment Variables

Create a `.env` file with the following variables:

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/blogcms"

# JWT
JWT_SECRET="your-secret-key"
JWT_EXPIRES_IN="7d"

# AWS S3 (Optional)
AWS_ACCESS_KEY_ID="your-access-key"
AWS_SECRET_ACCESS_KEY="your-secret-key"
AWS_REGION="your-region"
AWS_S3_BUCKET="your-bucket-name"

# Cloudinary (Optional)
CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-api-key"
CLOUDINARY_API_SECRET="your-api-secret"
```

## 📚 GraphQL Schema

The API provides a comprehensive GraphQL schema for managing blog content:

- **Users**: Authentication and user management
- **Posts**: Blog post creation, editing, and management
- **Categories**: Content categorization
- **Tags**: Content tagging system
- **Comments**: User comments on posts
- **Media**: Image and file uploads

## 🔐 Authentication

The system uses JWT-based authentication with custom guards for:
- Route protection
- Role-based access control (Admin, Editor, Author, User)
- Resource ownership validation

## 📄 API Features

### Pagination
Efficiently handle large datasets with cursor-based or offset-based pagination.

### Filtering
Advanced filtering capabilities for posts, users, and other entities.

### Sorting
Flexible sorting options for query results.

## 🖼️ Image Upload

Supports multiple cloud storage providers:
- **AWS S3**: Scalable object storage
- **Cloudinary**: Image management and transformation service

## 🎯 Admin Panel

Optional Next.js-based admin panel for:
- Content management
- User administration
- Media library management
- Analytics and reporting

## 📝 Project Structure

```
blog-cms-nestjs/
├── src/
│   ├── auth/          # Authentication module
│   ├── users/         # User management
│   ├── posts/         # Blog posts
│   ├── categories/    # Category management
│   ├── tags/          # Tag management
│   ├── comments/      # Comment system
│   ├── upload/        # File upload handling
│   └── common/        # Shared utilities and guards
├── prisma/
│   └── schema.prisma  # Database schema
└── ...
```

## 🧪 Testing

```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Test coverage
npm run test:cov
```

## 🚀 Deployment

The application can be deployed to various platforms:
- AWS (EC2, ECS, Lambda)
- Heroku
- DigitalOcean
- Vercel (for Next.js admin panel)

## 📄 License

This project is licensed under the MIT License.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📧 Contact

For questions or support, please open an issue in the repository.

---

**Note**: This project demonstrates proficiency in modern web development, API design (both REST and GraphQL), complex data modeling, and best practices in authentication and authorization.

