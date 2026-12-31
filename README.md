# mm
Webtest

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Personal Website</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background: #f5f7fb;
      color: #243047;
      line-height: 1.7;
    }

    header {
      background: #172554;
      color: white;
      padding: 22px 8%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
    }

    header h2 { font-size: 22px; }

    nav a {
      color: white;
      text-decoration: none;
      margin-left: 18px;
    }

    .hero {
      text-align: center;
      padding: 100px 20px;
      background: linear-gradient(135deg, #dbeafe, #eff6ff);
    }

    .hero h1 {
      font-size: clamp(36px, 6vw, 56px);
      margin-bottom: 15px;
      color: #172554;
    }

    .hero p {
      font-size: 19px;
      max-width: 600px;
      margin: auto;
    }

    .button {
      display: inline-block;
      margin-top: 25px;
      background: #2563eb;
      color: white;
      padding: 12px 25px;
      border-radius: 8px;
      text-decoration: none;
    }

    section {
      max-width: 850px;
      margin: auto;
      padding: 65px 25px;
    }

    section h2 {
      font-size: 30px;
      margin-bottom: 18px;
      color: #172554;
    }

    .skills {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 20px;
    }

    .skills span {
      background: #dbeafe;
      color: #1e40af;
      padding: 9px 16px;
      border-radius: 20px;
    }

    footer {
      background: #172554;
      color: white;
      text-align: center;
      padding: 25px;
    }
  </style>
</head>

<body>

  <header>
    <h2>My Website</h2>
    <nav>
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <div class="hero">
    <h1>Hello, I'm Your Name!</h1>
    <p>
      Welcome to my personal website.
      I'm happy to share my journey, interests
      and projects with you.
    </p>
    <a class="button" href="#about">Discover More</a>
  </div>

  <section id="about">
    <h2>About Me</h2>
    <p>
      Hello! I'm a curious and motivated person
      who enjoys learning new things, exploring
      new ideas and developing new skills.
      This website is where I share a little
      about myself and my journey.
    </p>
  </section>

  <section id="skills">
    <h2>My Interests & Skills</h2>
    <p>Here are some of the things I enjoy:</p>
    <div class="skills">
      <span>Technology</span>
      <span>Learning</span>
      <span>Creativity</span>
      <span>Travel</span>
      <span>Personal Growth</span>
    </div>
  </section>

  <section id="contact">
    <h2>Contact Me</h2>
    <p>I'd love to hear from you!</p>
    <a class="button"
       href="mailto:your-email@example.com">
       Send Me an Email
    </a>
  </section>

  <footer>
    <p>© 2026 My Personal Website. All rights reserved.</p>
  </footer>

</body>
</html>
