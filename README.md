# 📊 Gradebook App

A simple JavaScript Gradebook application that calculates class averages, assigns letter grades, checks passing status, and generates a final student report message.

---

# 📌 Project Objective

Build a system that:

* Calculates the average of an array of scores
* Converts numeric scores into letter grades
* Determines whether a student is passing or failing
* Generates a full report message for a student

---

# 💻 Code Implementation

```javascript id="g8m2qp"
function getAverage(scores) {
  let sum = 0;

  for (let i = 0; i < scores.length; i++) {
    sum += scores[i];
  }

  return sum / scores.length;
}

function getGrade(score) {
  if (score === 100) {
    return "A+";
  } else if (score >= 90) {
    return "A";
  } else if (score >= 80) {
    return "B";
  } else if (score >= 70) {
    return "C";
  } else if (score >= 60) {
    return "D";
  } else {
    return "F";
  }
}

function hasPassingGrade(score) {
  return getGrade(score) !== "F";
}

function studentMsg(scores, studentScore) {
  let average = getAverage(scores);
  let grade = getGrade(studentScore);

  let message = `Class average: ${average}. Your grade: ${grade}. `;

  if (hasPassingGrade(studentScore)) {
    message += "You passed the course.";
  } else {
    message += "You failed the course.";
  }

  return message;
}
```

---

# 🧠 How It Works

## 1. `getAverage(scores)`

* Adds all numbers in the array
* Divides by the total count

### Formula:

```text id="avg1"
average = sum / number of scores
```

---

## 2. `getGrade(score)`

Converts numeric scores into letter grades:

| Score Range | Grade |
| ----------- | ----- |
| 100         | A+    |
| 90–99       | A     |
| 80–89       | B     |
| 70–79       | C     |
| 60–69       | D     |
| 0–59        | F     |

---

## 3. `hasPassingGrade(score)`

```javascript id="pass1"
getGrade(score) !== "F"
```

* Returns `true` if grade is NOT "F"
* Returns `false` if grade is "F"

---

## 4. `studentMsg(scores, studentScore)`

Builds a full message:

* Calculates class average
* Determines student grade
* Checks pass/fail status
* Returns final formatted string

---

# 🧪 Example Output

```javascript id="ex1"
studentMsg([92, 88, 12, 77, 57, 100, 67, 38, 97, 89], 37);
```

### Output:

```
Class average: 71.7. Your grade: F. You failed the course.
```

---

# 🚀 Features

* Calculates class averages
* Assigns letter grades
* Determines pass/fail status
* Generates formatted student report
* Modular and reusable functions

---

# 📚 Concepts Learned

* Functions and function composition
* Loops and iteration
* Conditional statements
* Arrays and arithmetic operations
* String interpolation (template literals)
* Code reusability

---

# 🎯 Key Idea

Each function handles a single responsibility:

* `getAverage` → math
* `getGrade` → grading logic
* `hasPassingGrade` → pass/fail check
* `studentMsg` → combines everything into a report

---

# 📂 Project Structure

```plaintext id="struct1"
gradebook-app/
│
├── index.js
└── README.md
```

---

# 📜 License

Free to use for learning and practice purposes.
