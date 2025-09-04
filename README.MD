# 📝 Blog Management System  

A **full-stack web application** for creating, managing, and publishing blogs.  
This project demonstrates complete functionality including **user authentication, blog CRUD operations, image uploads, and admin dashboard** using **Node.js, Express.js, MongoDB, and EJS**.

---

## 🚀 Features
- 🔐 **User Authentication** (Register/Login with JWT / Session)  
- ✍️ **Create, Edit, Delete Blogs**  
- 🖼️ **Upload Blog Images** (Multer + Cloud/Local storage)  
- 👤 **User Profile Management** with profile picture  
- 🛠️ **Admin Dashboard** for managing users & blogs  
- ⚡ **Error Handling** with middlewares  
- 📱 **Responsive Frontend** with EJS templates  

---

## 📂 Folder Structure
```
Blog-Project/
│── index.js                # Main entry (Express app)
│── package.json            # Dependencies & scripts
│── package-lock.json
│── .env.example            # Environment variables template
│
│── config/                 # Config files
│   └── db.js               # MongoDB connection
│
│── controllers/            # Route handlers (MVC)
│   ├── adminController.js
│   ├── authController.js
│   ├── blogController.js
│   └── userController.js
│
│── middlewares/            # Custom middlewares
│   ├── authMiddleware.js
│   ├── errorMiddleware.js
│   └── upload.js
│
│── models/                 # Mongoose models
│   ├── blogModel.js
│   └── userModel.js
│
│── routes/                 # Express route files
│   ├── adminRoutes.js
│   ├── authRoutes.js
│   ├── blogRoutes.js
│   └── userRoutes.js
│
│── public/                 # Static files
│   ├── css/
│   │   └── style.css
│   ├── images/
│   └── uploads/            # Uploaded images
│
│── views/                  # EJS Templates
│   ├── layout.ejs
│   ├── index.ejs
│   ├── blogs/
│   │   ├── create.ejs
│   │   ├── edit.ejs
│   │   └── list.ejs
│   └── auth/
│       ├── login.ejs
│       └── register.ejs
```

---

## 🛠️ Tech Stack
- **Backend:** Node.js, Express.js  
- **Database:** MongoDB + Mongoose  
- **Authentication:** Session / JWT  
- **Templating Engine:** EJS  
- **File Uploads:** Multer  
- **Frontend:** HTML, CSS, EJS  

---

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/Blog-Project.git
   cd Blog-Project
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Environment Variables**  
   Create a `.env` file in the root (based on `.env.example`):
   ```env
   PORT=8080
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_secret_key
   SESSION_SECRET=your_session_secret
   ```

4. **Run the application**
   ```bash
   npm start
   ```
   or (for dev mode)
   ```bash
   npm run dev
   ```

5. **Open in Browser**  
   👉 [http://localhost:8080](http://localhost:8080)

---

## 📌 API Endpoints

### Authentication
| Method | Endpoint         | Description        |
|--------|-----------------|--------------------|
| POST   | `/auth/register` | Register new user |
| POST   | `/auth/login`    | Login user        |
| GET    | `/auth/logout`   | Logout user       |

### Blogs
| Method | Endpoint       | Description           |
|--------|---------------|-----------------------|
| GET    | `/blogs`      | Get all blogs         |
| GET    | `/blogs/:id`  | Get single blog       |
| POST   | `/blogs`      | Create new blog       |
| PUT    | `/blogs/:id`  | Update existing blog  |
| DELETE | `/blogs/:id`  | Delete a blog         |

---

## 👨‍💻 Admin Panel
- Manage all blogs (edit/delete)  
- Manage user accounts  
- Approve/reject content  
- Restricted to admin role  

---

## 🤝 Contribution
Contributions are always welcome!  
1. Fork this repository  
2. Create a feature branch (`git checkout -b feature/YourFeature`)  
3. Commit changes (`git commit -m "Added feature"`)  
4. Push to branch (`git push origin feature/YourFeature`)  
5. Create Pull Request  

---

## 📄 License
Distributed under the MIT License. See `LICENSE` for more info.  

