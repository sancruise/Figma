# Ex09 Event Registration Web Application
## Date: 07-12-2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:
Validate the HTML and CSS code.

### Step 7:
Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:

index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TechFest 2026 - Welcome</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="card">
    <h1>TechFest 2026</h1>
    <p>Annual inter-college technical symposium</p>
    <p class="meta">20 February 2026 &bull; Main Auditorium</p>
    <a class="btn" href="register.html">Register Now &rarr;</a>
  </div>
</body>
</html>
```

register.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TechFest 2026 - Register</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <form class="card" id="regForm" novalidate>
    <h2>REGISTER HERE</h2>
    <p>Reserve your seat for TechFest 2026</p>

    <label for="name">Name</label>
    <input type="text" id="name" placeholder="Full name">
    <div class="error" id="nameErr"></div>

    <label for="regno">Register Number</label>
    <input type="text" id="regno" placeholder="Reg No">
    <div class="error" id="regnoErr"></div>

    <label for="email">Email</label>
    <input type="email" id="email" placeholder="you@example.com">
    <div class="error" id="emailErr"></div>

    <label for="event">Event</label>
    <select id="event">
      <option>Hackathon</option>
      <option>Paper Presentation</option>
      <option>Quiz</option>
      <option>UI/UX Design Challenge</option>
    </select>

    <button type="submit" class="btn">ENTER &rarr;</button>
  </form>

  <script>
    const form = document.getElementById('regForm');

    // clear an error as soon as the user edits that field
    [['name', 'nameErr'], ['regno', 'regnoErr'], ['email', 'emailErr']].forEach(function (pair) {
      document.getElementById(pair[0]).addEventListener('input', function () {
        document.getElementById(pair[1]).textContent = '';
      });
    });

    function setError(id, msg) {
      document.getElementById(id).textContent = msg;
      return msg === '';
    }

    form.addEventListener('submit', function (e) {
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const regno = document.getElementById('regno').value.trim();
      const email = document.getElementById('email').value.trim();
      const event = document.getElementById('event').value;

      const okName = setError('nameErr', name ? '' : 'Name is required');
      const okReg = setError('regnoErr', regno ? '' : 'Register number is required');
      const okEmail = setError('emailErr', /^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(email) ? '' : 'Enter a valid email');

      if (okName && okReg && okEmail) {
        sessionStorage.setItem('reg', JSON.stringify({ name, regno, email, event }));
        window.location.href = 'success.html';
      }
    });
  </script>
</body>
</html>
```

success.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TechFest 2026 - Registered</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="card">
    <h1>You're in!</h1>
    <p>Your registration is confirmed.</p>
    <div class="summary" id="summary"></div>
    <a class="btn" href="index.html">&larr; Back to Home</a>
  </div>

  <script>
    let data = null;
    try { data = JSON.parse(sessionStorage.getItem('reg')); } catch (e) {}

    const box = document.getElementById('summary');
    if (data) {
      [['Name', data.name], ['Reg No', data.regno], ['Email', data.email], ['Event', data.event]]
        .forEach(function (row) {
          const p = document.createElement('p');
          const b = document.createElement('strong');
          b.textContent = row[0] + ': ';
          p.appendChild(b);
          p.appendChild(document.createTextNode(row[1]));
          box.appendChild(p);
        });
    } else {
      box.textContent = 'No registration found. Please register first.';
    }
  </script>
</body>
</html>
```

style.css

```css
* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  font-family: 'Segoe UI', Arial, sans-serif;
  color: #fff;
  background: linear-gradient(135deg, #1e1b4b 0%, #4c1d95 50%, #be185d 100%);
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 20px;
}

.card {
  background-color: rgba(0, 0, 0, 0.55);
  padding: 32px 36px;
  border-radius: 14px;
  width: 100%;
  max-width: 420px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
}

h1 { margin: 0 0 8px; font-size: 2.2em; }
h2 { margin: 0 0 8px; }
p  { margin: 6px 0 16px; line-height: 1.5; }

.meta { font-size: 0.95em; opacity: 0.85; }

label {
  display: block;
  text-align: left;
  margin: 12px 0 4px;
  font-size: 0.9em;
}

input, select {
  width: 100%;
  padding: 10px;
  border: none;
  border-radius: 6px;
  font-size: 1em;
}

.btn {
  display: inline-block;
  margin-top: 18px;
  padding: 10px 22px;
  background-color: #f43f5e;
  color: #fff;
  border: none;
  border-radius: 6px;
  font-size: 1em;
  cursor: pointer;
  text-decoration: none;
}

.btn:hover { background-color: #e11d48; }

.error { color: #fda4af; font-size: 0.85em; text-align: left; min-height: 1.1em; }

.summary { text-align: left; background: rgba(255, 255, 255, 0.1); padding: 12px 16px; border-radius: 8px; }
.summary p { margin: 4px 0; }
```


## OUTPUT:
### Welcome page
![Welcome page](images/1-welcome.png)

### Form validation
![Validation](images/2-register-validation.png)

### Filled registration form
![Filled form](images/3-register-filled.png)

### Confirmation page
![Success page](images/4-success.png)

## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
