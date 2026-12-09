# Ex09 Event Registration Web Application
## Date:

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

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
``index.html```
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Event Registration</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <form class="card" onsubmit="alert('Registration Successful!'); return false;">
    <h1>Event Registration</h1>
    <input type="text" placeholder="Full Name" required>
    <input type="email" placeholder="Email Address" required>
    <input type="tel" placeholder="Phone Number" required>
    <select>
      <option>Web Development Workshop</option>
      <option>UI/UX Design Bootcamp</option>
      <option>AI & Cloud Conference</option>
    </select>
    <button type="submit">Register</button>
  </form>
</body>
</html>
```
```style.css```
```
body {
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #4f46e5, #06b6d4);
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  margin: 0;
}
.card {
  background: #fff;
  padding: 25px;
  border-radius: 12px;
  width: 340px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
}
h1 { margin: 0 0 6px; text-align: center; font-size: 22px; }
input, select, button {
  padding: 10px;
  border-radius: 6px;
  border: 1px solid #cbd5e1;
  font-size: 14px;
}
button {
  background: #4f46e5;
  color: #fff;
  border: none;
  font-weight: bold;
  cursor: pointer;
}
```

## OUTPUT:
<img width="1024" height="829" alt="image" src="https://github.com/user-attachments/assets/004890b9-dfad-460b-b511-079246a960c8" />





## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
