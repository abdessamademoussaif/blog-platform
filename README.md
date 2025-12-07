# Modern Blog Platform

A full-stack blog platform for creating, managing, and publishing articles online.  
It offers a clean and responsive UI, a secure backend API, SEO-friendly pages, and media upload support.

---

## Technology Stack

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-0EA5E9?style=for-the-badge&logo=tailwindcss)
![Node.js](https://img.shields.io/badge/Node.js-3C873A?style=for-the-badge&logo=node.js)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb)

---

## Description

This project consists of a **Next.js frontend** and a **Node.js + Express + MongoDB backend**.

The platform supports:
- Creating, editing, and deleting blog posts  
- SEO-friendly dynamic article pages   
- Secure and scalable backend architecture  
- Modern UI built with Tailwind CSS  

Designed for personal blogs, company news pages, or lightweight CMS solutions.

---

## Getting Started

### Dependencies

Frontend:
- Node.js 18+
- npm or pnpm

Backend:
- Node.js 18+
- MongoDB instance (local or Atlas)
---

## Installing

Clone the repository:

git clone https://github.com/abdessamademoussaif/blog-platform.git
cd blog-platform

---

## Frontend Setup

cd frontend
npm install
npm run dev

---

## Backend Setup

cd backend
npm install
npm run dev

---

## Environment Variables

Create `/backend/.env`:

PORT=5000
MONGO_URI=your_mongo_uri
JWT_SECRET=your_jwt_secret


Create `/frontend/.env.local`:

NEXT_PUBLIC_API_URL=http://localhost:5000/api

---

## Running the Project

Start Frontend:
npm run dev

Start Backend:
npm run dev

Frontend:
http://localhost:3000

Backend API:
http://localhost:5000

---

## Help

MongoDB connection issues:
- Check MONGO_URI  
- Ensure local MongoDB is running or Atlas IP whitelist is correct.

Image upload issues:
- Validate AWS credentials and bucket permissions.

CORS issues:
Add this to backend:
app.use(cors({ origin: "http://localhost:3000", credentials: true }));

---

## Author

Abdessamade Moussaif  
GitHub: https://github.com/abdessamademoussaif

---


## License

Licensed under the MIT License.

---

## Acknowledgments

- React  
- Next.js  
- TailwindCSS  
- Express  
- MongoDB  
- Mongoose  
- JWT Authentication  
