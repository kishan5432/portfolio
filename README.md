# 🚀 Modern Portfolio Site - MERN Monorepo

A modern, responsive portfolio website built with the MERN stack and TypeScript. Features a clean design, smooth animations, admin panel, and optimized performance.

## 🏗️ Architecture

This project uses a **monorepo structure** with shared TypeScript types for end-to-end type safety.

```
portfolio-monorepo/
├── apps/
│   ├── client/          # React + TypeScript frontend
│   └── server/          # Express + TypeScript backend
├── packages/
│   └── shared-types/    # Shared TypeScript interfaces
└── [config files]
```

## ⚡ Tech Stack

### Frontend

- **React 18** + **TypeScript** - Modern React with full type safety
- **Vite** - Lightning fast build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **shadcn/ui** - Beautiful, accessible component library
- **Framer Motion** - Smooth animations and page transitions
- **TanStack Query** - Powerful data synchronization
- **Zustand** - Lightweight state management
- **React Hook Form + Zod** - Type-safe form handling
- **Lenis** - Smooth scroll library

### Backend

- **Node.js** + **TypeScript** - Type-safe server-side JavaScript
- **Express** - Fast, minimalist web framework
- **MongoDB + Mongoose** - NoSQL database with ODM
- **Cloudinary** - Image and file management
- **JWT** - Secure authentication
- **Pino** - High-performance logging

### Development

- **PNPM Workspaces** - Efficient package management
- **ESLint + Prettier** - Code quality and formatting
- **Husky + lint-staged** - Git hooks for code quality
- **TypeScript** - Full-stack type safety

## 🎯 Features

### Core Features

- 📱 **Responsive Design** - Mobile-first approach
- 🎨 **Projects Gallery** - Filterable project showcase with modals
- 🏆 **Certificates** - Certificate gallery with lightbox and PDF support
- 📅 **Timeline** - Animated education and experience timeline
- 💼 **About & Skills** - Personal information and skill showcase
- 📬 **Contact Form** - Backend-powered contact form
- 🌙 **Dark Mode** - Global theme switching
- 🔐 **Admin Panel** - Content management system

### Performance & SEO

- ⚡ **Fast Loading** - Optimized bundle sizes and lazy loading
- 🔍 **SEO Optimized** - Meta tags, Open Graph, structured data
- 🤖 **Sitemap Generation** - Automatic sitemap for search engines
- ♿ **Accessibility** - WCAG compliant with screen reader support

### Animations

- 🎭 **Page Transitions** - Smooth navigation between pages
- 📚 **Staggered Reveals** - Content appears with staggered animations
- 🖱️ **Cursor Effects** - Interactive cursor follower and magnetic hover
- 🎯 **Parallax Hero** - Engaging hero section with parallax effects
- ⚡ **Reduced Motion** - Respects user's motion preferences

## 🚀 Quick Start

### Prerequisites

- **Node.js** >= 18.0.0
- **PNPM** >= 8.0.0
- **MongoDB** (local or Atlas)
- **Cloudinary Account** (for image hosting)

### Installation

1. **Clone the repository**

   ```bash
   git clone <your-repo-url>
   cd portfolio-monorepo
   ```

2. **Install dependencies**

   ```bash
   pnpm install
   ```

3. **Environment Setup**

   ```bash
   # Copy environment file
   cp apps/server/env.example apps/server/.env

   # Edit the .env file with your credentials
   # - MongoDB connection string
   # - Cloudinary credentials
   # - JWT secret
   # - Admin credentials
   ```

4. **Build shared types**

   ```bash
   pnpm --filter shared-types build
   ```

5. **Start development servers**

   ```bash
   pnpm dev
   ```

   This will start:
   - **Frontend**: http://localhost:3000
   - **Backend**: http://localhost:5000

## 📝 Environment Variables

### Server (.env)

```bash
# Database
MONGODB_URI=mongodb://localhost:27017/portfolio

# JWT
JWT_SECRET=your-super-secret-jwt-key-here
JWT_EXPIRES_IN=7d

# Cloudinary
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret

# Server
PORT=5000
NODE_ENV=development

# CORS
CLIENT_URL=http://localhost:3000

# Admin
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=change-this-password
```

### Client (Optional)

Create `apps/client/.env.local` for client-side environment variables:

```bash
VITE_API_URL=http://localhost:5000/api/v1
VITE_CLOUDINARY_CLOUD_NAME=your-cloud-name
VITE_CLOUDINARY_UPLOAD_PRESET=your-upload-preset
```

## 📜 Available Scripts

### Root Level

```bash
pnpm dev          # Start both client and server in development
pnpm build        # Build all packages and apps
pnpm typecheck    # Type check all packages
pnpm lint         # Lint all packages
pnpm lint:fix     # Fix linting errors
pnpm format       # Format code with Prettier
pnpm clean        # Clean all build outputs
```

### Client Specific

```bash
pnpm --filter client dev      # Start client dev server
pnpm --filter client build    # Build client for production
pnpm --filter client preview  # Preview production build
```

### Server Specific

```bash
pnpm --filter server dev      # Start server in development
pnpm --filter server build    # Build server for production
pnpm --filter server start    # Start production server
```

## 🏗️ Project Structure

### Frontend Structure

```
apps/client/src/
├── components/
│   ├── ui/              # shadcn/ui components
│   ├── layout/          # Layout components
│   ├── sections/        # Page sections
│   ├── features/        # Feature-specific components
│   └── common/          # Shared components
├── hooks/               # Custom React hooks
├── stores/              # Zustand stores
├── services/            # API services
├── utils/               # Utility functions
├── styles/              # Global styles
└── pages/               # Page components
```

### Backend Structure

```
apps/server/src/
├── controllers/         # Route controllers
├── middleware/          # Express middleware
├── models/              # Mongoose models
├── routes/              # API routes
├── services/            # Business logic
├── utils/               # Utility functions
└── config/              # Configuration files
```

## 🔄 API Endpoints

### Authentication

- `POST /api/v1/auth/login` - Admin login
- `POST /api/v1/auth/logout` - Admin logout
- `GET /api/v1/auth/me` - Get current user

### Projects

- `GET /api/v1/projects` - Get all projects
- `GET /api/v1/projects/:id` - Get single project
- `POST /api/v1/projects` - Create project (admin)
- `PUT /api/v1/projects/:id` - Update project (admin)
- `DELETE /api/v1/projects/:id` - Delete project (admin)

### Certificates

- `GET /api/v1/certificates` - Get all certificates
- `POST /api/v1/certificates` - Create certificate (admin)
- `PUT /api/v1/certificates/:id` - Update certificate (admin)
- `DELETE /api/v1/certificates/:id` - Delete certificate (admin)

### Timeline

- `GET /api/v1/timeline` - Get timeline items
- `POST /api/v1/timeline` - Create timeline item (admin)
- `PUT /api/v1/timeline/:id` - Update timeline item (admin)
- `DELETE /api/v1/timeline/:id` - Delete timeline item (admin)

### Skills

- `GET /api/v1/skills` - Get all skills
- `POST /api/v1/skills` - Create skill (admin)
- `PUT /api/v1/skills/:id` - Update skill (admin)
- `DELETE /api/v1/skills/:id` - Delete skill (admin)

### Contact

- `POST /api/v1/contact` - Send contact message
- `GET /api/v1/contact` - Get contact messages (admin)

### Upload

- `POST /api/v1/upload` - Upload file to Cloudinary (admin)

## 🚀 Deployment

### Frontend (Vercel/Netlify)

1. Build the client: `pnpm --filter client build`
2. Deploy the `apps/client/dist` directory
3. Set environment variables in deployment platform

### Backend (Railway/Render/Heroku)

1. Build the server: `pnpm --filter server build`
2. Set environment variables
3. Deploy with start command: `pnpm --filter server start`

### Database

- **Development**: Local MongoDB or MongoDB Atlas
- **Production**: MongoDB Atlas (recommended)

### Media Storage

- **Cloudinary**: Configure upload presets and folder structure

## 🔧 Customization

### Theme Customization

- Edit `apps/client/tailwind.config.js` for design tokens
- Modify `apps/client/src/styles/globals.css` for custom styles
- Update shadcn/ui components in `apps/client/src/components/ui/`

### Content Management

- Use the admin panel at `/admin` to manage content
- Or directly modify database collections for bulk updates

### Adding New Features

1. Add types to `packages/shared-types/src/`
2. Create API endpoints in `apps/server/src/routes/`
3. Build frontend components in `apps/client/src/components/`
4. Add state management if needed

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [shadcn/ui](https://ui.shadcn.com/) for the beautiful component library
- [Framer Motion](https://www.framer.com/motion/) for smooth animations
- [Tailwind CSS](https://tailwindcss.com/) for utility-first styling
- [TanStack Query](https://tanstack.com/query) for data management

---

**Built with ❤️ using modern web technologies**
