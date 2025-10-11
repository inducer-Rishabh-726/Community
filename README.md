# Community - Full Stack Next.js 13 Application

A full-stack social media application inspired by Meta's Threads, built with Next.js 13 and modern web technologies.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

- **User Authentication** - Secure sign-up and login with Clerk
- **Create Threads** - Share your thoughts and start conversations
- **Comment System** - Engage with other users through nested comments
- **Community Creation** - Build and manage your own communities
- **User Profiles** - Customizable user profiles with activity tracking
- **Search Functionality** - Find users and communities easily
- **Activity Notifications** - Stay updated with real-time activity feeds
- **Responsive Design** - Seamless experience across all devices
- **Server-Side Rendering** - Optimized performance with Next.js 13 App Router

## 🛠️ Tech Stack

- **Framework:** Next.js 13 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Database:** MongoDB
- **ODM:** Mongoose
- **Authentication:** Clerk
- **Form Handling:** React Hook Form
- **Validation:** Zod
- **File Uploads:** UploadThing
- **UI Components:** Shadcn UI

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:
- Node.js (v18 or higher)
- npm or yarn
- MongoDB (local or MongoDB Atlas account)
- Git

### Installation

1. Clone the repository:
```bash
git clone https://github.com/adrianhajdin/threads.git
cd threads
```

2. Install dependencies:
```bash
npm install
# or
yarn install
```

3. Set up environment variables (see [Environment Variables](#environment-variables))

4. Run the development server:
```bash
npm run dev
# or
yarn dev
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser

## 🔐 Environment Variables

Create a `.env.local` file in the root directory and add the following variables:

```env
# MongoDB
MONGODB_URL=your_mongodb_connection_string

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

# Clerk Redirect URLs
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding

# UploadThing (for file uploads)
UPLOADTHING_SECRET=your_uploadthing_secret
UPLOADTHING_APP_ID=your_uploadthing_app_id
```

### Getting API Keys

- **MongoDB:** Sign up at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- **Clerk:** Create an account at [Clerk.com](https://clerk.com)
- **UploadThing:** Register at [UploadThing.com](https://uploadthing.com)

## 📁 Project Structure

```
threads/
├── app/
│   ├── (auth)/          # Authentication pages
│   ├── (root)/          # Main application pages
│   ├── api/             # API routes
│   └── layout.tsx       # Root layout
├── components/
│   ├── cards/           # Reusable card components
│   ├── forms/           # Form components
│   ├── shared/          # Shared UI components
│   └── ui/              # Base UI components
├── lib/
│   ├── actions/         # Server actions
│   ├── models/          # Mongoose models
│   ├── utils.ts         # Utility functions
│   └── validations/     # Zod validation schemas
├── public/              # Static assets
├── constants/           # Application constants
└── middleware.ts        # Clerk middleware
```

## 💡 Usage

### Creating a Thread

1. Navigate to the home page
2. Click on "Create Thread"
3. Write your content and optionally add images
4. Click "Post Thread" to publish

### Joining Communities

1. Go to the Communities page
2. Browse available communities
3. Click "Join" on communities you're interested in
4. Start engaging with community threads

### Managing Your Profile

1. Click on your profile icon
2. Navigate to "Edit Profile"
3. Update your bio, profile picture, and other details
4. Save changes




