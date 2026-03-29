Welcome to the Mars-Academy wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MARS Academy - Physics by Er. Mrityunjay Pandey</title>

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: #f4f6f9;
    }

    header {
      background: linear-gradient(135deg,#0b3d91,#1976d2);
      color: white;
      text-align: center;
      padding: 30px 15px;
    }

    nav {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      background: #062c6f;
    }

    nav a {
      color: white;
      padding: 12px 18px;
      text-decoration: none;
      font-size: 14px;
    }

    nav a:hover { background: #ff9800; }

    .hero {
      text-align: center;
      padding: 60px 20px;
      background: linear-gradient(to right,#0b3d91,#1976d2);
      color: white;
    }

    .btn {
      background: #ff9800;
      border: none;
      padding: 12px 20px;
      color: white;
      border-radius: 6px;
      cursor: pointer;
      margin-top: 10px;
      font-size: 15px;
    }

    .section {
      padding: 40px 20px;
      text-align: center;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit,minmax(250px,1fr));
      gap: 20px;
      max-width: 1000px;
      margin: auto;
    }

    .card {
      background: white;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }

    form input, form select {
      width: 100%;
      padding: 10px;
      margin: 8px 0;
      border-radius: 6px;
      border: 1px solid #ccc;
    }

    footer {
      background: #0b3d91;
      color: white;
      text-align: center;
      padding: 15px;
    }

    /* WhatsApp Floating Button */
    .whatsapp {
      position: fixed;
      bottom: 20px;
      right: 20px;
      background: #25D366;
      color: white;
      padding: 12px 16px;
      border-radius: 50px;
      text-decoration: none;
      font-size: 14px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }

    @media(max-width:600px){
      .hero { padding: 40px 15px; }
      header h1 { font-size: 24px; }
    }
  </style>
</head>

<body>

<header>
  <h1>MARS Academy</h1>
  <p>Individual Physics by Er. Mrityunjay Pandey</p>
</header>

<nav>
  <a href="#">Home</a>
  <a href="#about">About</a>
  <a href="#courses">Courses</a>
  <a href="#admission">Admission</a>
  <a href="#contact">Contact</a>
</nav>

<div class="hero">
  <h2>Master Physics with Expert Guidance</h2>
  <p>Class 6th to 12th | Competitive Preparation</p>
  <button class="btn" onclick="document.getElementById('admission').scrollIntoView()">Apply Now</button>
</div>

<div class="section" id="about">
  <h2>About Faculty</h2>
  <div class="grid">
    <div class="card">
      <h3>Er. Mrityunjay Pandey</h3>
      <p>3+ Years Experience | Produced Toppers Every Year | Strong Concept Building</p>
    </div>
  </div>
</div>

<div class="section" id="courses">
  <h2>Courses</h2>
  <div class="grid">
    <div class="card">Class 6–10 Science</div>
    <div class="card">Class 11–12 Physics</div>
    <div class="card">NEET / JEE Foundation</div>
  </div>
</div>

<div class="section" id="admission">
  <h2>Online Admission Form</h2>
  <div class="grid">
    <div class="card">
      <form onsubmit="submitForm(event)">
        <input type="text" placeholder="Student Name" required />
        <input type="text" placeholder="Father's Name" required />
        <input type="tel" placeholder="Mobile Number" required />
        <select required>
          <option value="">Select Class</option>
          <option>6th</option>
          <option>7th</option>
          <option>8th</option>
          <option>9th</option>
          <option>10th</option>
          <option>11th</option>
          <option>12th</option>
        </select>
        <button class="btn" type="submit">Submit</button>
      </form>
    </div>
  </div>
</div>

<div class="section" id="contact">
  <h2>Contact</h2>
  <div class="grid">
    <div class="card">
      <p><strong>Address:</strong> Dhingvas Kothi, Alopi Bagh</p>
      <p><strong>Mobile:</strong> 7905744349</p>
    </div>
  </div>
</div>

<footer>
  <p>© 2026 MARS Academy | All Rights Reserved</p>
</footer>

<!-- WhatsApp Button -->
<a class="whatsapp" href="https://wa.me/917905744349" target="_blank">Chat on WhatsApp</a>

<script>
  function submitForm(e){
    e.preventDefault();
    alert("Form Submitted Successfully! We will contact you soon.");
  }
</script>

</body>
</html>
