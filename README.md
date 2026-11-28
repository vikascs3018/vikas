<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Your Name | AI/ML Developer</title>
  </head>
  <body>
    <header>
      <h1>Vikas CS</h1>
      <p>Final-year BCA (AI/ML) · Bengaluru</p>
    </header>
    <main>
      <section>
        <h2>About me</h2>
        <p>
          I build machine learning models and I'm learning to ship them as web
          apps.
        </p>
      </section>
      <section>
        <h2>Skills</h2>
        <ul>
          <li>Python, pandas, scikit-learn</li>
          <li>HTML (since today!)</li>
        </ul>
      </section>
      <section>
        <h2>Projects</h2>
        <a
          href="https://github.com/<username>"
          target="
          blank"
          >My GitHub</a
        >
        _
      </section>
    </main>
    <footer>© 2026 Asha Rao</footer>
  </body>
</html>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Body */
body {
    font-family: Arial, sans-serif;
    background-color: #0f172a;
    color: #f8fafc;
    line-height: 1.7;
}

/* Header */
header {
    text-align: center;
    padding: 70px 20px;
    background: linear-gradient(135deg, #1e293b, #312e81);
}

header h1 {
    font-size: 42px;
    color: #38bdf8;
    margin-bottom: 10px;
}

header p {
    font-size: 18px;
    color: #cbd5e1;
}

/* Main */
main {
    max-width: 850px;
    margin: 40px auto;
    padding: 0 20px;
}

/* Sections */
section {
    background-color: #1e293b;
    padding: 30px;
    margin-bottom: 25px;
    border-radius: 12px;
    border: 1px solid #334155;
    transition: 0.3s;
}

section:hover {
    transform: translateY(-5px);
    border-color: #38bdf8;
}

section h2 {
    color: #38bdf8;
    margin-bottom: 15px;
    font-size: 24px;
}

section p {
    color: #cbd5e1;
}

section ul {
    padding-left: 25px;
    color: #cbd5e1;
}

/* GitHub Link */
a {
    display: inline-block;
    margin-top: 15px;
    padding: 10px 20px;
    background-color: #0284c7;
    color: white;
    text-decoration: none;
    border-radius: 6px;
    transition: 0.3s;
}

a:hover {
    background-color: #0369a1;
}

/* Footer */
footer {
    text-align: center;
    padding: 25px;
    color: #94a3b8;
    border-top: 1px solid #334155;
}

/* Mobile Responsive */
@media (max-width: 600px) {
    header h1 {
        font-size: 32px;
    }

    section {
        padding: 20px;
    }
}
