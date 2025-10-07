<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project 2 Part 1 – Zume Resume Builder</h1>
<p> Prajwal Sallapalli - xx6674 <br/> Yash Yadav - er2095 <br/> Sai sanjay Reddy Mettu - ae8315 <br/> Siddhartha Jenakula - hg8409 <p/>
<p>Welcome to the documentation for <strong>Project 2 Part 1</strong>, where we develop and document a static website for <strong>Zume</strong>, a resume builder platform that allows users to easily create, preview, and download professional resumes using pre-built templates. This static project will later be deployed using AWS EC2 (Part 2) and AWS S3 (Part 3).</p>
<hr>
<h2>🌐 Project Summary</h2>
<p>Zume is a responsive, mobile-friendly resume builder that integrates <strong>HTML</strong>, <strong>CSS</strong>, <strong>JavaScript</strong>, <strong>Bootstrap</strong>, and <strong>ReactJS</strong>. It features a clean UI, a sign-in form with dynamic account creation, and downloadable resume previews.</p>
<hr>
<h2>🔧 Pages Included</h2>
<h3>🏠 Home Page</h3>
<ul>
<li>
<p>Hero section with overview of Zume</p>
</li>
<li>
<p>Uses Bootstrap grid and responsive navbar</p>
</li>
<li>
<p>Features template previews and CTA buttons</p>
</li>
</ul>
<p><img width="1129" height="777" alt="zume" src="https://github.com/user-attachments/assets/5ede6e82-ee71-4b83-a632-a1add34eb8be" /></p>
<h3>ℹ️ About Page</h3>
<ul>
<li>
<p>Overview of resume builder features</p>
</li>
<li>
<p>Responsive layout with images and card components</p>
</li>
<li>
<p>Styled with CSS box model and floating divs</p>
</li>
</ul>
<h3>📬 Contact Page</h3>
<ul>
<li>
<p>Includes contact form (name, email, message)</p>
</li>
<li>
<p>Validated using JavaScript</p>
</li>
<li>
<p>Includes location map and social links</p>
</li>
</ul>
<h3>🔐 Sign In Page (ReactJS)</h3>
<ul>
<li>
<p>Minimal static HTML + dynamic React components</p>
</li>
<li>
<p>Uses state to toggle between login and account creation</p>
</li>
<li>
<p>Login credentials auto-filled after account creation form is submitted</p>
</li>
</ul>
<p>
<img width="726" height="730" alt="Screenshot 2025-10-04 212458" src="https://github.com/user-attachments/assets/07895329-1faa-41f0-a7d4-7a431f4bef7e" />

</p>
<hr>
<h2>⚙️ Technologies Used</h2>

Tech | Purpose
-- | --
HTML5 | Page structure
CSS3 | Custom styling and layout (box model)
JavaScript | Form validation and interactions
Bootstrap | Responsive design, navbar collapse
ReactJS | Dynamic login/signup form


<hr>
<h2>🎯 JavaScript Interactions</h2>
<h3>✅ 1. Responsive Navbar</h3>
<ul>
<li>
<p>Bootstrap collapse class</p>
</li>
<li>
<p>Automatically switches to hamburger on small screens</p>
</li>
</ul>
<h3>✅ 2. Contact Form Validation</h3>
<ul>
<li>
<p>JS checks for valid email, required fields</p>
</li>
<li>
<p>Displays inline validation errors</p>
</li>
</ul>
<hr>
<h2>🎨 CSS Highlights</h2>
<ul>
<li>
<p>Custom styles on all pages</p>
</li>
<li>
<p>Box model usage with padding, borders, float positioning</p>
</li>
<li>
<p>Right-floating testimonials box</p>
</li>
<li>
<p>Responsive layout using flex and grid</p>
</li>
</ul>
<hr>
<h2>🧪 React Sign-In Logic</h2>
<ul>
<li>
<p>Uses React <code inline="">useState</code> to manage form inputs</p>
</li>
<li>
<p><code inline="">create account</code> toggles a second form dynamically</p>
</li>
<li>
<p>On submit, state updates login values and hides registration form</p>
</li>
</ul>
<p>
<img width="1640" height="913" alt="Screenshot 2025-10-04 212521" src="https://github.com/user-attachments/assets/cb7db22b-3bb9-406a-92a8-9047ff9aad57" /><br>
<img width="1278" height="922" alt="Screenshot 2025-10-04 212542" src="https://github.com/user-attachments/assets/de689f31-4d5a-4a24-8ce6-881d46c52cb8" />

</p>
<hr>
<h2>📁 Project Structure</h2>
<pre><code>resume-builder/
├── backend/                 # Node.js + Express backend (for full stack)
├── frontend/                # Static frontend content
│   ├── index.html
│   ├── about.html
│   ├── contact.html
│   ├── signin.html
│   ├── /css/
│   ├── /js/
│   └── /react/
└── .github/workflows/       # GitHub Actions for CI/CD
</code></pre>
<hr>
<h2>✅ Completed for Part 1</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Home, About, Contact pages built</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Bootstrap navbar + responsive layout</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> JavaScript form validation + interaction</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> ReactJS dynamic login/signup form</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Responsive, styled design using CSS box model</p>
</li>
</ul>
<hr>
<h2>📌 Next Steps</h2>
<ul>
<li>
<p>📦 Part 2: Deploy to EC2 using Docker + Apache</p>
</li>
<li>
<p>☁️ Part 3: Deploy to S3 and document hosting &amp; cost</p>
</li>
<li>
<p>📹 Record YouTube video walkthrough</p>
</li>
<li>
<p>🗂 Add DockerContainer folder to repo for Part 2</p>
</li>
<li>
<p>📄 Create GitHub Wiki pages: Special Issues, Docker, S3 Setup</p>
</li>
</ul>
<hr>
<blockquote>
<p>For EC2 and S3 deployment instructions, see Part 2 and Part 3 in the GitHub Wiki.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project 2 Part 1 – Zume Resume Builder</h1>
<p>Welcome to the documentation for <strong>Project 2 Part 1</strong>, where we develop and document a static website for <strong>Zume</strong>, a resume builder platform that allows users to easily create, preview, and download professional resumes using pre-built templates. This static project will later be deployed using AWS EC2 (Part 2) and AWS S3 (Part 3).</p>
<hr>
<h2>🌐 Project Summary</h2>
<p>Zume is a responsive, mobile-friendly resume builder that integrates <strong>HTML</strong>, <strong>CSS</strong>, <strong>JavaScript</strong>, <strong>Bootstrap</strong>, and <strong>ReactJS</strong>. It features a clean UI, a sign-in form with dynamic account creation, and downloadable resume previews.</p>
<hr>
<h2>🔧 Pages Included</h2>
<h3>🏠 Home Page</h3>
<ul>
<li>
<p>Hero section with overview of Zume</p>
</li>
<li>
<p>Uses Bootstrap grid and responsive navbar</p>
</li>
<li>
<p>Features template previews and CTA buttons</p>
</li>
</ul>
<h3>ℹ️ About Page</h3>
<ul>
<li>
<p>Overview of resume builder features</p>
</li>
<li>
<p>Responsive layout with images and card components</p>
</li>
<li>
<p>Styled with CSS box model and floating divs</p>
</li>
</ul>
<h3>📬 Contact Page</h3>
<ul>
<li>
<p>Includes contact form (name, email, message)</p>
</li>
<li>
<p>Validated using JavaScript</p>
</li>
<li>
<p>Includes location map and social links</p>
</li>
</ul>
<h3>🔐 Sign In Page (ReactJS)</h3>
<ul>
<li>
<p>Minimal static HTML + dynamic React components</p>
</li>
<li>
<p>Uses state to toggle between login and account creation</p>
</li>
<li>
<p>Login credentials auto-filled after account creation form is submitted</p>
</li>
</ul>
<hr>
<h2>⚙️ Technologies Used</h2>

Tech | Purpose
-- | --
HTML5 | Page structure
CSS3 | Custom styling and layout (box model)
JavaScript | Form validation and interactions
Bootstrap | Responsive design, navbar collapse
ReactJS | Dynamic login/signup form


<hr>
<h2>🎯 JavaScript Interactions</h2>
<h3>✅ 1. Responsive Navbar</h3>
<ul>
<li>
<p>Bootstrap collapse class</p>
</li>
<li>
<p>Automatically switches to hamburger on small screens</p>
</li>
</ul>
<h3>✅ 2. Contact Form Validation</h3>
<ul>
<li>
<p>JS checks for valid email, required fields</p>
</li>
<li>
<p>Displays inline validation errors</p>
</li>
</ul>
<hr>
<h2>🎨 CSS Highlights</h2>
<ul>
<li>
<p>Custom styles on all pages</p>
</li>
<li>
<p>Box model usage with padding, borders, float positioning</p>
</li>
<li>
<p>Right-floating testimonials box</p>
</li>
<li>
<p>Responsive layout using flex and grid</p>
</li>
</ul>
<hr>
<h2>🧪 React Sign-In Logic</h2>
<ul>
<li>
<p>Uses React <code inline="">useState</code> to manage form inputs</p>
</li>
<li>
<p><code inline="">create account</code> toggles a second form dynamically</p>
</li>
<li>
<p>On submit, state updates login values and hides registration form</p>
</li>
</ul>
<hr>
<h2>📁 Project Structure</h2>
<pre><code>resume-builder/
├── backend/                 # Node.js + Express backend (for full stack)
├── frontend/                # Static frontend content
│   ├── index.html
│   ├── about.html
│   ├── contact.html
│   ├── signin.html
│   ├── /css/
│   ├── /js/
│   └── /react/
└── .github/workflows/       # GitHub Actions for CI/CD
</code></pre>
<hr>
<h2>✅ Completed for Part 1</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Home, About, Contact pages built</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Bootstrap navbar + responsive layout</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> JavaScript form validation + interaction</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> ReactJS dynamic login/signup form</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" checked="" disabled=""> Responsive, styled design using CSS box model</p>
</li>
</ul>
<hr>
<h2>📌 Next Steps</h2>
<ul>
<li>
<p>📦 Part 2: Deploy to EC2 using Docker + Apache</p>
</li>
<li>
<p>☁️ Part 3: Deploy to S3 and document hosting &amp; cost</p>
</li>
<li>
<p>📹 Record YouTube video walkthrough</p>
</li>
<li>
<p>🗂 Add DockerContainer folder to repo for Part 2</p>
</li>
<li>
<p>📄 Create GitHub Wiki pages: Special Issues, Docker, S3 Setup</p>
</li>
</ul>
<hr>
<blockquote>
<p>For EC2 and S3 deployment instructions, see Part 2 and Part 3 in the GitHub Wiki.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>``
![alt](url)