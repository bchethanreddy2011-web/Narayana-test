<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Narayana Application Form</title>

  <style>
    * {
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background: linear-gradient(135deg, #0b3d91, #1976d2);
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }

    .container {
      width: 100%;
      max-width: 500px;
      background: white;
      padding: 30px;
      border-radius: 18px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.25);
    }

    .logo {
      text-align: center;
      font-size: 32px;
      font-weight: bold;
      color: #0b3d91;
      margin-bottom: 5px;
    }

    .subtitle {
      text-align: center;
      color: #555;
      margin-bottom: 25px;
    }

    label {
      display: block;
      margin-top: 15px;
      margin-bottom: 7px;
      font-weight: bold;
      color: #333;
    }

    input, select {
      width: 100%;
      padding: 13px;
      border: 1px solid #ccc;
      border-radius: 8px;
      font-size: 16px;
      outline: none;
    }

    input:focus, select:focus {
      border-color: #1976d2;
    }

    button {
      width: 100%;
      margin-top: 25px;
      padding: 14px;
      background: #0b3d91;
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 18px;
      font-weight: bold;
      cursor: pointer;
    }

    button:hover {
      background: #1976d2;
    }

    #result {
      display: none;
      margin-top: 20px;
      padding: 15px;
      background: #e8f5e9;
      border-radius: 8px;
      color: #1b5e20;
    }
  </style>
</head>

<body>

  <div class="container">

    <div class="logo">NARAYANA</div>
    <div class="subtitle">Student Application Form</div>

    <form id="applicationForm">

      <label for="name">Name:</label>
      <input
        type="text"
        id="name"
        placeholder="Enter your full name"
        required
      >

      <label for="class">Class:</label>
      <select id="class" required>
        <option value="">Select Class</option>
        <option value="10th">10th</option>
        <option value="9th">9th</option>
        <option value="8th">8th</option>
      </select>

      <label for="marks">10th Marks:</label>
      <input
        type="number"
        id="marks"
        placeholder="Enter your 10th marks"
        min="0"
        max="100"
        required
      >

      <label for="district">District:</label>
      <input
        type="text"
        id="district"
        placeholder="Enter your district"
        required
      >

      <button type="submit">Submit Application</button>

    </form>

    <div id="result"></div>

  </div>

  <script>
    document.getElementById("applicationForm").addEventListener("submit", function(event) {

      event.preventDefault();

      const name = document.getElementById("name").value;
      const studentClass = document.getElementById("class").value;
      const marks = document.getElementById("marks").value;
      const district = document.getElementById("district").value;

      const result = document.getElementById("result");

      result.style.display = "block";

      result.innerHTML = `
        <strong>Application Submitted Successfully!</strong><br><br>
        Name: ${name}<br>
        Class: ${studentClass}<br>
        10th Marks: ${marks}%<br>
        District: ${district}
      `;
    });
  </script>

</body>
</html>
<a href="https://docs.google.com/forms/d/e/1FAIpQLScoxYqcZVwokalRMEK6GWZ-n_Hx1yu5ouCgNnHSGV_lI7qI9Q/viewform?usp=publish">
<button>Apply Now/button>
</a>
