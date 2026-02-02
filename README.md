# Day 1 - Strapi Setup and Exploration

## Task Overview
Clone the Strapi repository, run it locally, explore the project structure, start the Admin Panel, and create a sample content type.

## Prerequisites
- Node.js >= 20.x
- Yarn 4.5.0 (installed via corepack)
- Git

## Step-by-Step Guide

### 1. Clone the Strapi Repository

```bash
git clone https://github.com/strapi/strapi.git
cd strapi
```

### 2. Install Yarn (if not already installed)

```bash
corepack enable
corepack prepare yarn@4.5.0 --activate
```

Verify installation:
```bash
yarn --version
# Output: 4.5.0
```

### 3. Install Dependencies

```bash
yarn install
```

This installs all dependencies for the Strapi monorepo (may take a few minutes).

### 4. Build All Packages

```bash
yarn setup
```

This command:
- Cleans all existing build artifacts
- Builds all 36 packages in the monorepo
- Generates TypeScript types

### 5. Start the Development Server

Navigate to the example project and start Strapi:

```bash
cd examples/getstarted
yarn develop
```

Strapi will start and display:
```
Project information
┌────────────────────┬──────────────────────────────────────────────────┐
│ Time               │ Mon Feb 02 2026                                  │
│ Environment        │ development                                      │
│ Version            │ 5.34.0 (node v20.19.6)                           │
│ Edition            │ Community                                        │
│ Database           │ sqlite                                           │
└────────────────────┴──────────────────────────────────────────────────┘

Admin Panel: http://localhost:1337/admin
```

### 6. Access the Admin Panel

1. Open http://localhost:1337/admin in your browser
2. Create your first administrator account:
   - First name
   - Last name
   - Email
   - Password
3. Click "Let's start"

### 7. Create a Sample Content Type

1. Navigate to **Content-Type Builder** (wrench icon in sidebar)
2. Click **"+"** next to "COLLECTION TYPES"
3. Select **"Create new collection type"**
4. Enter display name: `Blog`
5. Click **Continue**
6. Add the following fields:
   - **title** (Text) - Short text
   - **body** (Rich text - Blocks)
   - **featuredImage** (Media - Single media)
   - **publishedDate** (Date)
7. Click **Save**
8. Wait for Strapi to restart

### 8. Add Sample Content

1. Go to **Content Manager** (home icon)
2. Click on **Blog** in the sidebar
3. Click **"Create new entry"**
4. Fill in the fields:
   - Title: "Demo Blog"
   - Body: Add some content
   - Featured Image: Upload an image
   - Published Date: Select today's date
5. Click **Publish**

## Project Folder Structure

```
strapi/
├── packages/                 # Core Strapi packages (monorepo)
│   ├── core/                # Core modules
│   │   ├── admin/           # Admin panel UI (React)
│   │   ├── content-manager/ # Content management functionality
│   │   ├── content-type-builder/ # Content type builder plugin
│   │   ├── database/        # Database abstraction layer
│   │   ├── strapi/          # Main Strapi package
│   │   ├── upload/          # File upload handling
│   │   └── ...
│   ├── plugins/             # Official plugins
│   │   ├── graphql/         # GraphQL API support
│   │   ├── i18n/            # Internationalization
│   │   ├── users-permissions/ # User authentication
│   │   └── ...
│   ├── providers/           # Database/upload providers
│   │   ├── upload-aws-s3/
│   │   ├── upload-cloudinary/
│   │   └── ...
│   ├── cli/                 # CLI tools
│   ├── generators/          # Code generators
│   └── utils/               # Shared utilities
├── examples/                # Example Strapi projects
│   ├── getstarted/          # Starter template (used in this setup)
│   ├── kitchensink/         # Full-featured example
│   └── ...
├── tests/                   # Test suites
├── docs/                    # Documentation
└── scripts/                 # Build/release scripts
```

## Key Files in examples/getstarted

```
examples/getstarted/
├── config/
│   ├── admin.js             # Admin panel configuration
│   ├── api.js               # API configuration
│   ├── database.js          # Database configuration (SQLite by default)
│   ├── middlewares.js       # Middleware configuration
│   ├── plugins.js           # Plugin configuration
│   └── server.js            # Server configuration
├── src/
│   ├── api/                 # Custom API endpoints
│   ├── admin/               # Admin customizations
│   └── index.js             # Application entry point
├── public/                  # Static files
├── package.json
└── .env.example             # Environment variables template
```

## Environment Details

- **Strapi Version**: 5.34.0
- **Node.js Version**: v20.19.6
- **Database**: SQLite (development)
- **Package Manager**: Yarn 4.5.0

## Sample Content Type Created

**Blog** (Collection Type)
| Field | Type | Description |
|-------|------|-------------|
| title | Text | Blog post title |
| body | Rich Text (Blocks) | Blog post content |
| featuredImage | Media | Featured image |
| publishedDate | Date | Publication date |

## Useful Commands

```bash
# Start development server
yarn develop

# Build for production
yarn build

# Start production server
yarn start

# Run linting
yarn lint
```

## Resources

- [Strapi Documentation](https://docs.strapi.io/)
- [Strapi GitHub Repository](https://github.com/strapi/strapi)
- [Strapi Community](https://strapi.io/community)

## Loom Video

[Add your Loom video link here]

## Pull Request

[Add your PR link here]
