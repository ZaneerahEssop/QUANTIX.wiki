# QUANTIX Development Guide

This comprehensive guide explains how to set up a complete development environment for the QUANTIX Event Planning Platform, including database setup, API development, frontend/backend configuration, and testing.

## 📋 Prerequisites

Before starting development, ensure you have:

- **Node.js** (v16 or higher)
- **npm** (v8 or higher)
- **Git** for version control
- **Code Editor** (VS Code recommended)
- **Supabase Account** (free tier available)
- **Gmail Account** (for email functionality)

## 🗄️ 1. Development Database Setup

### Using Supabase

#### **Step 1: Create a Supabase Project**
1. Go to [Supabase Dashboard](https://supabase.com/dashboard)
2. Click **"New Project"**
3. Enter project details:
   - **Name**: `quantix-dev` (or your preferred name)
   - **Database Password**: Generate a strong password
   - **Region**: Choose closest to your location
4. Click **"Create new project"**
5. Wait for project initialization (2-3 minutes)

#### **Step 2: Setup the Development Database Schema**
1. Navigate to **SQL Editor** in your Supabase dashboard
2. Run the complete schema from `Backend/database_schema.sql`:

```sql
-- Chat System Database Schema
-- Run this SQL in your Supabase SQL editor to create the necessary tables

-- Conversations table to track chat sessions between planners and vendors
CREATE TABLE IF NOT EXISTS conversations (
    conversation_id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    planner_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    vendor_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    event_id UUID REFERENCES events(event_id) ON DELETE SET NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_message_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    is_active BOOLEAN DEFAULT true,
    UNIQUE(planner_id, vendor_id, event_id)
);

-- Messages table to store individual chat messages
CREATE TABLE IF NOT EXISTS messages (
    message_id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    conversation_id UUID NOT NULL REFERENCES conversations(conversation_id) ON DELETE CASCADE,
    sender_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    message_text TEXT NOT NULL,
    message_type VARCHAR(20) DEFAULT 'text' CHECK (message_type IN ('text', 'image', 'file', 'system')),
    is_read BOOLEAN DEFAULT false,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Additional core tables (create these if they don't exist)
CREATE TABLE IF NOT EXISTS users (
    user_id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    email VARCHAR UNIQUE NOT NULL,
    user_role VARCHAR NOT NULL CHECK (user_role IN ('planner', 'vendor')),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS planners (
    planner_id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    name VARCHAR NOT NULL,
    contact_number VARCHAR,
    business_name VARCHAR,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS vendors (
    vendor_id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    name VARCHAR NOT NULL,
    business_name VARCHAR NOT NULL,
    service_type VARCHAR,
    contact_number VARCHAR,
    email VARCHAR,
    description TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS events (
    event_id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    planner_id UUID NOT NULL REFERENCES planners(planner_id) ON DELETE CASCADE,
    name VARCHAR NOT NULL,
    theme JSON,
    start_time TIMESTAMP WITH TIME ZONE NOT NULL,
    end_time TIMESTAMP WITH TIME ZONE,
    venue VARCHAR,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS guests (
    guest_id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    event_id UUID NOT NULL REFERENCES events(event_id) ON DELETE CASCADE,
    name VARCHAR NOT NULL,
    contact VARCHAR NOT NULL,
    rsvp_status VARCHAR DEFAULT 'pending' CHECK (rsvp_status IN ('pending', 'confirmed', 'declined')),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS vendor_requests (
    request_id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    event_id UUID NOT NULL REFERENCES events(event_id) ON DELETE CASCADE,
    vendor_id UUID NOT NULL REFERENCES vendors(vendor_id) ON DELETE CASCADE,
    requester_id UUID NOT NULL REFERENCES planners(planner_id) ON DELETE CASCADE,
    status VARCHAR DEFAULT 'pending' CHECK (status IN ('pending', 'accepted', 'declined')),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS contracts (
    contract_id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    event_id UUID NOT NULL REFERENCES events(event_id) ON DELETE CASCADE,
    vendor_id UUID NOT NULL REFERENCES vendors(vendor_id) ON DELETE CASCADE,
    content TEXT,
    status VARCHAR DEFAULT 'pending_planner_signature' CHECK (status IN ('pending_planner_signature', 'pending_vendor_signature', 'signed')),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS vendor_services (
    service_id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    vendor_id UUID NOT NULL REFERENCES vendors(vendor_id) ON DELETE CASCADE,
    service_type VARCHAR NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes for better performance
CREATE INDEX IF NOT EXISTS idx_conversations_planner ON conversations(planner_id);
CREATE INDEX IF NOT EXISTS idx_conversations_vendor ON conversations(vendor_id);
CREATE INDEX IF NOT EXISTS idx_conversations_event ON conversations(event_id);
CREATE INDEX IF NOT EXISTS idx_messages_conversation ON messages(conversation_id);
CREATE INDEX IF NOT EXISTS idx_messages_sender ON messages(sender_id);
CREATE INDEX IF NOT EXISTS idx_messages_created_at ON messages(created_at);
CREATE INDEX IF NOT EXISTS idx_events_planner ON events(planner_id);
CREATE INDEX IF NOT EXISTS idx_vendor_requests_event ON vendor_requests(event_id);
CREATE INDEX IF NOT EXISTS idx_vendor_requests_vendor ON vendor_requests(vendor_id);

-- Functions and triggers (run the complete functions from database_schema.sql)
-- ... (include all functions and triggers from the schema file)
```

3. **Enable Row Level Security (RLS)**:
   - Go to **Authentication** → **Policies**
   - Enable RLS for all tables
   - Create policies as defined in the schema

#### **Step 3: Get Database Credentials**
1. Go to **Settings** → **API**
2. Copy the following values:
   - **Project URL**: `https://your-project-id.supabase.co`
   - **anon/public key**: `eyJ...` (starts with eyJ)
   - **service_role key**: `eyJ...` (starts with eyJ)

## 🔧 2. Backend Development Setup

### **Step 1: Clone and Setup Backend**
```bash
# Clone the repository
git clone https://github.com/ZaneerahEssop/QUANTIX.git
cd QUANTIX-11/Backend

# Install dependencies
npm install
```

### **Step 2: Configure Environment Variables**
Create `.env` file in `Backend/` directory:

```env
# Server Configuration
PORT=5000
PRODUCTION=

# CORS Configuration
REACT_APP_BASE_URL=http://localhost:3000

# Supabase Configuration
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# Unsplash API (Optional - for event ideas feature)
UNSPLASH_ACCESS_KEY=your-unsplash-access-key
UNSPLASH_API_BASE=https://api.unsplash.com

# Moderation API (Optional - for chat profanity filtering)
MODERATION_API_URL=https://your-moderation-api.com
MODERATION_API_KEY=your-moderation-api-key

# Email Configuration (Gmail)
GMAIL_USER=your-email@gmail.com
GMAIL_APP_PASSWORD=your-16-char-app-password
```

### **Step 3: Gmail App Password Setup**
1. Enable 2-Factor Authentication on your Gmail account
2. Go to **Google Account** → **Security** → **App passwords**
3. Generate a new app password for "Mail"
4. Use this 16-character password in `GMAIL_APP_PASSWORD`

### **Step 4: Start Backend Development Server**
```bash
# Development mode with auto-restart
npm run dev

# Or production mode
npm start
```

The backend will run on `http://localhost:5000`

## 🎨 3. Frontend Development Setup

### **Step 1: Setup Frontend**
```bash
# Navigate to frontend directory
cd ../frontend

# Install dependencies
npm install
```

### **Step 2: Configure Frontend Environment**
Create `.env` file in `frontend/` directory:

```env
# Supabase Configuration
REACT_APP_SUPABASE_URL=https://your-project-id.supabase.co
REACT_APP_SUPABASE_ANON_KEY=your-anon-key

# API Configuration
REACT_APP_API_URL=http://localhost:5000
```

### **Step 3: Start Frontend Development Server**
```bash
# Start React development server
npm start
```

The frontend will run on `http://localhost:3000`

## 🧪 4. Testing Setup

### **Backend Testing**
```bash
cd Backend

# Run all tests
npm test

# Run tests with coverage
npm run test:coverage

# Run specific test file
npm test -- chat.controller.test.js
```

### **Frontend Testing**
```bash
cd frontend

# Run React tests
npm test

# Run tests with coverage
npm run test:coverage
```

### **Test Database Setup**
For testing, create a separate Supabase project:
1. Create a new Supabase project named `quantix-test`
2. Run the same schema setup
3. Update test environment variables to point to test database

## 🔌 5. API Development

### **API Structure**
The backend follows a modular structure:

```
Backend/src/
├── Config/
│   └── supabase.js          # Supabase client configuration
├── Controllers/
│   ├── chat.controller.js   # Chat system logic
│   ├── event.controller.js   # Event management
│   ├── vendor.controller.js  # Vendor management
│   ├── guest.controller.js   # Guest management
│   └── email.controller.js  # Email functionality
├── Routes/
│   ├── chat.routes.js       # Chat API endpoints
│   ├── event.routes.js      # Event API endpoints
│   ├── vendor.routes.js     # Vendor API endpoints
│   └── email.routes.js      # Email API endpoints
└── Tests/
    ├── *.test.js           # Unit tests for each module
```

### **Adding New API Endpoints**

#### **Step 1: Create Controller**
```javascript
// Backend/src/Controllers/newFeature.controller.js
const supabase = require("../Config/supabase");

const createNewFeature = async (req, res) => {
  try {
    const { name, description } = req.body;
    
    const { data, error } = await supabase
      .from("new_feature_table")
      .insert({ name, description })
      .select()
      .single();
    
    if (error) throw error;
    
    res.status(201).json(data);
  } catch (err) {
    console.error("Error creating feature:", err.message);
    res.status(500).json({ error: "Failed to create feature" });
  }
};

module.exports = { createNewFeature };
```

#### **Step 2: Create Routes**
```javascript
// Backend/src/Routes/newFeature.routes.js
const express = require("express");
const { createNewFeature } = require("../Controllers/newFeature.controller");

const router = express.Router();

router.post("/", createNewFeature);

module.exports = router;
```

#### **Step 3: Register Routes**
```javascript
// Backend/server.js
const newFeatureRoutes = require("./src/Routes/newFeature.routes");

app.use("/api/new-feature", newFeatureRoutes);
```

### **Testing API Endpoints**

#### **Unit Tests**
```javascript
// Backend/src/Tests/newFeature.controller.test.js
const request = require("supertest");
const app = require("../../server");

describe("New Feature API", () => {
  test("POST /api/new-feature should create a new feature", async () => {
    const response = await request(app)
      .post("/api/new-feature")
      .send({
        name: "Test Feature",
        description: "Test Description"
      })
      .expect(201);
    
    expect(response.body.name).toBe("Test Feature");
  });
});
```

#### **Integration Tests**
```javascript
// Test with real database
test("Create and retrieve feature", async () => {
  const feature = await createNewFeature({ 
    name: "Test", 
    description: "Test Description" 
  });
  
  const retrieved = await getFeatureById(feature.id);
  expect(retrieved.name).toBe("Test");
});
```

## 🎯 6. Development Workflow

### **Daily Development Process**

#### **Morning Setup**
```bash
# 1. Pull latest changes
git pull origin main

# 2. Install any new dependencies
cd Backend && npm install
cd ../frontend && npm install

# 3. Start development servers
# Terminal 1: Backend
cd Backend && npm run dev

# Terminal 2: Frontend  
cd frontend && npm start
```

#### **Feature Development**
1. **Create Feature Branch**
   ```bash
   git checkout -b feature/new-feature-name
   ```

2. **Develop Feature**
   - Write backend API endpoints
   - Create frontend components
   - Write tests
   - Test locally

3. **Test Feature**
   ```bash
   # Backend tests
   cd Backend && npm test
   
   # Frontend tests
   cd frontend && npm test
   ```

4. **Commit Changes**
   ```bash
   git add .
   git commit -m "feat: add new feature description"
   git push origin feature/new-feature-name
   ```

### **Code Quality Standards**

#### **Backend Standards**
- Use async/await for database operations
- Implement proper error handling
- Add input validation
- Write unit tests for all functions
- Use consistent naming conventions

#### **Frontend Standards**
- Use functional components with hooks
- Implement proper state management
- Add loading states and error handling
- Write component tests
- Follow React best practices

## 🐛 7. Debugging & Troubleshooting

### **Common Issues**

#### **Database Connection Issues**
```bash
# Check Supabase credentials
echo $SUPABASE_URL
echo $SUPABASE_SERVICE_ROLE_KEY

# Test connection
node -e "
const { createClient } = require('@supabase/supabase-js');
const supabase = createClient(process.env.SUPABASE_URL, process.env.SUPABASE_SERVICE_ROLE_KEY);
supabase.from('users').select('count').then(console.log);
"
```

#### **CORS Issues**
- Ensure `REACT_APP_BASE_URL` in backend `.env` matches frontend URL
- Check that frontend is running on `http://localhost:3000`
- Verify backend CORS configuration in `server.js`

#### **Email Issues**
- Verify Gmail App Password (16 characters)
- Check 2FA is enabled on Gmail account
- Test email configuration:
  ```bash
  node -e "
  const nodemailer = require('nodemailer');
  const transporter = nodemailer.createTransporter({
    service: 'gmail',
    auth: { user: process.env.GMAIL_USER, pass: process.env.GMAIL_APP_PASSWORD }
  });
  transporter.verify().then(console.log).catch(console.error);
  "
  ```

### **Debugging Tools**

#### **Backend Debugging**
```javascript
// Add debug logging
console.log("Debug info:", { userId, eventId, data });

// Use VS Code debugger
// Add breakpoints in controllers
// Use Node.js inspector: node --inspect server.js
```

#### **Frontend Debugging**
```javascript
// React Developer Tools
// Add to components:
console.log("Component state:", state);
console.log("Props:", props);

// Network debugging in browser DevTools
// Check API calls in Network tab
```

## 🚀 8. Deployment Preparation

### **Environment-Specific Configuration**

#### **Development**
- Use local Supabase project
- Enable debug logging
- Use development API keys

#### **Staging**
- Use staging Supabase project
- Limited debug logging
- Use staging API keys

#### **Production**
- Use production Supabase project
- Minimal logging
- Use production API keys

### **Pre-deployment Checklist**
- [ ] All tests passing
- [ ] Environment variables configured
- [ ] Database schema up to date
- [ ] API endpoints documented
- [ ] Error handling implemented
- [ ] Security policies enabled
- [ ] Performance optimized

## 📚 9. Additional Resources

### **Documentation**
- [Supabase Documentation](https://supabase.com/docs)
- [React Documentation](https://reactjs.org/docs)
- [Node.js Documentation](https://nodejs.org/docs)
- [Jest Testing Framework](https://jestjs.io/docs)

### **Development Tools**
- **VS Code Extensions**:
  - ES7+ React/Redux/React-Native snippets
  - Prettier - Code formatter
  - ESLint
  - Supabase
  - GitLens

- **Browser Extensions**:
  - React Developer Tools
  - Redux DevTools
  - Supabase DevTools

### **Useful Commands**
```bash
# Database operations
npx supabase db reset
npx supabase db push

# Code formatting
npm run format

# Linting
npm run lint
npm run lint:fix

# Build for production
cd frontend && npm run build
cd ../Backend && npm run build
```

This development guide provides everything needed to set up, develop, test, and maintain the QUANTIX Event Planning Platform. Follow these steps to create a robust development environment and contribute effectively to the project.
