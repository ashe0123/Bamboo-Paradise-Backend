# 🚀 Deploy Bamboo Paradise Backend with Supabase

## 📋 Overview

This backend is configured to use **Supabase PostgreSQL** database, which works for both local development and production deployment.

---

## 🗄️ Database: Supabase PostgreSQL

**Connection Details:**
- **Host:** `aws-0-eu-west-1.pooler.supabase.com`
- **Port:** `6543`
- **Database:** `postgres`
- **User:** `postgres.ppnchdyvcrynciefcwst`
- **Region:** EU West (Ireland)

---

## 🔧 Local Development Setup

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```

Update `.env` with your Supabase password:
```env
DB_PASSWORD=your_actual_supabase_password
```

### 3. Run Database Migrations
```bash
npm run db:migrate
npm run db:seed
```

### 4. Start Development Server
```bash
npm start
```

Backend will run on: `http://localhost:5000`

### 5. Test API
Visit: `http://localhost:5000/api/health`

---

## 🌐 Production Deployment (Render)

### Step 1: Create Render Account
1. Go to https://render.com
2. Sign up with GitHub
3. Authorize Render

### Step 2: Create Web Service
1. Click "New +" → "Web Service"
2. Connect repository: `ashe0123/Bamboo-Paradise-Backend`
3. Configure:

```
Name: bamboo-paradise-backend
Region: Oregon (US West) or Frankfurt (EU)
Branch: main
Root Directory: (leave empty)
Runtime: Node
Build Command: npm install
Start Command: npm start
Instance Type: Free
```

### Step 3: Add Environment Variables

In Render dashboard, add these environment variables:

```env
NODE_ENV=production
PORT=5000

# Supabase Database (Same as local)
DB_HOST=aws-0-eu-west-1.pooler.supabase.com
DB_PORT=6543
DB_NAME=postgres
DB_USER=postgres.ppnchdyvcrynciefcwst
DB_PASSWORD=your_actual_supabase_password

# JWT Secret (Generate new for production)
JWT_SECRET=generate_strong_random_secret_min_32_chars
JWT_EXPIRES_IN=7d

# Email Configuration (Optional)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-hotel-email@gmail.com
EMAIL_PASS=your_gmail_app_password

# Frontend URL (Update after deploying frontend)
FRONTEND_URL=https://bamboo-paradise.vercel.app
```

### Step 4: Deploy
1. Click "Create Web Service"
2. Wait 3-5 minutes for deployment
3. Check logs for errors

### Step 5: Run Migrations on Render

**Option A: Using Render Shell**
1. Go to your service → "Shell" tab
2. Run:
```bash
npm run db:migrate
npm run db:seed
```

**Option B: Already Migrated Locally**
Since you're using Supabase (online database), if you already ran migrations locally, you don't need to run them again on Render. The database is the same!

### Step 6: Get Your Backend URL
Your backend will be available at:
```
https://bamboo-paradise-backend.onrender.com
```

Test it:
```
https://bamboo-paradise-backend.onrender.com/api/health
```

---

## 🔐 Default Login Credentials

After seeding the database:

**Admin:**
- Email: `admin@bambooparadise.com`
- Password: `admin123`

**Staff:**
- Email: `staff@bambooparadise.com`
- Password: `staff123`

⚠️ **IMPORTANT:** Change these passwords after first login!

---

## 🔒 Security Checklist

- [ ] Generate strong JWT_SECRET for production
- [ ] Change default admin/staff passwords
- [ ] Configure email service (Gmail or SendGrid)
- [ ] Update FRONTEND_URL with actual Vercel URL
- [ ] Enable HTTPS (automatic on Render)
- [ ] Review CORS settings

---

## 📊 Supabase Dashboard

Manage your database at: https://supabase.com/dashboard

**Features:**
- Table Editor: View and edit data
- SQL Editor: Run custom queries
- Database Settings: Connection info
- Logs: Monitor database activity
- Backups: Automatic daily backups

---

## 🐛 Troubleshooting

### Connection Error
- Verify Supabase password is correct
- Check Supabase project is active
- Ensure environment variables are set correctly

### Migration Fails
- Check if tables already exist (drop them first)
- Verify database connection in Supabase dashboard
- Check Render logs for detailed errors

### CORS Error
- Update FRONTEND_URL in Render environment variables
- Restart Render service after changes
- Verify frontend URL is correct (with https://)

---

## 📝 API Endpoints

### Health Check
```
GET /api/health
```

### Authentication
```
POST /api/auth/register
POST /api/auth/login
GET /api/auth/me
```

### Rooms
```
GET /api/rooms
GET /api/rooms/:id
POST /api/rooms (admin only)
PUT /api/rooms/:id (admin only)
DELETE /api/rooms/:id (admin only)
```

### Reservations
```
GET /api/reservations
GET /api/reservations/:id
POST /api/reservations
PUT /api/reservations/:id
DELETE /api/reservations/:id
```

### Payments
```
GET /api/payments
POST /api/payments
```

### Services
```
GET /api/services
POST /api/services/request
```

### Reviews
```
GET /api/reviews
POST /api/reviews
PUT /api/reviews/:id (admin only)
DELETE /api/reviews/:id (admin only)
```

### Contact
```
POST /api/contact
GET /api/contact/messages (admin/staff only)
```

---

## 🔄 Auto-Deploy

Render automatically deploys when you push to `main` branch:

```bash
git add .
git commit -m "Update backend"
git push origin main
```

Render will rebuild and redeploy automatically (2-3 minutes).

---

## 💰 Cost

### Supabase:
- **Free Tier:** 500 MB database, 2 GB bandwidth
- **Pro:** $25/month (8 GB database, 50 GB bandwidth)

### Render:
- **Free Tier:** 750 hours/month (sleeps after 15 min inactivity)
- **Starter:** $7/month (always on, no sleep)

**Total:** $0-32/month depending on tier

---

## ✅ Deployment Checklist

- [ ] Supabase database created
- [ ] Local development working
- [ ] Database migrated and seeded
- [ ] Render account created
- [ ] Backend deployed on Render
- [ ] Environment variables configured
- [ ] Health check endpoint working
- [ ] CORS configured with frontend URL
- [ ] Default passwords changed
- [ ] Email service configured (optional)

---

## 🆘 Support

- **Render Docs:** https://render.com/docs
- **Supabase Docs:** https://supabase.com/docs
- **GitHub Issues:** https://github.com/ashe0123/Bamboo-Paradise-Backend/issues

---

**Happy Deploying! 🚀**
