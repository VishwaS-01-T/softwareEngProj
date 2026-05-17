# VeriOwn - Second-Hand Product Verification System

A comprehensive blockchain-inspired product verification and ownership tracking system that enables secure, transparent management of product lifecycles. VeriOwn allows users to register products, create ownership contracts, track events, and transfer ownership with complete historical verification.

## 🎯 Overview

VeriOwn is a full-stack application designed to solve trust and authenticity issues in the second-hand product market. It provides:

- **Product Registration**: Register new products with manufacturer details
- **Event Tracking**: Immutable record of product events (repairs, services, inspections, etc.)
- **Ownership Contracts**: Auto-generated PDF contracts stored on IPFS for each ownership transfer
- **QR Code Verification**: Generate QR codes for easy product verification
- **Role-Based Access**: Support for Regular Users, Brands (Manufacturers), and Repair Shops
- **Transfer Management**: Secure product ownership transfer with confirmation workflow
- **Admin Verification**: Verification system for brand and repair shop registrations

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Environment Configuration](#environment-configuration)
- [API Documentation](#api-documentation)
- [User Roles](#user-roles)
- [Database Schema](#database-schema)
- [Key Features](#key-features)
- [Directory Structure](#directory-structure)

## 🌟 Features

### User Management
- **Regular User Registration**: Simple registration for buyers/sellers
- **Brand Registration**: Manufacturer accounts with domain verification and admin approval
- **Repair Shop Registration**: Business registration with certification proof and admin verification
- **JWT Authentication**: Secure token-based authentication
- **User Verification Workflow**: Pending → Verified/Rejected status management

### Product Management
- **Product Registration**: Create products with manufacturer info and serial numbers
- **QR Code Generation**: Automatic QR code generation for product verification links
- **Product History Tracking**: Complete audit trail of all product events
- **Public Verification**: Anyone can verify product information via public endpoint

### Ownership & Contracts
- **Ownership Transfer**: Initiate and confirm product transfers between users
- **Contract Generation**: Auto-generated PDF contracts with contract numbers
- **IPFS Integration**: All contracts stored on IPFS for decentralized storage
- **Contract Hash Verification**: SHA-256 hashing for contract integrity verification
- **Transfer Workflow**: Pending transfer requests with two-party confirmation

### Event Management
- **Event Creation**: Record product events (repair, service, inspection, etc.)
- **Event Hashing**: SHA-256 hashing with previous event linking for immutability
- **Event Retrieval**: View complete event history for any product
- **Creator Attribution**: Each event tracked with creator user ID

## 🛠️ Tech Stack

### Backend
- **Framework**: Go (1.23.2) with Gin web framework
- **Database**: MySQL with GORM ORM
- **Authentication**: JWT (golang-jwt)
- **File Storage**: IPFS (InterPlanetary File System)
- **PDF Generation**: GoFPDF
- **QR Code**: skip2/go-qrcode
- **CORS**: gin-contrib/cors
- **Environment**: godotenv for configuration

### Frontend
- **Framework**: React 19 with Vite
- **UI Library**: Material-UI (MUI v7) with Emotion styling
- **Styling**: Tailwind CSS with Vite support
- **HTTP Client**: Axios
- **Routing**: React Router v7
- **3D Graphics**: Spline React component
- **Notifications**: React Toastify
- **Icons**: React Icons
- **Animations**: Framer Motion, TSParticles

## 📁 Project Structure

```
VeriOwnlastest/
├── backend/                          # Go backend application
│   ├── main.go                       # Application entry point & route definitions
│   ├── go.mod                        # Go module dependencies
│   ├── apiDocs.md                    # API documentation
│   ├── controllers/                  # HTTP request handlers
│   │   ├── user_controller.go        # User registration & login
│   │   ├── product_controller.go     # Product management
│   │   ├── event_controller.go       # Event creation & retrieval
│   │   ├── contract_controller.go    # Ownership contracts
│   │   └── get_info.go               # Information retrieval
│   ├── models/                       # Database models
│   │   ├── user.go                   # User with roles (regular, brand, repair shop)
│   │   ├── product.go                # Product information
│   │   ├── event.go                  # Product events with hashing
│   │   ├── owner_contract.go         # Ownership contracts & IPFS storage
│   │   └── pending_transfer.go       # Ownership transfer requests
│   ├── middlewares/                  # Authentication middleware
│   │   └── auth.go                   # JWT authentication middleware
│   └── utils/                        # Utility functions
│       ├── contract_generator.go     # PDF contract generation
│       ├── ipfs_service.go           # IPFS upload/retrieval
│       └── hash.go                   # Hashing utilities
│
└── frontend/                         # React + Vite frontend application
    ├── package.json                  # NPM dependencies
    ├── vite.config.js                # Vite configuration
    ├── eslint.config.js              # ESLint rules
    ├── index.html                    # HTML entry point
    ├── src/
    │   ├── App.jsx                   # Main app component & routing
    │   ├── main.jsx                  # React DOM render entry
    │   ├── index.css                 # Global styles
    │   ├── components/               # Reusable components
    │   │   ├── Compiler.jsx          # Layout wrapper
    │   │   └── splineModel.jsx       # 3D Spline model component
    │   ├── layouts/
    │   │   └── UserLayout.jsx        # Authenticated user layout
    │   ├── pages/                    # Page components
    │   │   ├── auth/                 # Authentication pages
    │   │   │   ├── Login.jsx         # User login
    │   │   │   ├── Signup.jsx        # User registration
    │   │   │   └── ViewAdminRequests.jsx  # Admin verification requests
    │   │   ├── landing/              # Public pages
    │   │   │   ├── Home.jsx          # Homepage
    │   │   │   ├── About.jsx         # About page
    │   │   │   ├── Contact.jsx       # Contact page
    │   │   │   └── UserProfile.jsx   # User profile
    │   │   ├── dashboard/            # Dashboard
    │   │   │   └── dashboard.jsx     # User dashboard
    │   │   └── main/                 # Main features
    │   │       ├── Register.jsx      # Product registration
    │   │       ├── ProductDetail.jsx # Product details (authenticated)
    │   │       ├── ProductDetailPub.jsx  # Public product verification
    │   │       ├── CreateProductEvent.jsx # Create product event
    │   │       ├── CreateTransfer.jsx     # Initiate ownership transfer
    │   │       ├── ApproveTransfer.jsx    # Confirm transfer request
    │   │       └── UserProducts.jsx      # User's products list
    │   └── utils/
    │       └── ApiServices.jsx       # API request handlers
    ├── public/                       # Static assets
    └── ui/                           # UI components
        ├── Navbar.jsx                # Main navigation
        ├── UserNavbar.jsx            # Authenticated user nav
        ├── SideBar.jsx               # Sidebar navigation
        └── Footer.jsx                # Footer component
```

## 🚀 Getting Started

### Prerequisites

- **Go**: v1.23.2 or higher
- **Node.js**: v18 or higher
- **npm**: v9 or higher
- **MySQL**: v8.0 or higher
- **IPFS**: Local node or remote endpoint
- **Git**: For version control

### Backend Setup

1. **Navigate to backend directory**:
   ```bash
   cd backend
   ```

2. **Install Go dependencies**:
   ```bash
   go mod download
   ```

3. **Set up environment variables** (see [Environment Configuration](#environment-configuration) below)

4. **Initialize IPFS** (if using local node):
   ```bash
   # Install IPFS if not already installed
   # https://docs.ipfs.tech/install/command-line/
   
   # Start IPFS daemon
   ipfs daemon
   ```

5. **Create MySQL database**:
   ```bash
   mysql -u root -p
   CREATE DATABASE veriown_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   EXIT;
   ```

6. **Run the backend server**:
   ```bash
   go run main.go
   ```
   The server will run on `http://localhost:8080`

### Frontend Setup

1. **Navigate to frontend directory**:
   ```bash
   cd frontend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start development server**:
   ```bash
   npm run dev
   ```
   The app will be available at `http://localhost:5173`

4. **Build for production**:
   ```bash
   npm run build
   ```

5. **Preview production build**:
   ```bash
   npm run preview
   ```

## 🔐 Environment Configuration

Create a `.env` file in the root directory with the following variables:

```env
# Database Configuration
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_HOST=localhost
DB_PORT=3306
DB_NAME=veriown_db

# IPFS Configuration
IPFS_NODE_URL=localhost:5001

# JWT Secret (use a strong random string)
JWT_SECRET=your_super_secret_jwt_key_here_change_in_production

# Server Port
SERVER_PORT=8080
```

**Note**: For production, use strong, unique values for `JWT_SECRET` and `DB_PASSWORD`.

## 📚 API Documentation

### Base URL
```
http://localhost:8080
```

### Authentication
Protected endpoints require JWT token in the `Authorization` header:
```
Authorization: Bearer <your_jwt_token>
```

### User Endpoints

#### Register Regular User
```
POST /api/users/register/regular
```
**Request:**
```json
{
  "username": "john_smith",
  "password": "secure_password"
}
```

#### Register Brand
```
POST /api/users/register/brand
```
**Request:**
```json
{
  "username": "apple_official",
  "password": "secure_password",
  "company_name": "Apple Inc.",
  "tax_id": "123456789",
  "contact_email": "verification@apple.com",
  "official_domain": "apple.com"
}
```

#### Register Repair Shop
```
POST /api/users/register/repair-shop
```
**Request:**
```json
{
  "username": "fixitpro",
  "password": "secure_password",
  "business_name": "FixIt Pro",
  "business_license": "LIC987654321",
  "location_address": "123 Repair Ave, NY",
  "certification_proof": "https://certifications.com/proof.pdf",
  "contact_email": "service@fixitpro.com"
}
```

#### Login
```
POST /api/users/login
```
**Request:**
```json
{
  "username": "john_smith",
  "password": "secure_password"
}
```

### Product Endpoints

#### Register Product
```
POST /api/products
Authorization: Bearer <token>
```
**Request:**
```json
{
  "serial_number": "SN12345678",
  "manufacturer": "Apple",
  "product_model": "iPhone 15 Pro"
}
```

#### Get Product Details
```
GET /api/products/:id
Authorization: Bearer <token>
```

#### Get Public Product Info
```
GET /api/products/public/:id
```
(No authentication required)

#### Get User's Products
```
GET /api/user/products
Authorization: Bearer <token>
```

#### Generate Product QR Code
```
GET /api/products/:id/qr
Authorization: Bearer <token>
```

#### Verify Product History
```
GET /api/products/:id/verify
Authorization: Bearer <token>
```

### Event Endpoints

#### Create Product Event
```
POST /api/products/:id/events
Authorization: Bearer <token>
```
**Request:**
```json
{
  "event_type": "repair",
  "event_data": "Screen replacement completed"
}
```

### Transfer Endpoints

#### Initiate Transfer
```
POST /api/products/:id/transfer
Authorization: Bearer <token>
```
**Request:**
```json
{
  "new_owner_id": 5
}
```

#### Get Pending Transfers
```
GET /api/transfers/pending
Authorization: Bearer <token>
```

#### Confirm Transfer
```
POST /api/products/:id/transfer/confirm
Authorization: Bearer <token>
```

### Contract Endpoints

#### Get Product Contracts
```
GET /api/products/:id/contracts
Authorization: Bearer <token>
```

#### Get Contract PDF
```
GET /api/contracts/:id/pdf
Authorization: Bearer <token>
```

#### Get IPFS Link
```
GET /api/contracts/:id/ipfs
Authorization: Bearer <token>
```

#### Regenerate Contract
```
POST /api/contracts/:id/regenerate
Authorization: Bearer <token>
```

### Admin Endpoints

#### Get Pending Verifications
```
GET /api/admin/verifications/pending
Authorization: Bearer <token>
```

#### Verify User
```
POST /api/admin/verify-user/:id
Authorization: Bearer <token>
```

## 👥 User Roles

### 1. Regular User
- Register and login to the platform
- Register products
- Create events on their products
- Initiate and confirm product transfers
- View product history and verification
- No special permissions required

### 2. Brand (Manufacturer)
- Register as a brand with company information
- **Status**: Requires email domain verification and admin approval
- Full access to create products and events
- Can mark themselves as official manufacturers
- Enhanced verification status

### 3. Repair Shop
- Register with business license and certification
- **Status**: Requires admin verification
- Can create service/repair events on products
- Can transfer products to customers
- Certification proof required for verification

### 4. Admin
- Access to pending user verifications
- Approve or reject brand and repair shop registrations
- Manage verification statuses
- Full platform access

## 💾 Database Schema

### Users Table
- `id`: Primary key
- `username`: Unique identifier
- `password_hash`: Encrypted password
- `role`: User role (regular, brand, repair-shop, admin)
- `company_name`: Brand/business name
- `tax_id`: Business tax ID
- `contact_email`: Contact email
- `official_domain`: Official website domain
- `business_license`: Shop license number
- `location_address`: Shop address
- `certification_proof`: Link to certification document
- `verification_status`: Pending/Verified/Rejected
- `created_at`, `updated_at`: Timestamps

### Products Table
- `id`: Primary key
- `serial_number`: Unique serial/model number
- `manufacturer`: Manufacturer name
- `product_model`: Product model name
- `created_at`, `updated_at`: Timestamps

### Events Table
- `id`: Primary key
- `product_id`: Foreign key to Product
- `event_type`: Type of event (repair, service, inspection, etc.)
- `event_data`: Event description/data
- `previous_event_hash`: SHA-256 of previous event
- `event_hash`: SHA-256 hash of current event
- `created_by`: User ID who created event
- `created_at`, `updated_at`: Timestamps

### Owner Contracts Table
- `id`: Primary key
- `product_id`: Foreign key to Product
- `owner_id`: Current owner user ID
- `previous_owner_id`: Previous owner ID (0 for first contract)
- `contract_hash`: SHA-256 hash of contract
- `transfer_date`: Date of ownership transfer
- `document_data`: JSON contract details
- `contract_number`: Unique contract identifier
- `pdf_path`: Local PDF file path
- `ipfs_cid`: IPFS content identifier
- `is_encrypted`: Encryption flag
- `created_at`, `updated_at`: Timestamps

### Pending Transfers Table
- `id`: Primary key
- `product_id`: Foreign key to Product
- `new_owner_id`: Prospective new owner ID
- `created_at`, `updated_at`: Timestamps

## 🔑 Key Features in Detail

### 🔗 Event Hashing & Immutability
- Each event includes SHA-256 hash of previous event
- Creates immutable chain of events
- Prevents tampering with historical data
- Provides complete audit trail

### 📄 Contract Management
- Auto-generates professional PDF contracts
- Includes QR code for quick verification
- Stores contracts on IPFS for distributed access
- SHA-256 hash for contract integrity
- Contract number format: `VO-{productID}-{ownerID}-{timestamp}`

### 🌍 IPFS Integration
- Decentralized document storage
- Products can be verified without centralized server
- All contracts stored with IPFS CID
- Supports both local and remote IPFS nodes

### 🎫 QR Code Verification
- Each product gets a unique verification link
- QR codes point to public product verification page
- Anyone can scan to verify product history
- No authentication required for public verification

### 🔄 Ownership Transfer Workflow
1. **Current Owner**: Initiates transfer to new owner
2. **New Owner**: Receives pending transfer request
3. **New Owner**: Confirms transfer acceptance
4. **System**: Auto-generates ownership contract
5. **Contract**: Stored on IPFS with hash verification
6. **History**: Recorded in owner contracts table

## 🧪 Testing

### Backend Testing
```bash
cd backend
go test ./...
```

### Frontend Testing
```bash
cd frontend
npm run lint
```

## 📦 Deployment

### Backend Deployment
1. Build the Go application
2. Set environment variables on production server
3. Ensure MySQL database is accessible
4. Configure IPFS endpoint (cloud or local)
5. Run the compiled binary

### Frontend Deployment
1. Build optimized production bundle: `npm run build`
2. Deploy `dist/` folder to hosting service (Vercel, Netlify, etc.)
3. Configure API endpoint to point to backend
4. Set up CORS headers as configured

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Troubleshooting

### IPFS Connection Issues
- Verify IPFS node is running: `ipfs daemon`
- Check IPFS_NODE_URL in environment variables
- Ensure port 5001 is accessible for local node

### Database Connection Failed
- Verify MySQL is running
- Check database credentials in .env
- Ensure database exists and is accessible

### CORS Errors
- Check frontend and backend URLs match in CORS config
- Verify Authorization header is being sent
- Check token expiration

### JWT Token Invalid
- Verify JWT_SECRET matches on backend
- Check token hasn't expired
- Ensure token format is correct: `Bearer <token>`

## 📞 Support

For issues and questions:
- Open an issue on GitHub
- Check existing documentation and API docs
- Review error logs for debugging information

---

**VeriOwn** - Building trust through transparent product verification.
