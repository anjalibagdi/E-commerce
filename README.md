# ⚡ ShopVault — MERN E-Commerce Product Listing System

A full-stack e-commerce product listing system built with the MERN stack, Redux Toolkit, JWT authentication, and server-side filtering.

## 📸 Features

- ✅ JWT-based authentication with role-based access (admin/user)
- ✅ Full product CRUD for admins
- ✅ Responsive product grid with cards
- ✅ Server-side filtering: Category, Brand, Price Range, Rating, In Stock
- ✅ Full-text search with debounce
- ✅ Sorting: Newest, Price Low-High, Price High-Low, Top Rated
- ✅ Pagination with total count
- ✅ MongoDB indexes for performance
- ✅ Redux Toolkit state management
- ✅ Input validation & error handling

---

## 🏗 Folder Structure

```
ecommerce/
├── backend/
│   ├── config/         # MongoDB connection
│   ├── controllers/    # Route handlers
│   ├── middleware/     # Auth + error handling
│   ├── models/         # Mongoose schemas
│   ├── routes/         # Express routers
│   ├── utils/          # DB seeder
│   └── server.js
└── frontend/
    └── src/
        ├── app/            # Redux store
        ├── components/     # Reusable UI components
        ├── features/       # Redux slices (auth, products)
        ├── pages/          # Page components
        └── utils/          # Axios instance
```

---
`
## 🚀 Setup Instructions

### Prerequisites
- Node.js v18+
- MongoDB (local or Atlas)
- npm or yarn

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd ecommerce
```

### 2. Backend Setup
```bash
cd backend
npm install

cp .env.example .env

npm run seed

npm run dev   
npm start       
```

The backend runs on **http://localhost:5000**

### 3. Frontend Setup
```bash
cd frontend
npm install

# Start the development server
npm start
```

The frontend runs on **http://localhost:3000**

### 4. Environment Variables

Create `backend/.env`:
```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/ecommerce
JWT_SECRET=your_super_secret_key_here
JWT_EXPIRE=30d
NODE_ENV=development
CLIENT_URL=http://localhost:3000
```

---


```javascript
{
  name:        String  (required, max 200 chars)
  description: String  (required, max 2000 chars)
  price:       Number  (required, min 0)
  category:    String  (required, indexed)
  brand:       String  (required, indexed)
  stock:       Number  (required, min 0, indexed)
  rating:      Number  (0-5, indexed)
  numReviews:  Number
  images:      [String]
  createdBy:   ObjectId (ref: User)
  createdAt:   Date    (auto, indexed)
}
```

### MongoDB Indexes
```javascript
{ name: 'text', description: 'text' }  // Full-text search
{ category: 1 }
{ brand: 1 }
{ price: 1 }
{ rating: -1 }
{ createdAt: -1 }
{ stock: 1 }
```

---

## 🔌 API Endpoints

### Auth
| Method | Endpoint             | Access  | Description        |
|--------|---------------------|---------|-------------------|
| POST   | /api/auth/register  | Public  | Register new user  |
| POST   | /api/auth/login     | Public  | Login user         |
| GET    | /api/auth/me        | Private | Get current user   |

### Products
| Method | Endpoint             | Access        | Description           |
|--------|---------------------|---------------|-----------------------|
| GET    | /api/products        | Public        | Get all products (with filters) |
| GET    | /api/products/filters| Public        | Get filter options    |
| GET    | /api/products/:id    | Public        | Get single product    |
| POST   | /api/products        | Admin         | Create product        |
| PUT    | /api/products/:id    | Admin         | Update product        |
| DELETE | /api/products/:id    | Admin         | Delete product        |

### Query Parameters for GET /api/products
| Param    | Type   | Example              | Description                    |
|----------|--------|----------------------|-------------------------------|
| search   | string | `search=laptop`      | Full-text search               |
| category | string | `category=Electronics,Clothing` | Multi-select (comma-separated) |
| brand    | string | `brand=Apple,Sony`   | Multi-select (comma-separated) |
| minPrice | number | `minPrice=100`       | Minimum price filter           |
| maxPrice | number | `maxPrice=1000`      | Maximum price filter           |
| rating   | number | `rating=4`           | Minimum rating (gte)           |
| inStock  | bool   | `inStock=true`       | Only in-stock products         |
| sort     | string | `sort=price_asc`     | `price_asc`, `price_desc`, `newest`, `top_rated` |
| page     | number | `page=2`             | Page number (default: 1)       |
| limit    | number | `limit=12`           | Items per page (max: 50)       |

---

## 🧪 Tech Stack

| Layer     | Technology           |
|-----------|---------------------|
| Frontend  | React 18, Redux Toolkit |
| Routing   | React Router v6      |
| HTTP      | Axios               |
| Backend   | Node.js, Express.js |
| Database  | MongoDB, Mongoose   |
| Auth      | JWT, bcryptjs       |
| Validation| express-validator   |

---


