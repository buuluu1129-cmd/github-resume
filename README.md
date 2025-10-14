<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Bat-Erdene Zorigtbaatar — Resume</title>
  <style>
    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      margin: 0;
      padding: 1rem 2rem;
      color: #333;
      line-height: 1.6;
    }
    header {
      display: flex;
      align-items: center;
      margin-bottom: 2rem;
    }
    header img {
      border-radius: 50%;
      width: 120px;
      height: 120px;
      object-fit: cover;
      margin-right: 1.5rem;
    }
    header .intro {
      flex: 1;
    }
    header .intro h1 {
      margin: 0;
      font-size: 2rem;
    }
    header .intro h2 {
      margin: 0.2rem 0;
      font-size: 1.2rem;
      color: #666;
    }
    header .intro .contact {
      font-size: 0.9rem;
      color: #555;
    }
    hr {
      border: none;
      border-top: 1px solid #ddd;
      margin: 2rem 0;
    }
    section {
      margin-bottom: 2rem;
    }
    .section-title {
      font-size: 1.3rem;
      margin-bottom: 0.5rem;
      border-bottom: 1px solid #ccc;
      padding-bottom: 0.3rem;
    }
    .job, .project, .award {
      margin-bottom: 1.2rem;
    }
    .job-title {
      font-weight: bold;
    }
    .job-meta {
      font-size: 0.9rem;
      color: #666;
      margin-bottom: 0.3rem;
    }
    .job ul {
      margin: 0.4rem 0 0.8rem 1.2rem;
    }
    .skills-list, .languages-list, .interests-list {
      list-style: none;
      padding: 0;
      display: flex;
      flex-wrap: wrap;
      gap: 0.8rem;
    }
    .skills-list li, .languages-list li, .interests-list li {
      background: #f0f0f0;
      padding: 0.3rem 0.6rem;
      border-radius: 4px;
    }
    @media print {
      /* hide anything you don’t want in print mode, adjust margins */
      header img { width: 90px; height: 90px; }
    }
  </style>
</head>
<body>
  <header>
    <img src="profile.jpg" alt="Your Name Photo" />
    <div class="intro">
      <h1>Your Name</h1>
      <h2>Your Title / Specialization</h2>
      <div class="contact">
        City, Country • your.email@example.com • +XX XXXX XXXX  
        <br />
        <a href="https://linkedin.com/in/yourprofile">LinkedIn</a> • <a href="https://github.com/yourusername">GitHub</a>
      </div>
    </div>
  </header>

  <section>
    <div class="section-title">Profile</div>
    <p>
      A concise 2–3 sentence summary highlighting your core strengths, years of experience, domain expertise, and the impact you deliver.
    </p>
  </section>

  <section>
    <div class="section-title">Skills</div>
    <ul class="skills-list">
      <li>HTML5 / CSS3 / Sass</li>
      <li>JavaScript / TypeScript</li>
      <li>React / Node.js</li>
      <li>REST / GraphQL</li>
      <li>Git / GitHub</li>
      <li>Unit Testing</li>
    </ul>
  </section>

  <section>
    <div class="section-title">Certifications</div>
    <div class="cert">
      <strong>Certified Web Professional</strong> — WebCert Institute, 2023  
    </div>
    <div class="cert">
      <strong>Google Analytics Individual Qualification</strong> — Google, 2022  
    </div>
  </section>

  <section>
    <div class="section-title">Languages</div>
    <ul class="languages-list">
      <li>English — Native</li>
      <li>Mandarin — Professional</li>
    </ul>
  </section>

  <section>
    <div class="section-title">Interests</div>
    <ul class="interests-list">
      <li>Running</li>
      <li>Coffee</li>
      <li>Games</li>
      <li>Photography</li>
    </ul>
  </section>

  <section>
    <div class="section-title">Experience</div>
    <div class="job">
      <div class="job-title">Senior Front-End Engineer (Full-time)</div>
      <div class="job-meta">Acme Corp • San Francisco, CA • 2022 – Present</div>
      <ul>
        <li>Led redesign of the customer dashboard (React + TypeScript), improving task completion time by 28%.</li>
        <li>Introduced a shared component library and accessibility guidelines, reducing UI defects by 40%.</li>
        <li>Mentored 4 developers; established CI checks for performance budgets and a11y.</li>
      </ul>
    </div>
    <div class="job">
      <div class="job-title">Front-End Engineer</div>
      <div class="job-meta">StartupXYZ • Remote • 2020 – 2022</div>
      <ul>
        <li>Built a real-time analytics console using Next.js and WebSockets; brought page TTI below 1.5s.</li>
        <li>Collaborated with designers to add dark mode and theming; boosted retention by 12%.</li>
      </ul>
    </div>
    <div class="job">
      <div class="job-title">Web Developer (Intern)</div>
      <div class="job-meta">Bright Agency • Taipei • 2019 – 2020</div>
      <ul>
        <li>Prototyped marketing microsites and A/B tests; improved CTR by 9%.</li>
      </ul>
    </div>
  </section>

  <section>
    <div class="section-title">Projects</div>
    <div class="project">
      <strong>Open-Source UI Kit</strong> — <a href="https://github.com/yourusername/ui-kit">github.com/yourusername/ui-kit</a>  
      <br />
      TypeScript, Storybook  
      <ul>
        <li>Reusable, accessible components with 2k+ weekly downloads.</li>
        <li>Set up visual regression tests and theming tokens.</li>
      </ul>
    </div>
    <div class="project">
      <strong>Personal Portfolio</strong> — <a href="https://yourname.dev">yourname.dev</a>  
      <br />
      Next.js, MDX  
      <ul>
        <li>Showcases case studies and writing; Lighthouse 100/100/100/100.</li>
      </ul>
    </div>
  </section>

  <section>
    <div class="section-title">Education</div>
    <div class="edu">
      <strong>B.S. in Computer Science</strong> — Asia University, Taichung, 2016 – 2020  
      <br />
      Graduated with Honors; Chair of Coding Club
    </div>
  </section>

  <section>
    <div class="section-title">Awards</div>
    <div class="award">
      <strong>Winner – Hackathon 2023</strong>  
      Best UX Solution among 120+ teams.
    </div>
  </section>
</body>
</html>


