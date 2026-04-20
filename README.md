<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Portfolio | Your Name</title>
  <style>
    :root {
      --bg: #0b0b0b;
      --fg: #f5f5f5;
      --muted: #bdbdbd;
      --accent: #ffffff;
      --border: #2b2b2b;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: "Inter", system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--fg);
      line-height: 1.6;
    }
    header {
      position: sticky;
      top: 0;
      background: rgba(11,11,11,0.9);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
      z-index: 10;
    }
    nav {
      max-width: 1100px;
      margin: auto;
      display: flex;
      justify-content: space-between;
      padding: 1rem 1.5rem;
      align-items: center;
    }
    nav a {
      color: var(--fg);
      text-decoration: none;
      margin-left: 1rem;
      font-size: 0.95rem;
    }
    nav a:hover { opacity: 0.7; }

    .container { max-width: 1100px; margin: auto; padding: 4rem 1.5rem; }
    .hero { display: grid; gap: 2rem; align-items: center; min-height: 70vh; }
    h1 { font-size: clamp(2.5rem, 4vw, 4rem); }
    p { color: var(--muted); }

    .btn-group { display: flex; gap: 1rem; flex-wrap: wrap; margin-top: 2rem; }
    .btn {
      border: 1px solid var(--fg);
      background: transparent;
      color: var(--fg);
      padding: 0.75rem 1.4rem;
      border-radius: 999px;
      cursor: pointer;
      transition: all 0.2s ease;
      font-weight: 600;
    }
    .btn:hover { background: var(--fg); color: var(--bg); }

    section { padding: 4rem 0; border-top: 1px solid var(--border); }
    .grid { display: grid; gap: 1.5rem; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); }
    .card {
      padding: 1.5rem;
      border: 1px solid var(--border);
      border-radius: 16px;
      background: #111;
    }
    footer { text-align: center; padding: 2rem; color: var(--muted); border-top: 1px solid var(--border); }
    a.inline { color: var(--fg); }
  </style>
</head>
<body>
  <header>
    <nav>
      <strong>Your Name</strong>
      <div>
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
        <a href="#skills">Skills</a>
        <a href="#contact">Contact</a>
      </div>
    </nav>
  </header>

  <main>
    <section class="container hero" id="home">
      <div>
        <h1>Hi, I’m Your Name — <br/>a Creative Developer.</h1>
        <p>I build clean, fast, and elegant web experiences.</p>
        <div class="btn-group">
          <button class="btn" onclick="scrollToSection('projects')">View Projects</button>
          <button class="btn" onclick="scrollToSection('contact')">Contact Me</button>
          <a class="btn" href="resume.pdf" download>Download Résumé</a>
        </div>
      </div>
    </section>

    <section class="container" id="about">
      <h2>About</h2>
      <p>Short intro about you. Focus on your skills, goals, and what you build.</p>
    </section>

    <section class="container" id="projects">
      <h2>Projects</h2>
      <div class="grid">
        <div class="card">
          <h3>Project One</h3>
          <p>Brief description of what it does.</p>
        </div>
        <div class="card">
          <h3>Project Two</h3>
          <p>Brief description of what it does.</p>
        </div>
        <div class="card">
          <h3>Project Three</h3>
          <p>Brief description of what it does.</p>
        </div>
      </div>
    </section>

    <section class="container" id="skills">
      <h2>Skills</h2>
      <div class="grid">
        <div class="card">HTML / CSS</div>
        <div class="card">JavaScript</div>
        <div class="card">UI Design</div>
        <div class="card">Git / GitHub</div>
      </div>
    </section>

    <section class="container" id="contact">
      <h2>Contact</h2>
      <p>Email: <a class="inline" href="mailto:you@example.com">you@example.com</a></p>
      <p>LinkedIn: <a class="inline" href="#">Your Profile</a></p>
      <p>GitHub: <a class="inline" href="#">Your Profile</a></p>
    </section>
  </main>

  <footer>© 2026 Your Name. All rights reserved.</footer>

  <script>
    function scrollToSection(id) {
      document.getElementById(id).scrollIntoView({ behavior: "smooth" });
    }
  </script>
</body>
</html>
