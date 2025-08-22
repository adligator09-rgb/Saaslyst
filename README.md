# Saaslyst - SaaS Directory Platform

A fast, SEO-friendly directory of SaaS, web apps, and AI tools built with Next.js 14, Prisma, and TypeScript.

## 🚀 Features

### Public Features
- **Browse & Search**: Advanced search and filtering by categories, pricing, popularity
- **Tool Discovery**: Curated collections (trending, new, free, deals)
- **SEO Optimized**: Dynamic metadata, JSON-LD, sitemaps, and OG images
- **Responsive Design**: Mobile-first design with Apple-level aesthetics
- **Performance**: Edge-ready routes with ISR and route segment caching

### Admin Features
- **Dashboard**: Analytics overview with key metrics
- **CRUD Operations**: Full tool, category, and tag management
- **Submission Management**: Review and approve user submissions
- **CSV Import**: Bulk tool import with mapping interface
- **Click Analytics**: Privacy-friendly click tracking and analytics
- **User Management**: Admin authentication and access control

### Technical Features
- **Modern Stack**: Next.js 14, TypeScript, Prisma, Tailwind CSS
- **Authentication**: NextAuth with email/password + optional Google OAuth
- **Database**: SQLite for development, PostgreSQL-ready for production
- **Validation**: Zod schemas for type-safe data validation
- **UI Components**: shadcn/ui with custom styling
- **Image Handling**: Cloudinary integration for uploads
- **Rate Limiting**: Built-in rate limiting for API routes

## 🛠️ Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Database**: Prisma ORM with SQLite (dev) / PostgreSQL (prod)
- **Styling**: Tailwind CSS + shadcn/ui
- **Authentication**: NextAuth.js
- **Validation**: Zod
- **Forms**: React Hook Form
- **Icons**: Lucide React
- **Deployment**: Vercel (recommended)

## 📦 Installation

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Quick Start

1. **Clone and install**
   ```bash
   git clone <repository-url>
   cd saaslyst
   npm install
   ```

2. **Set up database**
   ```bash
   # Push database schema
   npm run db:push
   
   # Seed with sample data
   npm run db:seed
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Access the application**
   - Frontend: http://localhost:3000
   - Admin: http://localhost:3000/admin
   - Database Studio: `npm run db:studio`

### Default Admin Credentials
- Email: `admin@saaslyst.com`
- Password: `admin123`

## 🔧 Configuration

### Environment Variables

Copy `.env.local` and configure:

```bash
# Required
DATABASE_URL="file:./dev.db"
NEXTAUTH_SECRET="your-secret-key"
NEXTAUTH_URL="http://localhost:3000"

# Optional - Google OAuth
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"

# Optional - Cloudinary
CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-api-key"
CLOUDINARY_API_SECRET="your-api-secret"

# Optional - Redis for rate limiting
REDIS_URL="your-redis-url"
```

### Database Setup

#### For Development (SQLite)
```bash
npm run db:push
npm run db:seed
```

#### For Production (PostgreSQL/Neon)
```bash
# Update DATABASE_URL in .env.local to your PostgreSQL connection string
DATABASE_URL="postgresql://user:password@host:5432/saaslyst?sslmode=require"

npm run db:push
npm run db:seed
```

## 🚀 Deployment

### Vercel (Recommended)

1. **Connect to Vercel**
   ```bash
   npm i -g vercel
   vercel
   ```

2. **Set environment variables in Vercel dashboard**
   - `DATABASE_URL` (Neon PostgreSQL recommended)
   - `NEXTAUTH_SECRET`
   - `NEXTAUTH_URL`
   - Other optional variables

3. **Deploy**
   ```bash
   vercel --prod
   ```

### Database Migration for Production
```bash
# After deployment, run migrations
npx prisma db push
npx prisma db seed
```

## 📖 API Documentation

### Public API Routes

#### GET `/api/tools`
Search and filter tools
```typescript
// Query parameters
{
  query?: string;      // Search query
  category?: string;   // Category slug
  pricing?: string;    // free | freemium | paid | deal
  sort?: string;       // trending | newest | clicks
  limit?: number;      // Results per page (default: 50)
  page?: number;       // Page number (default: 1)
}
```

#### GET `/api/categories`
List all categories with tool counts

#### POST `/api/submit`
Submit a tool for review
```typescript
{
  toolName: string;
  contactEmail: string;
  websiteUrl: string;
  logoUrl?: string;
  pricing: 'free' | 'freemium' | 'paid' | 'deal';
  categories: string; // Comma-separated
  message?: string;
}
```

### Tracked Redirects
- `/go/[slug]` - Redirects to tool URL with click tracking

## 🏗️ Project Structure

```
├── app/                    # Next.js App Router
│   ├── admin/             # Admin dashboard
│   ├── api/               # API routes
│   ├── auth/              # Authentication pages
│   └── [pages]/           # Public pages
├── components/            # React components
│   ├── ui/                # shadcn/ui components
│   └── [custom]/          # Custom components
├── lib/                   # Utilities and configurations
│   ├── auth.ts            # NextAuth configuration
│   ├── prisma.ts          # Database client
│   └── validations/       # Zod schemas
├── prisma/
│   └── schema.prisma      # Database schema
└── types/                 # TypeScript definitions
```

## 🎨 Customization

### Branding
- Update colors in `tailwind.config.ts`
- Replace logo in `components/header.tsx`
- Modify site metadata in `app/layout.tsx`

### Categories & Tags
- Add new categories in the seed file or admin panel
- Categories support hierarchical structure
- Tags are flexible labels for tools

### Pricing Models
- Free: Completely free tools
- Freemium: Free with paid upgrades
- Paid: Premium tools only
- Deal: Special offers and discounts

## 🔒 Security

- **Rate Limiting**: Built-in API rate limiting
- **Input Validation**: Zod schemas for all inputs
- **Authentication**: Secure session management
- **Privacy**: Hashed IP/UA tracking only
- **CSRF Protection**: NextAuth CSRF protection

## 📈 Analytics & SEO

### Built-in Analytics
- Click tracking for all tool visits
- Submission statistics
- Popular tools and categories
- Privacy-friendly (no personal data)

### SEO Features
- Dynamic metadata generation
- JSON-LD structured data
- Sitemap.xml generation
- robots.txt configuration
- Canonical URLs
- Open Graph images

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

- **Documentation**: Check this README and inline code comments
- **Issues**: Report bugs and feature requests via GitHub issues
- **Community**: Join discussions in GitHub Discussions

## 🚀 Roadmap

- [ ] Advanced search with Elasticsearch
- [ ] Multi-language support
- [ ] Tool comparison features
- [ ] User reviews and ratings
- [ ] API rate limiting tiers
- [ ] Advanced analytics dashboard
- [ ] Email notifications for submissions
- [ ] Tool update notifications
- [ ] Webhook integrations

---

Built with ❤️ using Next.js, TypeScript, and modern web technologies.