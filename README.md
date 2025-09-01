# NextsJs & Prisma Backend - Blog
This project is a full-stack web blog built with Next.js, created primarily as a hands-on exercise to strengthen and showcase backend development skills. The core focus was on implementing robust user authentication, database management with an ORM, and creating a secure and efficient API.

While the frontend is functional, the main purpose of this application was to build and integrate the following backend components:
- **Authentication System**: Using NextAuth.js for secure user registration, login, and session management.

- **Database ORM**: Leveraging Prisma for type-safe database access and schema management with MongoDB.

- **API Development**: Building API routes within Next.js to handle all CRUD (Create, Read, Update, Delete) operations.

## ✨ Features

  - User Authentication: Secure user sign-up and login (expandable with OAuth providers like Google, GitHub).

  - Session Management: Persistent user sessions managed by NextAuth.js.

  - Protected Routes: Certain actions (like creating a post) are restricted to authenticated users.

  - Full CRUD for Posts: Authenticated users can create, read, update, and delete their own blog posts.

  - Rich Text Editor: Uses Quill.js for a modern writing and editing experience.

  - Optimistic UI Updates: Leverages SWR for efficient client-side data fetching and a smoother user experience.

## 🛠️ Tech Stack

  This project was built using the following technologies:
  - Framework: Next.js 13.5.6
  - Authentication: NextAuth.js 4.24.5
  - ORM: Prisma
  - Database: MongoDB
  - Adapter: Prisma Adapter for NextAuth.js
  - Frontend: React 18.2.0
  - Rich Text Editor: Quill.js
  - Client-Side Data Fetching: SW
  -
## 🚀 Getting Started

  To get a local copy up and running, follow these simple steps.

  **Prerequisites**
    - Node.js (v18 or later recommended)
    - npm, yarn, or pnpm
    - A MongoDB database instance (you can get a free one from MongoDB Atlas)

  **Installation**
  
  1 - Clone the repository:
  ``` Git
        git clone https://github.com/your-username/your-repo-name.git 
        cd your-repo-name
  ```      
  
  2 - Install dependencies:
  ```Bash
    npm install
```
  
  3 - Set up environment variables:
  Create a file named .env.local in the root of the project and add the following variables. Get your database connection string from your MongoDB provider.
    
    Code snippet
      # MongoDB Connection URL from MongoDB Atlas
      DATABASE_URL="mongodb+srv://<user>:<password>@<cluster-url>/<db-name>?retryWrites=true&w=majority"
      # NextAuth.js secret - generate a random string
      # You can use `openssl rand -base64 32` in your terminal to generate one
      NEXTAUTH_SECRET=
      NEXTAUTH_URL="http://localhost:3000"
      # Optional: Add OAuth providers
      # GOOGLE_CLIENT_ID=
      # GOOGLE_CLIENT_SECRET=
                            
  4 - Push the Prisma schema to your database:
  This command will sync your Prisma schema with your MongoDB database.
  ```  Bash
  npx prisma db push
  ```
  Run the Prisma client generator:
  This is often done automatically, but it's good practice to run it manually.

 ```  Bash
  npx prisma generate
  ```
  Run the development server:
 ```  Bash
  npm run dev
  ```
  Open http://localhost:3000 with your browser to see the result.
 📄 License

  This project is distributed under the MIT License. See LICENSE for more information.
  
## 👤 Contact
  
  @FbioVictorino1
