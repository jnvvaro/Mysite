portfolio-html-api

FILES
- index.html (your website)
- profile_small.webp (your photo)
- api/ (Node + Express + MongoDB API)

RUN API
1) Install Node.js LTS
2) Open terminal in api/
   npm i express mongoose cors dotenv
   npm i -D nodemon
3) Edit api/.env and put your MongoDB Atlas connection string in MONGO_URI
4) Start:
   npm run dev
5) Test:
   http://localhost:5000/api/health

RUN WEBSITE
- Open index.html with VS Code Live Server (recommended) or double click.

ADD PROJECT (Postman)
POST http://localhost:5000/api/projects
Body JSON:
{
  "title": { "ma": "مشروعي", "fr": "Mon projet", "en": "My project" },
  "desc":  { "ma": "وصف قصير", "fr": "Description", "en": "Short description" },
  "tags": ["HTML","CSS","JS"],
  "demoUrl": "",
  "repoUrl": "",
  "coverUrl": ""
}
