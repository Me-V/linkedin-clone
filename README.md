# LinkedIn Clone

A full-stack LinkedIn clone built using **React**, **Next.js**, **TypeScript**, **MongoDB**, **Clerk**, and **Cloudinary**. This project replicates core LinkedIn features such as user authentication, profile management, post creation, image uploads, and a real-time feed — offering a professional networking experience.

---

## 🛠️ Tech Stack

- **Frontend**: React, Next.js, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes
- **Database**: MongoDB with Mongoose
- **Authentication**: Clerk
- **Image Upload**: Cloudinary
- **Deployment**: Vercel

---

## ✨ Features

- 🔐 Secure user authentication with Clerk
- 👤 Customizable user profiles with photo, bio, and job title
- 📝 Create, edit, and delete posts
- 🖼 Upload images to Cloudinary
- 📰 Real-time post feed
- 🔍 Optional: Search and follow users (if implemented)

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Me-V/linkedin-clone.git
cd linkedin-clone

npm install
# or
yarn install

# MongoDB
MONGODB_URI=your_mongodb_uri

# Clerk
CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
CLERK_FRONTEND_API=your_clerk_frontend_api
CLERK_JWT_KEY=your_clerk_jwt_key

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

npm run dev
# or
yarn dev


.
├── app              # Next.js app directory
├── components       # Reusable UI components
├── lib              # Utility libraries (DB, Cloudinary, Clerk helpers)
├── models           # MongoDB models using Mongoose
├── public           # Static files
├── styles           # Global styles (if used)
├── types            # TypeScript types
└── .env.local       # Environment variables (not committed)
