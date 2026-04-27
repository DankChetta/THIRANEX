# Personal Portfolio Website

A full-stack personal portfolio website to showcase your projects and skills. Built with HTML, CSS, JavaScript, Node.js/Express, and MySQL.

## 📁 Project Structure

```
portfolio-website/
├── server/
│   ├── index.js           # Express server and API routes
│   ├── config.js          # Database connection config
│   └── database.sql       # Database schema and sample data
├── public/
│   ├── index.html         # Main HTML file
│   ├── styles.css         # CSS styling
│   └── script.js          # Frontend JavaScript
├── package.json           # Node.js dependencies
├── .env.example           # Environment variables template
├── .gitignore             # Git ignore file
└── README.md              # This file
```

## 🚀 Features

- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Projects Showcase**: Display your projects with images, descriptions, and links
- **Skills Management**: Show your technical skills with proficiency levels
- **Contact Form**: Allow visitors to send you messages
- **RESTful API**: Complete backend API for managing content
- **Database**: MySQL database for persistent data storage
- **CORS Enabled**: Ready for frontend-backend communication

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14.0.0 or higher) - [Download](https://nodejs.org/)
- **MySQL Server** - [Download](https://dev.mysql.com/downloads/mysql/)
- **npm** (comes with Node.js)
- **Git** (optional, for version control)

## 🔧 Setup Instructions

### 1. Clone or Download the Project

```bash
cd c:\Users\DARSHAN SANJAY\OneDrive\Desktop\THIRANEX
```

### 2. Install Node.js Dependencies

```bash
npm install
```

This will install all required packages:
- express
- mysql2
- cors
- dotenv
- body-parser
- nodemon (for development)

### 3. Set Up MySQL Database

#### Option A: Using MySQL Command Line

1. Open MySQL Command Line or MySQL Workbench
2. Run the following command to import the database:

```bash
mysql -u root -p < server/database.sql
```

When prompted, enter your MySQL root password.

#### Option B: Manual Setup

1. Open MySQL Workbench or MySQL Command Line
2. Create the database:
   ```sql
   CREATE DATABASE portfolio_db;
   USE portfolio_db;
   ```
3. Run all SQL commands from `server/database.sql`

### 4. Configure Environment Variables

1. Rename `.env.example` to `.env`:

```bash
# Windows (PowerShell)
Rename-Item .env.example .env

# Or manually rename it in Windows Explorer
```

2. Edit `.env` file and update with your MySQL credentials:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=portfolio_db
PORT=5000
NODE_ENV=development
```

**Important**: Replace `your_mysql_password` with your actual MySQL password!

### 5. Start the Server

```bash
npm start
```

Or for development with auto-reload:

```bash
npm run dev
```

You should see:
```
Server running on http://localhost:5000
```

### 6. Access the Website

Open your browser and navigate to:

```
http://localhost:5000
```

## 📱 API Endpoints

### Projects
- `GET /api/projects` - Get all projects
- `GET /api/projects/:id` - Get single project
- `POST /api/projects` - Create new project
- `PUT /api/projects/:id` - Update project
- `DELETE /api/projects/:id` - Delete project

### Skills
- `GET /api/skills` - Get all skills

### Contact
- `POST /api/contact` - Submit contact message
- `GET /api/contact-messages` - Get all contact messages (admin)

### Health Check
- `GET /api/health` - Server health status

## 📝 Managing Your Portfolio

### Add/Edit Projects

Send a POST request to add a project:

```bash
curl -X POST http://localhost:5000/api/projects \
  -H "Content-Type: application/json" \
  -d '{
    "title": "My Project",
    "description": "Project description",
    "technologies": "Node.js, React, MySQL",
    "github_link": "https://github.com/username/repo",
    "demo_link": "https://demo.com",
    "image_url": "https://via.placeholder.com/300x200"
  }'
```

Or use an API client like Postman.

### Add Skills

```bash
curl -X POST http://localhost:5000/api/skills \
  -H "Content-Type: application/json" \
  -d '{
    "name": "JavaScript",
    "category": "Programming",
    "proficiency": 90
  }'
```

Or update directly in MySQL:

```sql
INSERT INTO skills (name, category, proficiency) 
VALUES ('JavaScript', 'Programming', 90);
```

## 🌐 Deployment

### Deploy on Heroku

1. **Install Heroku CLI**: [Download](https://devcenter.heroku.com/articles/heroku-cli)

2. **Login to Heroku**:
   ```bash
   heroku login
   ```

3. **Create Heroku App**:
   ```bash
   heroku create your-app-name
   ```

4. **Set Environment Variables**:
   ```bash
   heroku config:set DB_HOST=your_db_host
   heroku config:set DB_USER=your_db_user
   heroku config:set DB_PASSWORD=your_db_password
   heroku config:set DB_NAME=portfolio_db
   ```

5. **Deploy**:
   ```bash
   git push heroku main
   ```

6. **View Live App**:
   ```bash
   heroku open
   ```

### Deploy on Vercel (Frontend) + Heroku (Backend)

**Frontend (Vercel)**:
1. Upload the `public` folder to Vercel
2. Update API_BASE_URL in `script.js` to your Heroku backend URL

**Backend (Heroku)**:
Follow the Heroku deployment steps above

### Deploy on Railway (Recommended - Easier Setup)

1. Visit [Railway.app](https://railway.app)
2. Connect your GitHub repository
3. Add MySQL plugin
4. Set environment variables
5. Deploy with one click!

### Deploy on DigitalOcean

1. Create a Droplet (Ubuntu 20.04 or later)
2. SSH into your server
3. Install Node.js and MySQL
4. Clone your repository
5. Set up environment variables
6. Start the server with PM2 (process manager)

## 🐛 Troubleshooting

### "Cannot find module 'express'"
```bash
npm install
```

### "Access denied for user 'root'@'localhost'"
- Check your MySQL password in `.env`
- Verify MySQL is running
- Make sure you created the `portfolio_db` database

### Port 5000 already in use
```bash
# Change PORT in .env to another port (e.g., 5001)
# Or kill the process using port 5000 (Windows):
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

### CORS Error in Browser Console
- Make sure the server is running
- Check that the API_BASE_URL in `script.js` matches your server URL
- Verify CORS is enabled in `server/index.js`

### Database Connection Error
- Ensure MySQL server is running
- Check `.env` file has correct credentials
- Verify the database name is `portfolio_db`

## 📚 Additional Resources

- [Node.js Documentation](https://nodejs.org/docs/)
- [Express.js Guide](https://expressjs.com/)
- [MySQL Documentation](https://dev.mysql.com/doc/)
- [MDN Web Docs](https://developer.mozilla.org/)

## 🔐 Security Tips

For production deployment:

1. **Never commit `.env` file** - It's in `.gitignore` for a reason
2. **Use environment variables** for sensitive data
3. **Add authentication** for admin endpoints (projects, skills, messages)
4. **Implement rate limiting** on contact form
5. **Use HTTPS** for all production deployments
6. **Validate all inputs** server-side
7. **Use connection pooling** for database (already implemented)

## 📄 License

This project is open source and available under the MIT License.

## 💡 Next Steps

1. ✅ Customize the portfolio with your information
2. ✅ Update project details in the database
3. ✅ Add your actual projects and skills
4. ✅ Deploy to a hosting platform
5. ✅ Add authentication for admin panel
6. ✅ Implement email notifications for contact messages

## 📧 Support

For issues or questions, refer to the relevant documentation or create an issue in your repository.

---

**Happy coding! 🚀**
