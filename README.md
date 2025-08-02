# 🔐 AuthMate - Next.js Authentication Template

A complete, modern authentication template for React applications built with Next.js, TypeScript, and Tailwind CSS. AuthMate provides everything you need to implement secure authentication in your Next.js application with beautiful, responsive UI components.

![Next.js](https://img.shields.io/badge/Next.js-15.0-black?style=flat-square&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=flat-square&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=flat-square&logo=tailwind-css)
![React](https://img.shields.io/badge/React-18.0-61DAFB?style=flat-square&logo=react)

## ✨ Features

### 🎨 **Modern UI/UX**
- Beautiful, responsive design with Tailwind CSS
- Dark mode support throughout the application
- Gradient backgrounds and modern card layouts
- Smooth animations and hover effects
- Mobile-first responsive design

### 🔐 **Authentication Components**
- **Login Form** - Secure login with email/password validation
- **Signup Form** - Comprehensive registration with password strength indicator
- **Profile Management** - Complete user profile with edit capabilities
- **Form Validation** - Real-time validation with user-friendly error messages

### 🛡️ **Security Features**
- Strong password requirements
- Password visibility toggles
- Email format validation
- Password confirmation matching
- Terms and conditions agreement
- Remember me functionality

### 📱 **User Experience**
- Loading states for all async operations
- Clear error messaging
- Intuitive navigation between forms
- Profile picture upload capability
- Session management interface

## 🚀 Getting Started

### Prerequisites
- Node.js 18.0 or later
- npm, yarn, pnpm, or bun

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd nextjs-template-ts
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   # or
   bun install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   # or
   bun dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

## 📁 Project Structure

```
src/
├── app/                    # Next.js app directory
│   ├── login/             # Login page route
│   ├── signup/            # Signup page route
│   ├── profile/           # Profile page route (add if needed)
│   ├── layout.tsx         # Root layout
│   ├── page.tsx           # Homepage
│   └── globals.css        # Global styles
├── components/            # Reusable components
│   ├── login.tsx          # Login form component
│   ├── signup.tsx         # Signup form component
│   └── profile.tsx        # Profile management component
└── public/               # Static assets
```

## 🎯 Components Overview

### Homepage (`/`)
- Hero section with gradient branding
- Feature showcase with icons
- Call-to-action buttons for login/signup
- Quick start guide
- Documentation link

### Login Component (`/login`)
- Email and password fields with validation
- Password visibility toggle
- Remember me checkbox
- Forgot password link
- Loading states and error handling
- Link to signup page

### Signup Component (`/signup`)
- First name and last name fields
- Email validation
- Strong password requirements with strength indicator
- Password confirmation
- Terms and conditions agreement
- Real-time form validation
- Link to login page

### Profile Component
- User avatar with upload capability
- Editable profile information
- Three-tab interface (Profile, Security, Preferences)
- Email and phone verification status
- Security settings (password change, 2FA, active sessions)
- Notification and privacy preferences
- Language and timezone settings

## 🔧 Customization

### Styling
The template uses Tailwind CSS for styling. You can customize:
- Colors in the gradient backgrounds
- Component spacing and sizing
- Dark mode color schemes
- Animation timings

### Validation Rules
Customize form validation in each component:
- Password strength requirements
- Email format validation
- Field length requirements
- Custom error messages

### Branding
Update branding elements:
- Logo and favicon in `/public`
- Color schemes in Tailwind config
- Typography and fonts
- Gradient color combinations

## 🔗 Integration

### Backend API
The components are designed to work with any backend API. Update the form submission handlers in:
- `components/login.tsx` - `handleSubmit` function
- `components/signup.tsx` - `handleSubmit` function
- `components/profile.tsx` - `handleSave` function

### Authentication State Management
Consider integrating with:
- NextAuth.js for authentication
- Zustand or Redux for state management
- React Query for API calls
- JWT for token management

## 🎨 Design System

### Colors
- Primary: Blue gradient (`from-blue-600 to-purple-600`)
- Success: Green (`green-600`)
- Warning: Yellow (`yellow-600`)
- Error: Red (`red-600`)
- Neutral: Gray scales for text and backgrounds

### Typography
- Headings: Bold, gradient text for hero elements
- Body: Clean, readable sans-serif
- Code: Monospace for technical elements

### Components
- Cards: Rounded corners with subtle shadows
- Forms: Clean inputs with focus states
- Buttons: Gradient backgrounds with hover effects
- Icons: SVG icons for scalability

## 📚 Resources

### Documentation
- [Next.js Documentation](https://nextjs.org/docs) - Learn about Next.js features
- [Tailwind CSS Docs](https://tailwindcss.com/docs) - Utility-first CSS framework
- [TypeScript Handbook](https://www.typescriptlang.org/docs) - Static type checking

### Learning
- [Next.js Learn](https://nextjs.org/learn) - Interactive Next.js tutorial
- [React Documentation](https://react.dev) - React concepts and patterns
- [Tailwind CSS Playground](https://play.tailwindcss.com) - Try Tailwind online

## 🚀 Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to [Vercel](https://vercel.com)
3. Deploy with zero configuration

### Other Platforms
- **Netlify**: Drag and drop build folder
- **Railway**: Connect GitHub repository
- **AWS Amplify**: Configure build settings
- **DigitalOcean App Platform**: Deploy from GitHub

### Build for Production
```bash
npm run build
npm start
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 💫 Acknowledgments

- [Next.js](https://nextjs.org) - The React framework for production
- [Tailwind CSS](https://tailwindcss.com) - Utility-first CSS framework
- [Heroicons](https://heroicons.com) - Beautiful hand-crafted SVG icons
- [Vercel](https://vercel.com) - Platform for deploying Next.js applications

---

**Built with ❤️ for the developer community**
