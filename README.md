<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Robert [Last Name] — Resume</title>
  <style>
    :root {
      --primary: #222;
      --secondary: #555;
      --accent: #007acc;
      --bg: #fff;
      --border: #e5e5e5;
    }

    body {
      font-family: "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      color: var(--primary);
      background: var(--bg);
      margin: 0 auto;
      max-width: 900px;
      padding: 2rem 2.5rem;
      line-height: 1.6;
    }

    header {
      display: flex;
      align-items: center;
      gap: 1.5rem;
      margin-bottom: 2rem;
    }

    header img {
      border-radius: 50%;
      width: 120px;
      height: 120px;
      object-fit: cover;
      border: 2px solid var(--border);
    }

    .intro {
      flex: 1;
    }

    .intro h1 {
      margin: 0;
      font-size: 2rem;
      font-weight: 700;
    }

    .intro h2 {
      margin: 0.3rem 0 0.8rem;
      color: var(--secondary);
      font-weight: 400;
      font-size: 1.1rem;
    }

    .contact a {
      color: var(--accent);
      text-decoration: none;
      margin-right: 1rem;
    }

    .contact a:hover {
      text-decoration: underline;
    }

    hr {
      border: none;
      border-top: 1px solid var(--border);
      margin: 2rem 0;
    }

    section {
      margin-bottom: 1.8rem;
    }

    .section-title {
      font-size: 1.3rem;
      font-weight: 600;
      border-bottom: 2px solid var(--border);
      margin-bottom: 0.7rem;
      padding-bottom: 0.2rem;
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    .skills-list,
    .languages-list,
    .interests-list {
      list-style: none;
      padding: 0;
      display: flex;
      flex-wrap: wrap;
      gap: 0.6rem;
    }

    .skills-list li,
    .languages-list li,
    .interests-list li {
      background: #f3f3f3;
      padding: 0.35rem 0.7rem;
      border-radius: 5px;
      font-size: 0.9rem;
    }

    .job {
      margin-bottom: 1.2rem;
    }

    .job-title {
      font-weight: 600;
    }

    .job-meta {
      font-size: 0.9rem;
      color: var(--secondary);
      margin-bottom: 0.3rem;
    }

    ul {
      margin: 0.4rem 0 0.8rem 1.2rem;
    }

    @media print {
      a {
        color: black;
      }
      body {
        padding: 0;
      }
      header img {
        width: 90px;
        height: 90px;
      }
    }
  </style>
</head>
<body>

  <header>
    <img src="profile.jpg" alt="Robert Headshot" />
    <div class="intro">
      <h1>Robert [Last Name]</h1>
      <h2>Software Engineer | Full-Stack Developer</h2>
      <div class="contact">
        📍 San Francisco, CA • ✉️ <a href="mailto:robert@email.com">robert@email.com</a><br>
        🔗 <a href="https://linkedin.com/in/robert">LinkedIn</a> • <a href="https://github.com/robert">GitHub</a>
      </div>
    </div>
  </header>

  <section>
    <div class="section-title">Profile</div>
    <p>
      Passionate and results-oriented software engineer with experience in developing scalable web applications, automating workflows, and improving user experiences. Skilled in modern frameworks, cloud systems, and agile collaboration.
    </p>
  </section>

  <section>
    <div class="section-title">Skills</div>
    <ul class="skills-list">
      <li>JavaScript (ES6+)</li>
      <li>TypeScript</li>
      <li>React / Next.js</li>
      <li>Node.js / Express</li>
      <li>Python / Django</li>
      <li>REST APIs</li>
      <li>SQL / MongoDB</li>
      <li>Git / Docker</li>
      <li>AWS / Vercel</li>
    </ul>
  </section>

  <section>
    <div class="section-title">Experience</div>

    <div class="job">
      <div class="job-title">Software Engineer</div>
      <div class="job-meta">Acme Corp | Remote | 2023 – Present</div>
      <ul>
        <li>Developed and maintained internal dashboards with React and Node.js, increasing operational efficiency by 30%.</li>
        <li>Implemented CI/CD pipelines on GitHub Actions and AWS, cutting deployment time by 40%.</li>
      </ul>
    </div>

    <div class="job">
      <div class="job-title">Full-Stack Developer</div>
      <div class="job-meta">TechLabs | San Francisco, CA | 2021 – 2023</div>
      <ul>
        <li>Created RESTful APIs and front-end interfaces using TypeScript and Next.js.</li>
        <li>Improved API response times by 20% through database indexing and query optimization.</li>
      </ul>
    </div>
  </section>

  <section>
    <div class="section-title">Projects</div>
    <div class="job">
      <div class="job-title">Personal Portfolio</div>
      <div class="job-meta"><a href="https://robert.github.io">robert.github.io</a></div>
      <ul>
        <li>Developed a responsive, modern portfolio using React and GitHub Pages.</li>
        <li>Showcases professional experience, projects, and achievements in a single-page layout.</li>
      </ul>
    </div>
  </section>

  <section>
    <div class="section-title">Education</div>
    <p><strong>B.S. in Computer Science</strong> — University of California, Berkeley (2021)</p>
  </section>

  <section>
    <div class="section-title">Certifications</div>
    <p>• AWS Certified Developer – Associate (2024)</p>
    <p>• Google Cloud Fundamentals (2023)</p>
  </section>

  <section>
    <div class="section-title">Languages</div>
    <ul class="languages-list">
      <li>English (Fluent)</li>
      <li>Spanish (Intermediate)</li>
    </ul>
  </section>

  <section>
    <div class="section-title">Interests</div>
    <ul class="interests-list">
      <li>Open-source contribution</li>
      <li>Machine learning</li>
      <li>UI/UX design</li>
      <li>Cycling</li>
    </ul>
  </section>

</body>
</html>


