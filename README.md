# FUTURE_FS_01 - Modern Portfolio Website

A sleek and responsive portfolio website built with Next.js and TypeScript, featuring a modern UI with dark mode support.
## Overview

A modern, fully-responsive portfolio website showcasing projects, skills, experience, and contact information. Built with Next.js 14+, React, TypeScript, and Tailwind CSS for a fast, accessible, and beautiful user experience.

## Features

- 🎨 **Modern Design** - Clean and professional UI with smooth animations
- 🌙 **Dark Mode Support** - Theme switcher for light and dark modes
- 📱 **Fully Responsive** - Optimized for mobile, tablet, and desktop
- ⚡ **Fast Performance** - Built with Next.js for optimal performance
- 🎯 **SEO Optimized** - Proper meta tags and semantic HTML
- 📧 **Contact Form** - Functional contact section for inquiries
- 🔧 **Type Safe** - Built with TypeScript for better development experience

## Tech Stack

- **Framework**: Next.js 14+
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **UI Components**: Custom React Components
- **Deployment**: Vercel

## Project Structure

```
├── app/
│   ├── layout.tsx          # Root layout component
│   ├── page.tsx            # Home page
│   └── globals.css         # Global styles
├── components/
│   ├── hero.tsx            # Hero section
│   ├── about.tsx           # About section
│   ├── experience.tsx       # Experience section
│   ├── projects.tsx        # Projects showcase
│   ├── skills.tsx          # Skills section
│   ├── contact.tsx         # Contact section
│   ├── navigation.tsx      # Navigation bar
│   ├── footer.tsx          # Footer
│   ├── theme-provider.tsx  # Theme context
│   └── ui/                 # Reusable UI components
├── lib/
│   └── utils.ts            # Utility functions
├── public/                 # Static assets
└── styles/                 # Additional stylesheets
```

## Getting Started

### Prerequisites

- Node.js 18+ 
- pnpm or npm

### Installation

```bash
# Clone the repository
git clone https://github.com/TejasSharma356/FUTURE_FS_01.git
cd FUTURE_FS_01

# Install dependencies
pnpm install
# or
npm install
```

### Development

```bash
# Start the development server
pnpm dev
# or
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

### Build for Production

```bash
# Build the project
pnpm build

# Start the production server
pnpm start
```

## Sections

- **Hero**: Eye-catching introduction with call-to-action
- **About**: Personal introduction and background
- **Experience**: Professional work history and achievements
- **Projects**: Showcase of notable projects with links
- **Skills**: Technical skills and competencies
- **Contact**: Contact form for inquiries

## Customization

Edit the component files in the `components/` directory to customize content, colors, and layout. Update metadata in `app/layout.tsx` for SEO.

## Deployment

The site is ready to deploy on Vercel or any Node.js hosting platform:

```bash
# Deploy to Vercel
npm i -g vercel
vercel
```

## Contributing

Contributions are welcome! Feel free to fork the repository and submit a pull request.

## License

This project is open source and available under the MIT License.

## Author

**Tejas Sharma**
- GitHub: [@TejasSharma356](https://github.com/TejasSharma356)
- Portfolio: [FUTURE_FS_01](https://github.com/TejasSharma356/FUTURE_FS_01)
