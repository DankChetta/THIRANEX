# 🚀 Quick Start Guide

Follow these steps to get your portfolio running in 5 minutes!

## Step 1: Install Dependencies
```bash
npm install
```

## Step 2: Set Up Database

### Using MySQL Command Line:
```bash
mysql -u root -p < server/database.sql
```
Enter your MySQL password when prompted.

### OR Using MySQL Workbench:
1. Open MySQL Workbench
2. File → Open SQL Script → Select `server/database.sql`
3. Click Execute (lightning bolt icon)

## Step 3: Create .env File

Rename `.env.example` to `.env` and update it:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password_here
DB_NAME=portfolio_db
PORT=5000
NODE_ENV=development
```

## Step 4: Start the Server

```bash
npm start
```

Expected output:
```
Server running on http://localhost:5000
```

## Step 5: Open in Browser

Navigate to: http://localhost:5000

That's it! Your portfolio is live! 🎉

---

## Common Commands

| Command | Purpose |
|---------|---------|
| `npm start` | Start the server |
| `npm run dev` | Start with auto-reload (requires nodemon) |
| `npm install` | Install dependencies |

## API Testing

Test your API with curl or Postman:

### Get all projects:
```bash
curl http://localhost:5000/api/projects
```

### Get all skills:
```bash
curl http://localhost:5000/api/skills
```

### Submit contact message:
```bash
curl -X POST http://localhost:5000/api/contact \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com","message":"Hello!"}'
```

---

## 🆘 If Something Goes Wrong

| Issue | Solution |
|-------|----------|
| "Cannot find module" | Run `npm install` again |
| "Access denied" | Check MySQL password in `.env` |
| "Port already in use" | Change PORT in `.env` or kill the process |
| "No database" | Run the SQL script from Step 2 |
| "Blank page in browser" | Check browser console for errors, check server is running |

---

## 📝 Customize Your Portfolio

1. **Edit HTML**: Open `public/index.html` and change your name, title, and social links
2. **Add Projects**: Use POST request to `/api/projects` or edit `server/database.sql`
3. **Update Skills**: Modify the SQL INSERT statements in `server/database.sql`
4. **Change Colors**: Edit `public/styles.css` - look for `:root` CSS variables

---

## 🌐 Deploy to Production

### Option 1: Heroku (Free)
```bash
heroku login
heroku create your-app-name
git push heroku main
```

### Option 2: Railway (Recommended)
1. Go to railway.app
2. Connect GitHub
3. Add MySQL plugin
4. Deploy!

### Option 3: DigitalOcean ($5/month)
1. Create Ubuntu droplet
2. Install Node.js and MySQL
3. Clone project
4. Use PM2 to run server

---

Still stuck? See the full README.md for detailed instructions!
