
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>K. Vishnu Raj | Assistant Professor & Robotics Researcher</title>

<meta name="description" content="Academic and research portfolio of K. Vishnu Raj, Assistant Professor at Amrita Vishwa Vidyapeetham, working in soft robotics, prosthetics, embedded systems, EMG control and microgrid research.">

<meta name="keywords" content="K Vishnu Raj, Amrita, Assistant Professor, Soft Robotics, Prosthetic Hand, Embedded Systems, EMG, Robotics, Microgrid">

<meta name="author" content="K. Vishnu Raj">

<meta name="theme-color" content="#102b50">

<link rel="canonical" href="https://kitchukvr.github.io/vishnuraj.github.io/">

<style>

/* ================= GLOBAL ================= */

:root {
    --primary: #102b50;
    --secondary: #1d4e89;
    --accent: #3b82f6;
    --background: #f5f7fb;
    --white: #ffffff;
    --text: #263445;
    --muted: #64748b;
    --border: #e2e8f0;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, Helvetica, sans-serif;
}

html {
    scroll-behavior: smooth;
    scroll-padding-top: 85px;
}

body {
    background: var(--background);
    color: var(--text);
    line-height: 1.7;
}

a {
    text-decoration: none;
    color: var(--secondary);
}

.container {
    width: 90%;
    max-width: 1120px;
    margin: auto;
}

section {
    padding: 65px 0;
}

.section-title {
    color: var(--primary);
    font-size: 30px;
    margin-bottom: 10px;
}

.section-subtitle {
    color: var(--muted);
    margin-bottom: 30px;
}

/* ================= NAVIGATION ================= */

header {
    background: var(--primary);
    color: white;
    position: sticky;
    top: 0;
    z-index: 1000;
    box-shadow: 0 3px 12px rgba(0,0,0,.12);
}

nav {
    min-height: 70px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
}

.logo {
    color: white;
    font-size: 21px;
    font-weight: bold;
}

.nav-links {
    display: flex;
    align-items: center;
    list-style: none;
    gap: 20px;
}

.nav-links a {
    color: white;
    font-size: 13px;
    font-weight: bold;
}

.nav-links a:hover {
    color: #93c5fd;
}

.menu-btn {
    display: none;
    background: none;
    color: white;
    border: none;
    font-size: 25px;
    cursor: pointer;
}

/* ================= HERO ================= */

.hero {
    background: linear-gradient(135deg, #102b50, #1d4e89);
    color: white;
    padding: 100px 20px;
}

.hero-content {
    max-width: 900px;
    margin: auto;
    text-align: center;
}

.hero-label {
    color: #bfdbfe;
    letter-spacing: 2px;
    font-size: 13px;
    font-weight: bold;
}

.hero h1 {
    font-size: 48px;
    margin: 15px 0;
}

.hero h3 {
    font-size: 19px;
    font-weight: normal;
    color: #dbeafe;
    margin-bottom: 20px;
}

.hero p {
    font-size: 16px;
    max-width: 780px;
    margin: auto;
    color: #e2e8f0;
}

.hero-buttons {
    margin-top: 30px;
    display: flex;
    justify-content: center;
    gap: 12px;
    flex-wrap: wrap;
}

.btn {
    display: inline-block;
    padding: 11px 24px;
    border-radius: 5px;
    font-weight: bold;
    font-size: 14px;
    transition: .3s;
}

.btn-primary {
    background: white;
    color: var(--primary);
}

.btn-outline {
    border: 1px solid white;
    color: white;
}

.btn:hover {
    transform: translateY(-3px);
}

/* ================= COMMON CARDS ================= */

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 20px;
}

.card {
    background: white;
    padding: 24px;
    border: 1px solid var(--border);
    border-radius: 9px;
    transition: .3s;
}

.card:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 20px rgba(0,0,0,.07);
}

.card h3 {
    color: var(--secondary);
    font-size: 18px;
    margin-bottom: 10px;
}

.card p {
    color: var(--muted);
    font-size: 14px;
}

.tag {
    display: inline-block;
    background: #eaf2ff;
    color: var(--secondary);
    padding: 4px 10px;
    border-radius: 20px;
    font-size: 12px;
    margin: 5px 3px 0 0;
}

/* ================= ABOUT ================= */

.about-box {
    background: white;
    padding: 30px;
    border-radius: 10px;
    border: 1px solid var(--border);
}

.about-box p {
    text-align: justify;
    margin-bottom: 12px;
}

/* ================= EXPERIENCE ================= */

.timeline {
    border-left: 3px solid #bfdbfe;
    padding-left: 25px;
    margin-left: 10px;
}

.timeline-item {
    margin-bottom: 28px;
    position: relative;
}

.timeline-item::before {
    content: "";
    position: absolute;
    left: -34px;
    top: 7px;
    width: 13px;
    height: 13px;
    background: var(--accent);
    border-radius: 50%;
}

.timeline-item h3 {
    color: var(--secondary);
}

.date {
    font-size: 13px;
    color: var(--muted);
    font-weight: bold;
}

/* ================= LINKS ================= */

.profile-links {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    margin-top: 20px;
}

.profile-links a {
    padding: 9px 15px;
    border: 1px solid var(--border);
    background: white;
    border-radius: 5px;
    font-size: 13px;
    font-weight: bold;
}

.profile-links a:hover {
    background: #eaf2ff;
}

/* ================= CONTACT ================= */

.contact-box {
    background: var(--primary);
    color: white;
    padding: 35px;
    border-radius: 10px;
}

.contact-box a {
    color: #bfdbfe;
}

/* ================= FOOTER ================= */

footer {
    background: #0b1f38;
    color: white;
    text-align: center;
    padding: 25px 10px;
    font-size: 13px;
}

footer p {
    margin: 5px 0;
}

.back-top {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: var(--secondary);
    color: white;
    width: 42px;
    height: 42px;
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 20px;
}

/* ================= MOBILE ================= */

@media(max-width: 850px) {

    .menu-btn {
        display: block;
    }

    .nav-links {
        display: none;
        flex-direction: column;
        width: 100%;
        padding: 15px 0;
        align-items: flex-start;
        gap: 15px;
    }

    .nav-links.active {
        display: flex;
    }

    nav {
        flex-wrap: wrap;
        padding: 15px 0;
    }

    .hero {
        padding: 75px 15px;
    }

    .hero h1 {
        font-size: 35px;
    }

    .hero h3 {
        font-size: 16px;
    }

    .section-title {
        font-size: 25px;
    }

    section {
        padding: 48px 0;
    }
}

</style>
</head>

<body>

<!-- ================= NAVIGATION ================= -->

<header>
<div class="container">
<nav>

<a href="#home" class="logo">K. Vishnu Raj</a>

<button class="menu-btn" id="menuBtn"
aria-label="Toggle navigation" aria-expanded="false"
aria-controls="navLinks">&#9776;</button>

<ul class="nav-links" id="navLinks">
<li><a href="#about">About</a></li>
<li><a href="#experience">Experience</a></li>
<li><a href="#research">Research</a></li>
<li><a href="#projects">Projects</a></li>
<li><a href="#teaching">Teaching</a></li>
<li><a href="#publications">Publications</a></li>
<li><a href="#achievements">Achievements</a></li>
<li><a href="#contact">Contact</a></li>
</ul>

</nav>
</div>
</header>

<!-- ================= HERO ================= -->

<section class="hero" id="home">

<div class="hero-content">

<div class="hero-label">
ACADEMIC & RESEARCH PORTFOLIO
</div>

<h1>K. Vishnu Raj</h1>

<h3>
Assistant Professor (OC) | Robotics Researcher |
Electrical & Electronics Engineering
</h3>

<p>
Interdisciplinary researcher working at the intersection of
Physics, Electrical Engineering, Robotics, Embedded Systems,
Artificial Intelligence, and Biomedical Engineering.

Focused on developing intelligent robotic systems,
prosthetic technologies, compliant mechanisms,
and human-centred engineering solutions.
</p>

<div class="hero-buttons">

<a href="#about" class="btn btn-primary">
Explore Profile
</a>

<a href="assets/K_Vishnu_Raj_Academic_CV.pdf"
class="btn btn-outline" target="_blank">
Download Academic CV
</a>

</div>

</div>
</section>

<!-- ================= ABOUT ================= -->

<section id="about">
<div class="container">

<h2 class="section-title">About Me</h2>
<p class="section-subtitle">Academic Profile</p>

<div class="about-box">

<p>
I am an Assistant Professor (OC) in the Department of
Electrical and Electronics Engineering at Amrita School
of Engineering, Amrita Vishwa Vidyapeetham, Bengaluru.
</p>

<p>
My academic and research work focuses on integrating
engineering principles, physics, robotics, embedded systems,
and artificial intelligence to develop innovative technologies
for healthcare, rehabilitation, automation, and intelligent systems.
</p>

<p>
I am currently pursuing my Ph.D. at Amrita Vishwa Vidyapeetham,
Bengaluru Campus. My doctoral research focuses on the design
of a hybrid prosthetic hand using compliant mechanisms
and EMG signal-based control.
</p>

<p>
Beyond research and teaching, I actively contribute to
student innovation, entrepreneurship development,
microgrid research, laboratory activities, and
industry-oriented product development.
</p>

<div class="profile-links">

<a href="https://scholar.google.com/citations?user=n4r7mG4AAAAJ&hl=en&oi=ao" target="_blank" rel="noopener">Google Scholar</a>

<a href="https://orcid.org/0009-0002-6556-7609" target="_blank" rel="noopener">ORCID</a>

<a href="https://github.com/kitchukvr" target="_blank" rel="noopener">GitHub</a>

<a href="https://kitchukvr.github.io/vishnuraj.github.io/" target="_blank" rel="noopener">Portfolio</a>

</div>

</div>
</div>
</section>

<!-- ================= EXPERIENCE ================= -->

<section id="experience">
<div class="container">

<h2 class="section-title">Professional Experience</h2>
<p class="section-subtitle">Academic and Industry Experience</p>

<div class="timeline">

<div class="timeline-item">
<h3>Assistant Professor (OC)</h3>
<p><strong>Department of Electrical & Electronics Engineering</strong></p>
<p>Amrita School of Engineering, Bengaluru</p>
<p class="date">2024 – Present</p>
<p>Teaching, research, academic coordination, student mentoring,
laboratory activities, and interdisciplinary research initiatives.</p>
</div>

<div class="timeline-item">
<h3>Product Development Engineer – R&D</h3>
<p><strong>Sparks Automations, Coimbatore</strong></p>
<p class="date">2020</p>
<p>Embedded product development, prototyping, and engineering R&D.</p>
</div>

<div class="timeline-item">
<h3>Embedded Systems Engineer</h3>
<p><strong>Sparks Automations, Coimbatore</strong></p>
<p class="date">2019</p>
<p>Embedded system development and product integration.</p>
</div>

<div class="timeline-item">
<h3>Embedded Trainee</h3>
<p><strong>Sparks Automations, Coimbatore</strong></p>
<p class="date">2018 – 2019</p>
</div>

</div>
</div>
</section>

<!-- ================= RESEARCH ================= -->

<section id="research">
<div class="container">

<h2 class="section-title">Research Interests</h2>
<p class="section-subtitle">Interdisciplinary Research Areas</p>

<div class="grid">

<div class="card">
<h3>Soft Robotics</h3>
<p>Design of compliant robotic systems, soft actuators,
bio-inspired mechanisms, and adaptive manipulation systems.</p>
</div>

<div class="card">
<h3>Prosthetic and Rehabilitation Robotics</h3>
<p>Hybrid prosthetic hands, tendon-driven actuation,
EMG-based control, and assistive technologies.</p>
</div>

<div class="card">
<h3>Embedded AI and Machine Learning</h3>
<p>Intelligent embedded systems, biosignal processing,
TinyML, and real-time robotic control.</p>
</div>

<div class="card">
<h3>Compliant Mechanisms</h3>
<p>Mechanical design, underactuated systems,
flexible structures, and bio-inspired actuation.</p>
</div>

<div class="card">
<h3>Microgrid and Energy Systems</h3>
<p>Hybrid AC/DC microgrids, renewable energy integration,
smart monitoring, and intelligent energy management.</p>
</div>

<div class="card">
<h3>Additive Manufacturing</h3>
<p>3D printing, mechanical design, rapid prototyping,
and interdisciplinary product development.</p>
</div>

</div>
</div>
</section>

<!-- ================= PROJECTS ================= -->

<section id="projects">
<div class="container">

<h2 class="section-title">Research Projects</h2>
<p class="section-subtitle">Selected Research and Development Activities</p>

<div class="grid">

<div class="card">
<h3>Hybrid Prosthetic Hand</h3>
<p>Development of a prosthetic hand integrating
compliant joints, tendon-driven actuation,
and EMG-based control.</p>
<span class="tag">Soft Robotics</span>
<span class="tag">EMG</span>
<span class="tag">Prosthetics</span>
</div>

<div class="card">
<h3>Compliant Quadruped Leg</h3>
<p>2-DOF tendon-driven compliant robotic leg
with Cosserat-rod-based modelling
and experimental validation.</p>
<span class="tag">Robotics</span>
<span class="tag">Mechanisms</span>
</div>

<div class="card">
<h3>Pneumatic Artificial Muscle Control</h3>
<p>Pressure regulation and embedded control
for pneumatic artificial muscle actuation.</p>
<span class="tag">Embedded Systems</span>
<span class="tag">Actuation</span>
</div>

<div class="card">
<h3>Microgrid Experimental Research</h3>
<p>Supporting experimental planning,
research design, laboratory setup development,
and system-level investigations in microgrids.</p>
<span class="tag">Microgrid</span>
<span class="tag">Energy Systems</span>
</div>

<div class="card">
<h3>Material Degradation Monitoring</h3>
<p>Intelligent monitoring of material degradation
under hygrothermal ageing conditions.</p>
<span class="tag">Sensors</span>
<span class="tag">Monitoring</span>
</div>

</div>
</div>
</section>

<!-- ================= TEACHING ================= -->

<section id="teaching">
<div class="container">

<h2 class="section-title">Teaching Portfolio</h2>
<p class="section-subtitle">Courses Handled</p>

<div class="grid">

<div class="card">
<h3>Introduction to Robotics</h3>
<p>Robot kinematics, dynamics, sensors,
actuators, and robotic systems.</p>
</div>

<div class="card">
<h3>Microcontrollers and Applications</h3>
<p>Microcontroller architecture,
embedded programming, interfacing,
and applications.</p>
</div>

<div class="card">
<h3>C Programming</h3>
<p>Programming fundamentals,
problem solving, and structured programming.</p>
</div>

<div class="card">
<h3>Python Programming with OOP</h3>
<p>Python fundamentals, object-oriented
programming, and laboratory activities.</p>
</div>

<div class="card">
<h3>Database Systems and Programming</h3>
<p>Database design, ER modelling,
SQL, and database programming.</p>
</div>

<div class="card">
<h3>Theory of Computation and Compiler Design</h3>
<p>Formal languages, automata theory,
grammars, and compiler fundamentals.</p>
</div>

<div class="card">
<h3>3D Printing and Design</h3>
<p>Additive manufacturing, CAD concepts,
design for 3D printing, and prototyping.</p>
</div>

<div class="card">
<h3>Open Laboratory</h3>
<p>Hands-on experimentation,
interdisciplinary design, and
project-based learning.</p>
</div>

</div>
</div>
</section>

<!-- ================= PUBLICATIONS ================= -->

<section id="publications">
<div class="container">

<h2 class="section-title">Publications & Research Profiles</h2>
<p class="section-subtitle">Research and Scholarly Contributions</p>

<div class="card">

<h3>Research Publications</h3>

<p>
For the complete and updated list of journal papers,
conference publications, and citation information,
please visit my Google Scholar profile.
</p>

<div class="profile-links">
<a href="https://scholar.google.com/citations?user=n4r7mG4AAAAJ&hl=en&oi=ao" target="_blank" rel="noopener">Google Scholar Profile</a>
<a href="https://orcid.org/0009-0002-6556-7609" target="_blank" rel="noopener">ORCID Researcher Profile</a>
</div>

</div>
</div>
</section>

<!-- ================= PATENTS ================= -->

<section id="patents">
<div class="container">

<h2 class="section-title">Patents & Intellectual Property</h2>

<div class="grid">

<div class="card">
<h3>Pump-Regulated Pressure Control System for Pneumatic Artificial Muscles</h3>
<p>Indian Patent Application No. 202541098186</p>
<p class="date">Filed: 11 October 2025 | Published</p>
</div>

<div class="card">
<h3>Device and Method for Monitoring Degradation of Material Specimens</h3>
<p>Indian Patent Application No. 202641080769</p>
<p class="date">Filed: 30 June 2026 | Published</p>
</div>

</div>
</div>
</section>

<!-- ================= ENTREPRENEURSHIP ================= -->

<section id="innovation">
<div class="container">

<h2 class="section-title">Entrepreneurship & Industry Collaboration</h2>
<p class="section-subtitle">Innovation, Startups and Technical Consultancy</p>

<div class="grid">

<div class="card">
<h3>Entrepreneurship Development</h3>
<p>Contributing to campus Entrepreneurship Development
initiatives in association with the IIT Madras
Entrepreneurship Cell, supporting student innovation
and startup development.</p>
</div>

<div class="card">
<h3>Technical Consultancy</h3>
<p>Providing technical consultancy to product-based
startup companies, particularly in electrical
layout design and engineering planning.</p>
</div>

<div class="card">
<h3>Research Funding Proposals</h3>
<p>Experience in preparing research and innovation
funding proposals for TIDE and DST-related initiatives.</p>
</div>

<div class="card">
<h3>Industry–Academia Collaboration</h3>
<p>Engagement in interdisciplinary product development,
robotics innovation, and academic–industry
research activities.</p>
</div>

</div>
</div>
</section>

<!-- ================= AWARDS ================= -->

<section id="achievements">
<div class="container">

<h2 class="section-title">Awards & Recognition</h2>

<div class="grid">

<div class="card">
<h3>IGNITE 2023</h3>
<p>Best Research Innovation & Entrepreneurship,
Palakkad, for Soft Robotics-Based Prosthetic Hand.</p>
</div>

<div class="card">
<h3>IMTEX 2024</h3>
<p>International Academia Pavilion participation
and Consolidation Award in Robotics.</p>
</div>

</div>
</div>
</section>

<!-- ================= ACADEMIC SERVICE ================= -->

<section id="service">
<div class="container">

<h2 class="section-title">Academic Service & Mentoring</h2>

<div class="grid">

<div class="card">
<h3>Student Mentoring</h3>
<p>Amrita Robotics / ABU-DD Robocon,
Amrita E-Cell, Aavishkara Club,
and Seed Track EDD.</p>
</div>

<div class="card">
<h3>Institutional Responsibilities</h3>
<p>Institution's Innovation Council,
AICTE IDEA Lab Committee,
Aarohan Steering Committee,
and IQAC Criteria 6.</p>
</div>

<div class="card">
<h3>Research Reviewing</h3>
<p>Reviewer for IEEE Robotics and Automation Letters
and robotics-related conference submissions.</p>
</div>

<div class="card">
<h3>Professional Development</h3>
<p>Regular participation in Faculty Development
Programmes, approximately three FDPs annually.
Plenary talks on Embedded Systems and Edge Computing.</p>
</div>

</div>
</div>
</section>

<!-- ================= EDUCATION ================= -->

<section id="education">
<div class="container">

<h2 class="section-title">Education</h2>

<div class="timeline">

<div class="timeline-item">
<h3>Ph.D. – Soft Robotic Prosthetic Systems</h3>
<p>Amrita Vishwa Vidyapeetham, Bengaluru Campus</p>
<p class="date">2022 – Present</p>
</div>

<div class="timeline-item">
<h3>M.Sc. Applied Electronics</h3>
<p>C.M.S. College, Coimbatore</p>
<p class="date">2019</p>
</div>

<div class="timeline-item">
<h3>B.Sc. Information Technology</h3>
<p>Bharathiar University</p>
<p class="date">2019</p>
</div>

<div class="timeline-item">
<h3>B.Sc. Physics</h3>
<p>Government Arts College, Gudalur</p>
<p class="date">2017</p>
</div>

</div>
</div>
</section>

<!-- ================= CONTACT ================= -->

<section id="contact">
<div class="container">

<div class="contact-box">

<h2>Get in Touch</h2>

<p>For academic collaboration, research discussions,
student projects, industry partnerships,
and technical consultancy.</p>

<br>

<p><strong>Institution:</strong>
Amrita School of Engineering, Bengaluru</p>

<p><strong>Department:</strong>
Electrical and Electronics Engineering</p>

<p><strong>Email:</strong>
<a href="mailto:k.vishnu.raj.kvr@gmail.com">
k.vishnu.raj.kvr@gmail.com</a></p>

<p><strong>Phone:</strong> +91 8903265664</p>

<div class="profile-links">

<a href="https://scholar.google.com/citations?user=n4r7mG4AAAAJ&hl=en&oi=ao" target="_blank" rel="noopener">Google Scholar</a>

<a href="https://orcid.org/0009-0002-6556-7609" target="_blank" rel="noopener">ORCID</a>

<a href="https://github.com/kitchukvr" target="_blank" rel="noopener">GitHub</a>

</div>

</div>
</div>
</section>

<!-- ================= FOOTER ================= -->

<footer>

<p><strong>K. Vishnu Raj</strong></p>

<p>Assistant Professor | Researcher | Robotics & Embedded Systems</p>

<p>Amrita School of Engineering, Bengaluru</p>

<p>© <span id="year"></span> K. Vishnu Raj. All Rights Reserved.</p>

</footer>

<a href="#home" class="back-top" aria-label="Back to top">↑</a>

<!-- ================= JAVASCRIPT ================= -->

<script>

const menuBtn = document.getElementById("menuBtn");
const navLinks = document.getElementById("navLinks");

menuBtn.addEventListener("click", function() {
    const expanded = menuBtn.getAttribute("aria-expanded") === "true";
    menuBtn.setAttribute("aria-expanded", String(!expanded));
    navLinks.classList.toggle("active");
});

document.querySelectorAll(".nav-links a").forEach(link => {
    link.addEventListener("click", function() {
        navLinks.classList.remove("active");
        menuBtn.setAttribute("aria-expanded", "false");
    });
});

document.getElementById("year").textContent =
    new Date().getFullYear();

</script>

</body>
</html>
