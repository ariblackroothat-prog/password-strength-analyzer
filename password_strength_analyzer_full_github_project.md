# Password Strength Analyzer 🔐

## Project Overview
A Password Strength Analyzer is a web application that checks the strength of a password based on:
- Length
- Uppercase letters
- Lowercase letters
- Numbers
- Special characters

The application classifies passwords as:
- Weak
- Medium
- Strong

---

# 📁 Project Structure

```text
password-strength-analyzer/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

---

# 1️⃣ index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Password Strength Analyzer</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="container">
        <h1>Password Strength Analyzer</h1>

        <input type="password" id="password" placeholder="Enter Password">

        <button onclick="checkStrength()">Check Strength</button>

        <div id="result"></div>

        <div class="tips">
            <h3>Password Tips:</h3>
            <ul>
                <li>Use at least 8 characters</li>
                <li>Include uppercase and lowercase letters</li>
                <li>Add numbers and special symbols</li>
                <li>Avoid common passwords</li>
            </ul>
        </div>
    </div>

    <script src="script.js"></script>
</body>
</html>
```

---

# 2️⃣ style.css

```css
body {
    font-family: Arial, sans-serif;
    background: #f4f4f4;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

.container {
    background: white;
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0px 0px 10px rgba(0,0,0,0.2);
    width: 400px;
}

h1 {
    text-align: center;
    margin-bottom: 20px;
}

input {
    width: 100%;
    padding: 10px;
    margin-bottom: 15px;
    border: 1px solid #ccc;
    border-radius: 5px;
}

button {
    width: 100%;
    padding: 10px;
    background: #007bff;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background: #0056b3;
}

#result {
    margin-top: 20px;
    font-size: 20px;
    text-align: center;
    font-weight: bold;
}

.weak {
    color: red;
}

.medium {
    color: orange;
}

.strong {
    color: green;
}

.tips {
    margin-top: 20px;
}
```

---

# 3️⃣ script.js

```javascript
function checkStrength() {

    const password = document.getElementById("password").value;
    const result = document.getElementById("result");

    let score = 0;

    // Length Check
    if (password.length >= 8) {
        score++;
    }

    // Uppercase Check
    if (/[A-Z]/.test(password)) {
        score++;
    }

    // Lowercase Check
    if (/[a-z]/.test(password)) {
        score++;
    }

    // Number Check
    if (/[0-9]/.test(password)) {
        score++;
    }

    // Special Character Check
    if (/[^A-Za-z0-9]/.test(password)) {
        score++;
    }

    // Password Strength Logic
    if (score <= 2) {
        result.innerHTML = "Weak Password";
        result.className = "weak";
    }
    else if (score <= 4) {
        result.innerHTML = "Medium Password";
        result.className = "medium";
    }
    else {
        result.innerHTML = "Strong Password";
        result.className = "strong";
    }
}
```

---

# 4️⃣ README.md

```md
# Password Strength Analyzer

## 📌 Description
This project checks the strength of passwords using JavaScript.

## 🚀 Features
- Checks password length
- Detects uppercase and lowercase letters
- Detects numbers
- Detects special characters
- Displays Weak / Medium / Strong

## 🛠 Technologies Used
- HTML
- CSS
- JavaScript

## ▶️ How to Run
1. Download the project
2. Open index.html in browser
3. Enter password
4. Check strength
```

---

# 🚀 How to Push to GitHub

## Step 1: Create Folder
Create folder:

```bash
password-strength-analyzer
```

Put all files inside.

---

## Step 2: Open Terminal

```bash
cd password-strength-analyzer
```

---

## Step 3: Initialize Git

```bash
git init
```

---

## Step 4: Add Files

```bash
git add .
```

---

## Step 5: Commit

```bash
git commit -m "Initial Commit"
```

---

## Step 6: Create GitHub Repository
Go to:

urlGitHubhttps://github.com

Create new repository:

```text
password-strength-analyzer
```

---

## Step 7: Connect GitHub

```bash
git remote add origin https://github.com/yourusername/password-strength-analyzer.git
```

---

## Step 8: Push Project

```bash
git branch -M main
git push -u origin main
```

---

# 🎯 Final Output

The project will:
- Analyze password strength
- Display Weak / Medium / Strong
- Improve password security awareness

---

# 🔥 Future Improvements
- Show password score meter
- Add dark mode
- Store old passwords in database
- Add AI password suggestions
- Create login/signup system

