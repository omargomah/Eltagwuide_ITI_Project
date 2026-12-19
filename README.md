<div align="center">

<img src="Images/Logo.png" alt="Eltagwuide logo" width="160"/>

# Eltagwuide — منصة تعلّم التجويد

**An Arabic, front-end-only web app for learning Tajweed: five structured lessons, auto-graded quizzes, student accounts, and an admin dashboard.**

موقع تعليمي باللغة العربية لتعلّم أحكام التجويد بشكل سريع وبأقل مجهود — دروس منظمة، اختبارات تفاعلية، تسجيل دخول وحساب جديد، ولوحة تحكم للمشرف.

![HTML](https://img.shields.io/badge/HTML5-62.5%25-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-22.1%25-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-15.4%25-F7DF1E?logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-CDN-FF6384?logo=chartdotjs&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype-orange)

</div>

---

## 📑 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Lesson Curriculum](#-lesson-curriculum)
- [Pages Overview](#-pages-overview)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Demo Account](#-demo-account)
- [How It Works](#-how-it-works)
- [Data Files (JSON)](#-data-files-json)
- [Known Issues & Limitations](#-known-issues--limitations)
- [Roadmap](#-roadmap)
- [Project Timeline](#-project-timeline)
- [Team](#-team)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## 📖 About the Project

**Eltagwuide** (التجويد) is an ITI project: a static website that teaches the core rules of **Tajweed**, the rules for correct Quran recitation, in Arabic. Students can create an account, log in, read lessons, test themselves with quizzes graded right away, and mark lessons as finished. An admin page lets a teacher draft new lessons and see student statistics.

The whole app runs in the browser with **HTML, CSS, and vanilla JavaScript**. There is no backend. Data such as users, top students, and countries comes from local JSON files, and the login session is stored in `localStorage`.

---

## ✨ Features

### 👨‍🎓 For students
- **Account flow.** Sign up, log in, and log out, with validation and clear Arabic error messages.
- **Five Tajweed lessons** with definitions, rule breakdowns, and Quranic examples.
- **Interactive quizzes** after every lesson (19 multiple-choice questions in total), with an instant score such as `النتيجة: 75.00% (3 من 4)`.
- **"Mark as done" button** (`تم الانتهاء`) on each lesson. It changes to `✓ تم الانتهاء` when clicked.
- **Sidebar navigation** to jump between lessons.
- **Lesson access gate.** The lessons link and the "Start now" button on the Home page only work when you are logged in.

### 🏠 Home page
- Landing hero with a call to action (`أبدا الأن`)
- **Features** (`مميزاتنا`): quality, speed, reading
- **Top Students** (`طلابنا`) table, loaded from `TopStudents.json` (name, score, level, country)
- **Services** (`خدمتنا`): comprehensive lessons, recitation-correction sessions, flexible remote learning, and intensive courses for each level
- **Contact Us** (`اتصل بنا`) section with an email link and social media icons
- Responsive Bootstrap navbar with a mobile toggle

### 🛠️ For admins
- **Add Lesson form** with a title, lesson content, and 3 questions, each with a score from 0 to 20. All fields are validated, and a success alert appears.
- **New Students chart.** A monthly bar chart built with Chart.js.
- **Student table** loaded from `StudentToShowInAdmin.json` (name, country, level).

### 🌐 General
- Arabic interface throughout
- Responsive layout (Bootstrap 5)
- Footer year updates automatically from the current date
- Font Awesome icons and Google Fonts

---

## 📚 Lesson Curriculum

| # | Lesson | Topics covered | Quiz |
|---|--------|----------------|------|
| 1 | **أحكام النون الساكنة والتنوين** | الإظهار الحلقي، الإدغام (بغنة / بغير غنة)، الإقلاب، الإخفاء الحقيقي | 4 questions |
| 2 | **حكم النون والميم المشددتين** | وجوب الغنة بمقدار حركتين | 2 questions |
| 3 | **أحكام الميم الساكنة** | الإخفاء الشفوي، إدغام المثلين الصغير، الإظهار الشفوي | 4 questions |
| 4 | **أحكام اللامات السواكن** | لام الاسم (القمرية والشمسية)، لام الفعل، لام الحرف (هل / بل) | 4 questions |
| 5 | **المدود** | المد الطبيعي، المد الفرعي (المتصل، المنفصل، البدل، العارض للسكون، اللازم وأقسامه)، مد الفرق، اللين، العوض، الصلة، التمكين | 5 questions |

---

## 🗺️ Pages Overview

| Page | File | Script | Purpose |
|------|------|--------|---------|
| Home | `Html/Home.html` | `JS/home.js` | Landing page, features, top students, services, contact |
| Login | `Html/Login.html` | `JS/LoginPage.js` | Checks email and password against `studentsEmailPassword.json` |
| Registration | `Html/Registration.html` | `JS/RegisterPage.js` | Sign-up form: name, country, email, phone, password, confirm password |
| Tajweed Lessons | `Html/TajweedLessons.html` | `JS/TajweedLessons.js` | Lessons, quizzes, mark-as-done |
| Admin | `Html/Admin.html` | `JS/Admin.js` | Add-lesson form, new-students chart, student table |

### User flow

```
Home ──► Registration ──► Home
  │
  ├──► Login ──(valid)──► Home (logged in, id saved in localStorage)
  │                        │
  │                        ├──► Lessons (allowed)
  │                        └──► Logout ──► Login
  │
  └──► Lessons (blocked with an alert until logged in)

Admin.html ── opened directly (not linked from the navbar)
```

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|------------|
| Markup | HTML5 |
| Styling | CSS3, Bootstrap 5 (local copy), normalize.css |
| Scripting | Vanilla JavaScript (ES6+, `fetch`, `async/await`) |
| Charts | [Chart.js](https://www.chartjs.org/) (from the jsDelivr CDN) |
| Icons | Font Awesome (local copy + webfonts) |
| Fonts | Google Fonts (Open Sans, Roboto, Work Sans, Emilys Candy) |
| Data | Static JSON files |
| Session | Browser `localStorage` |

---

## 📁 Project Structure

```
Eltagwuide_ITI_Project/
├── Html/
│   ├── Home.html               # Landing page
│   ├── Login.html              # Login form
│   ├── Registration.html       # Sign-up form
│   ├── TajweedLessons.html     # 5 lessons + quizzes
│   └── Admin.html              # Admin dashboard
│
├── CSS/
│   ├── HomeStyle.css
│   ├── LoginStyle.css
│   ├── RegisterStyle.css
│   ├── TajweedLessons.css
│   ├── Admin.css
│   ├── bootstrap.min.css       # Vendor
│   ├── normalize.css           # Vendor
│   └── all.min.css             # Font Awesome
│
├── JS/
│   ├── home.js                 # Top-students table, login gate, logout
│   ├── LoginPage.js            # Credential check + session
│   ├── RegisterPage.js         # Countries list + form validation
│   ├── TajweedLessons.js       # Quiz grading + mark-as-done
│   ├── Admin.js                # Add-lesson form, chart, student table
│   ├── bootstrap.bundle.min.js # Vendor
│   └── all.min.js              # Font Awesome
│
├── Json/
│   ├── studentsEmailPassword.json   # Demo accounts (id, email, password)
│   ├── TopStudents.json             # Home page leaderboard
│   ├── StudentToShowInAdmin.json    # Admin student table
│   └── countries.json               # Registration country dropdown
│
├── Images/
│   ├── Logo.png
│   └── aboutUs-image.png
│
├── webfonts/                   # Font Awesome font files
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- A modern browser (Chrome, Edge, Firefox, Safari)
- A local static web server (see below)

> ⚠️ **Important:** Don't open the HTML files by double-clicking them. The scripts load JSON with `fetch()` and use **root-relative paths** like `/Html/Login.html` and `/Json/studentsEmailPassword.json`. These only work when the **repository folder is the server root**.

### 1. Clone the repository

```bash
git clone https://github.com/omargomah/Eltagwuide_ITI_Project.git
cd Eltagwuide_ITI_Project
```

### 2. Start a local server from the repo root

**Option A: VS Code Live Server** (easiest)
1. Open the project folder in VS Code.
2. Install the **Live Server** extension.
3. Right-click `Html/Home.html` and choose **Open with Live Server**.

**Option B: Python**
```bash
python -m http.server 8000
```

**Option C: Node.js**
```bash
npx serve .
# or
npx http-server . -p 8000
```

### 3. Open the app

```
http://localhost:8000/Html/Home.html
```

Admin dashboard:

```
http://localhost:8000/Html/Admin.html
```

---

## 🔑 Demo Account

Use this account to try the login flow:

| Email | Password |
|-------|----------|
| `omar@gmail.com` | `12345` |

There are also 49 test accounts, from `student2@example.com` / `password2` to `student50@example.com` / `password50`.

> These are **demo credentials only** and are stored in plain text in a public JSON file. Never use real passwords here.

---

## ⚙️ How It Works

### Authentication (client-side)
1. `LoginPage.js` fetches `Json/studentsEmailPassword.json`.
2. It compares the email and password you entered with each record.
3. On a match, it saves the student `id` to `localStorage` and redirects to Home.
4. If an `id` is already stored, opening the Login page shows *"You are already logged in"* and sends you back to Home.
5. **Logout** removes `id` from `localStorage`.

### Access control on the Home page (`home.js`)
| Action | Not logged in | Logged in |
|--------|---------------|-----------|
| Click **تسجيل دخول** (Login) | Goes to Login | Alert: log out first |
| Click **المحتوى** (Content) | Alert: log in first | Opens lessons |
| Click **أبدا الأن** (Start now) | Alert: sign up or log in | Opens lessons |

### Registration validation (`RegisterPage.js`)
- Fills the country dropdown from `countries.json`
- Checks that all fields are filled in
- Checks that the password and its confirmation match
- Rejects emails that already exist in `studentsEmailPassword.json` (case-insensitive)
- On success, redirects to Home

### Quiz grading (`TajweedLessons.js`)
Each question is a `.question-block` with a `data-correct` attribute that holds the correct answer. When you submit, the script counts correct answers and shows the percentage:

```html
<div class="question-block" data-correct="b">
  <p>كم عدد أحرف الإظهار؟</p>
  <label><input type="radio" name="q2" value="a"> 5</label>
  <label><input type="radio" name="q2" value="b"> 6</label>
  ...
</div>
```

#### Adding a new lesson manually
1. Add a `<li>` to the sidebar in `TajweedLessons.html` that links to `#lessonN`.
2. Add a `<section id="lessonN">` with the lesson content.
3. Add a `<form class="quiz-form">` with `.question-block` items, a submit button, and a `<div class="result">`.
4. Add a `<button class="done-button">`.
The script picks up the new quiz automatically.

---

## 🗄️ Data Files (JSON)

| File | Shape | Used by |
|------|-------|---------|
| `studentsEmailPassword.json` | `[{ "id": 1, "email": "...", "password": "..." }]`, 50 records | Login, Registration (duplicate-email check) |
| `TopStudents.json` | `[{ "name", "degree", "level", "country" }]`, 10 records | Home, Top Students table |
| `StudentToShowInAdmin.json` | `[{ "name", "country", "level" }]`, 10 records | Admin, student table |
| `countries.json` | `["مصر", "السعودية", ...]` | Registration, country dropdown |

> The table columns follow the **key order** in each JSON object, so keep that order the same as the table headers.

---

## 🐞 Known Issues & Limitations

This is a front-end prototype, so these limitations are known and expected:

- **No backend.** Registration doesn't save the new user, and the admin "Add lesson" form only validates and shows a success alert. Nothing is stored.
- **Insecure demo auth.** Passwords are stored in plain text in a public JSON file, and the "session" is just an `id` in `localStorage`.
- **The Admin page has no protection.** Anyone who knows the URL can open it.
- **Lessons are only gated through the Home page.** Opening `TajweedLessons.html` directly skips the login check.
- **Root-relative paths** (`/Html/...`, `/JS/...`, `/Json/...`) break if the site is hosted in a subfolder. For example, GitHub Pages project sites are served under `/Eltagwuide_ITI_Project/`.
- **Admin chart data is hardcoded**, and Chart.js is loaded twice in `Admin.html`.
- In `LoginPage.js`, a failed login calls `form.appendChild()` with no argument, which logs a console error. The error message still shows.
- In the lessons sidebar, the item for lesson 5 (`المدود`) has `data-lesson="4"`.
- Quiz results and lesson-done states reset when you reload the page.
- The `lang` attribute isn't consistent (`en`, `AR`, `ar`) across pages.

---

## 🛣️ Roadmap

- [ ] Backend API (Node.js/Express, ASP.NET, or Flask) with a real database
- [ ] Secure authentication (hashed passwords, JWT or sessions, role-based access for admin)
- [ ] Save registrations, quiz scores, and lesson progress
- [ ] Let the admin create lessons and render them dynamically from the database or JSON
- [ ] Fill the admin chart with real sign-up data
- [ ] Route guard on the Lessons and Admin pages
- [ ] Switch to relative asset paths so the site can be deployed to GitHub Pages
- [ ] Add `lang="ar" dir="rtl"` consistently, plus ARIA labels and keyboard support for quizzes
- [ ] Audio examples of Quranic recitation for each rule
- [ ] Progress bar and certificates on completion
- [ ] Linting (Prettier, ESLint, Stylelint) and a GitHub Actions workflow

---

## 🕒 Project Timeline

| Date | Milestone |
|------|-----------|
| Jul 26, 2025 | Project started, first version of the Login page |
| Jul 27–28, 2025 | Home page built |
| Aug 2, 2025 | Login page completed |
| Aug 3–5, 2025 | Admin page and Home and Login refinements |
| Aug 6, 2025 | Registration page completed |
| Aug 8, 2025 | Lessons (content) page completed, all pages linked |
| Aug 9, 2025 | Contact Us section added |

The project was built with a feature-branch workflow: **12 pull requests** were merged into `main`.

---

## 👥 Team

| Member | GitHub | Main contributions |
|--------|--------|--------------------|
| **Omar Gomaa** | [@omargomah](https://github.com/omargomah) | Home page, Login page, Admin dashboard, page linking, Contact section |
| **Ahmed Elzamly** | [@Ahmed-Elzamly](https://github.com/Ahmed-Elzamly) | Registration page, Tajweed lessons and quizzes page |

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repo.
2. Create a branch: `git checkout -b feature/your-feature`.
3. Commit your changes: `git commit -m "feat: add your feature"`.
4. Push: `git push origin feature/your-feature`.
5. Open a pull request with a clear description and screenshots for any UI change.

Please keep commits small and follow [Conventional Commits](https://www.conventionalcommits.org/).

---

## 📄 License

No license has been chosen yet. If you want to make the project open source, add a `LICENSE` file. [MIT](https://choosealicense.com/licenses/mit/) is a common choice.

---

## 📬 Contact

- 📧 Project email: [Eltajweed@gmail.com](mailto:Eltajweed@gmail.com)
- 🐙 Repository: [github.com/omargomah/Eltagwuide_ITI_Project](https://github.com/omargomah/Eltagwuide_ITI_Project)

<div align="center">

**If you find this project useful, please give it a ⭐**

صُنع بحب لخدمة كتاب الله 🤍

</div>
