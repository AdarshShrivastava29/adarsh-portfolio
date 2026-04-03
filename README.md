# Adarsh Shrivastava — Portfolio

## 📁 Folder Structure

```
adarsh-portfolio/
│
├── index.html              ← Main HTML file (single page)
│
├── css/
│   └── style.css           ← All styles (dark theme, animations, responsive)
│
├── js/
│   └── main.js             ← Cursor, scroll reveal, mobile nav, typing effect
│
├── assets/                 ← (Add your images here)
│   ├── images/
│   │   └── profile.jpg     ← Your profile photo (optional, replace avatar initials)
│   └── resume/
│       └── adarsh_resume.pdf  ← Downloadable resume (optional)
│
└── README.md               ← This file
```

---

## 🚀 How to Run

Just open `index.html` in any browser — no build tools needed.

To deploy online:
- **GitHub Pages**: Push to GitHub → Settings → Pages → Deploy from main branch
- **Netlify**: Drag & drop the entire folder at netlify.com/drop
- **Vercel**: `vercel --prod` in the folder

---

## 🤖 AI PROMPT (For Antigravity AI or similar tools)

Copy-paste this prompt to generate or extend this portfolio:

---

```
Create a complete single-page portfolio website for Adarsh Shrivastava, an AI Developer and B.Tech CSE (AI & ML) graduate from Bhopal, India.

DESIGN DIRECTION:
- Dark futuristic theme (#080a0e dark background)
- Accent color: #63b3ed (steel blue)
- Font pairing: "Syne" (headings, bold/800) + "Space Mono" (code/labels/mono elements)
- Custom animated cursor (dot + follower ring)
- Scroll reveal animations on all cards
- Active nav highlight on scroll
- Fully responsive (mobile + desktop)
- No frameworks — pure HTML, CSS, JavaScript only
- Single HTML file + separate css/style.css + js/main.js

SECTIONS (in order):
1. Navigation — fixed top, blur backdrop, logo "AS", links: About | Experience | Projects | Skills | Contact
2. Hero — animated orbit rings, avatar initials "AS", name with outline stroke effect on last name, typing effect subtitle
3. About — two-column: text + info card with stats (CGPA: 7.95, 2+ Projects, 4+ Certifications)
4. Experience — vertical timeline with pulsing dot for current role
5. Projects — card grid with hover lift effect and gradient top border
6. Skills — grouped skill pills + certifications grid
7. Contact — card grid with hover effect
8. Footer — minimal

PERSONAL DETAILS:
- Name: Adarsh Shrivastava
- Location: Bhopal, Madhya Pradesh, India
- Email: adarshshrivastava7987@gmail.com
- Phone: +91 9691239008
- LinkedIn: linkedin.com/in/adarshshrivastava-19a514262
- GitHub: github.com/AdarshShrivastava29
- Education: B.Tech CSE (AI & ML), LNCTS Bhopal, CGPA 7.95, 2021–2025

EXPERIENCE:
1. AI Developer @ D-Table Analytics (Startup) — Jan 2026 to Present [CURRENT ROLE]
2. ML Intern @ Bharat Intern (Virtual) — Jan 2024 to Feb 2024

PROJECTS:
1. Face Mask Detection using CNN — Python, TensorFlow, OpenCV, Keras — 95% accuracy
2. Bias Detection & Analysis in Blogs — Python, NLP, Scikit-learn, NLTK, SVM, TF-IDF

SKILLS:
- Programming: Python, C, JavaScript
- ML & AI: Machine Learning, Deep Learning, NLP, Pandas, NumPy, OpenCV, SQL
- Web: HTML5, CSS3, jQuery
- Tools: Git, GitHub, VS Code, Jupyter Notebook, Google Colab

CERTIFICATIONS:
- IBM: Python for Data Science (Nov 2023)
- Coursera: Programming for Everybody - Python (Dec 2023)
- Infosys: DBMS (May 2024)
- Infosys: HTML5, CSS3 & JavaScript (May 2024)

OUTPUT: 3 files — index.html, css/style.css, js/main.js
```

---

## ✏️ Customization Tips

- **Add profile photo**: Replace the `.hero-avatar` div with an `<img>` tag
- **Add more projects**: Duplicate `.project-card` in index.html
- **Change accent color**: Edit `--accent` in `:root` in style.css
- **Add resume download**: Add `<a href="assets/resume/adarsh_resume.pdf" download>Download Resume</a>` in the hero section
