# Site Calendar - Booking System

> Next.js consultation booking platform with calendar integration and admin management

[![Next.js](https://img.shields.io/badge/Next.js-15.1.4-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.0.0-blue?logo=react)](https://reactjs.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Development](#development)
- [Deployment](#deployment)
- [API Documentation](#api-documentation)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [Roadmap](#roadmap)
- [License](#license)

## 🎯 Overview

Site Calendar is a modern, full-stack booking system built with Next.js for scheduling consultation appointments. It provides an intuitive interface for clients to book time slots and a comprehensive admin panel for managing bookings.

**Live Demo**: Coming soon (see [DEPLOYMENT.md](DEPLOYMENT.md))

**Repository**: https://github.com/aztres/site_calendar

## ✨ Features

### Client Features
- 📅 **Interactive Calendar** - Browse available time slots by date
- 🕐 **Time Slot Selection** - Choose from available consultation times
- 📝 **Booking Form** - Enter contact details and booking preferences
- ✅ **Confirmation Page** - Immediate booking confirmation with details
- 📱 **Responsive Design** - Works seamlessly on desktop and mobile

### Admin Features  
- 👀 **Booking Management** - View all bookings in one dashboard
- 🔍 **Search & Filter** - Find specific bookings quickly
- ✏️ **Edit Bookings** - Modify booking details and times
- 🗑️ **Delete Bookings** - Remove cancelled appointments
- 📊 **Overview Statistics** - Track booking metrics

### Technical Features
- ⚡ **Server-Side Rendering** - Fast page loads with Next.js SSR
- 🎨 **Modern UI** - Clean interface with Tailwind CSS
- 🔌 **RESTful API** - JSON-based API routes
- 💾 **Data Persistence** - Booking data storage (ready for database integration)
- 🚀 **Production Ready** - Optimized build for deployment

## 📁 Project Structure

```
site_calendar/
├── pages/
│   ├── index.js                 # Home page with calendar
│   ├── book.js                  # Booking form page
│   ├── booking-confirmation.js  # Confirmation page
│   ├── admin.js                 # Admin dashboard
│   └── api/
│       ├── bookings.js          # GET/POST bookings endpoint
│       └── bookings/[id].js     # PUT/DELETE single booking endpoint
├── public/                       # Static assets
├── styles/
│   └── globals.css              # Global styles with Tailwind
├── .gitignore                   # Git ignore rules
├── DEPLOYMENT.md                # Deployment guide
├── README.md                    # This file
├── eslint.config.mjs            # ESLint configuration
├── jsconfig.json                # JavaScript configuration
├── next.config.mjs              # Next.js configuration
├── package.json                 # Dependencies and scripts
├── package-lock.json            # Locked dependency versions
└── postcss.config.mjs           # PostCSS configuration
```

## 🛠️ Tech Stack

### Core
- **Framework**: [Next.js 15.1.4](https://nextjs.org/) - React framework with SSR
- **React**: [React 19.0.0](https://reactjs.org/) - UI library
- **Language**: JavaScript (ES6+)

### Styling
- **CSS Framework**: [Tailwind CSS 3.4.17](https://tailwindcss.com/)
- **PostCSS**: For CSS processing

### Development
- **Package Manager**: npm
- **Linting**: ESLint
- **Version Control**: Git

### Deployment (Recommended)
- **Hosting**: [Vercel](https://vercel.com/) - Zero-config deployment
- **Alternative**: Netlify, Railway, or other Node.js hosts

## 🚀 Getting Started

### Prerequisites

- **Node.js**: Version 18.x or higher
- **npm**: Version 9.x or higher (comes with Node.js)
- **Git**: For version control

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/aztres/site_calendar.git
cd site_calendar
```

2. **Install dependencies**

```bash
npm install
```

3. **Run the development server**

```bash
npm run dev
```

4. **Open your browser**

Navigate to [http://localhost:3000](http://localhost:3000)

### Quick Start Commands

```bash
# Development server with hot reload
npm run dev

# Production build
npm run build

# Start production server
npm start

# Run linter
npm run lint
```

## 💻 Development

### Development Server

The development server runs on `http://localhost:3000` with:
- **Hot Module Replacement** - Changes reflect instantly
- **Error Overlay** - See errors directly in browser
- **Fast Refresh** - Preserve component state during edits

### File Organization

#### Pages (`/pages`)
- `index.js` - Landing page with calendar widget
- `book.js` - Booking form with validation
- `booking-confirmation.js` - Success page after booking
- `admin.js` - Admin dashboard for managing bookings

#### API Routes (`/pages/api`)
- `bookings.js` - Handle GET (list) and POST (create) operations
- `bookings/[id].js` - Handle PUT (update) and DELETE operations

#### Styles (`/styles`)
- `globals.css` - Global styles with Tailwind directives

### Adding New Features

1. **New Page**: Create file in `/pages` directory
2. **New API Route**: Create file in `/pages/api` directory
3. **Styling**: Use Tailwind classes or add to `globals.css`
4. **Components**: Create reusable components in `/components` (to be added)

## 🌐 Deployment

For detailed deployment instructions, see [DEPLOYMENT.md](DEPLOYMENT.md)

### Quick Deploy to Vercel

1. Push your code to GitHub (already done!)
2. Visit [vercel.com](https://vercel.com)
3. Click "Import Project"
4. Select your `site_calendar` repository
5. Click "Deploy"

**Deployment time**: ~1-2 minutes

**Result**: Your app will be live at `https://site-calendar.vercel.app`

## 📚 API Documentation

### Bookings API

#### GET `/api/bookings`

Retrieve all bookings.

**Response**:
```json
[
  {
    "id": "1",
    "name": "John Doe",
    "email": "john@example.com",
    "date": "2026-01-15",
    "time": "14:00",
    "service": "Consultation"
  }
]
```

#### POST `/api/bookings`

Create a new booking.

**Request Body**:
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "date": "2026-01-15",
  "time": "14:00",
  "service": "Consultation"
}
```

**Response**:
```json
{
  "id": "1",
  "name": "John Doe",
  "email": "john@example.com",
  "date": "2026-01-15",
  "time": "14:00",
  "service": "Consultation"
}
```

#### PUT `/api/bookings/[id]`

Update an existing booking.

**Request Body**: Same as POST

#### DELETE `/api/bookings/[id]`

Delete a booking.

**Response**:
```json
{
  "message": "Booking deleted"
}
```

## ⚙️ Configuration

### Environment Variables

Create a `.env.local` file for environment-specific settings:

```bash
# Database (when integrated)
DATABASE_URL=your_database_url

# Email Service (when integrated)
SMTP_HOST=smtp.example.com
SMTP_USER=your_email
SMTP_PASS=your_password

# API Keys (when needed)
NEXT_PUBLIC_API_KEY=your_api_key
```

### Tailwind Configuration

Customize theme in `tailwind.config.js` (to be created).

### Next.js Configuration

Modify `next.config.mjs` for:
- Custom headers
- Redirects
- Environment variables
- Image optimization

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit your changes**: `git commit -m 'Add amazing feature'`
4. **Push to branch**: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

### Development Guidelines

- Write clean, readable code
- Follow existing code style
- Test changes locally before committing
- Update documentation as needed
- Add comments for complex logic

## 🗺️ Roadmap

### Phase 1 - Foundation ✅
- [x] Basic booking form
- [x] Calendar integration
- [x] Admin dashboard
- [x] API routes
- [x] Responsive design

### Phase 2 - Enhancement (In Progress)
- [ ] Database integration (PostgreSQL/MongoDB)
- [ ] User authentication
- [ ] Email notifications
- [ ] Calendar sync (Google Calendar, Outlook)
- [ ] Payment integration (Stripe)

### Phase 3 - Advanced Features (Planned)
- [ ] Multi-user support
- [ ] Custom booking rules
- [ ] Analytics dashboard
- [ ] Mobile app (React Native)
- [ ] Webhook integrations
- [ ] Automated reminders (SMS/Email)

### Phase 4 - Enterprise (Future)
- [ ] Team management
- [ ] Multi-location support
- [ ] Advanced reporting
- [ ] White-label options
- [ ] API for third-party integrations

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**aztres**
- GitHub: [@aztres](https://github.com/aztres)
- Repository: [site_calendar](https://github.com/aztres/site_calendar)

## 🙏 Acknowledgments

- Built with [Next.js](https://nextjs.org/)
- Styled with [Tailwind CSS](https://tailwindcss.com/)
- Created using [Create Next App](https://nextjs.org/docs/pages/api-reference/create-next-app)

## 📞 Support

For questions or support:
- Open an [Issue](https://github.com/aztres/site_calendar/issues)
- Check [Discussions](https://github.com/aztres/site_calendar/discussions)

---

**Project Status**: Active Development 🚀

**Last Updated**: January 3, 2026
