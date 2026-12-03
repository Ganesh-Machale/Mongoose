# Mongoose – MongoDB with Node.js

This repository contains practical examples of using **Mongoose** with **MongoDB** in Node.js. It demonstrates how to establish a database connection, define schemas, create models, perform database operations, and apply validation rules.

## About the Project

Mongoose is an Object Data Modeling (ODM) library for MongoDB and Node.js. It helps developers structure MongoDB documents using schemas and interact with database collections through models.

This project was created to understand the fundamentals of Mongoose through hands-on coding examples.

## Technologies Used

- **Node.js** – JavaScript runtime environment
- **MongoDB** – NoSQL database
- **Mongoose** – ODM library for MongoDB
- **JavaScript** – Programming language
- **npm** – Package management

## Project Structure

```text
Mongoose/
│
├── index.js
├── books.js
├── package.json
├── package-lock.json
└── README.md
```

## Concepts Covered

### 1. MongoDB Connection

Connecting a Node.js application to a local MongoDB database using Mongoose.

```javascript
const mongoose = require('mongoose');

async function main() {
    await mongoose.connect("mongodb://127.0.0.1:27017/test");
}

main()
    .then(() => console.log("Connection successful"))
    .catch((err) => console.log(err));
```

### 2. Schema Creation

Defining the structure of documents using a Mongoose schema.

```javascript
const userSchema = new mongoose.Schema({
    name: String,
    email: String,
    age: Number
});
```

### 3. Model Creation

Creating a model using the schema.

```javascript
const User = mongoose.model("User", userSchema);
```

### 4. CRUD Operations

Practicing common MongoDB operations through Mongoose:

- **Create:** `save()` and `insertMany()`
- **Read:** `find()` and `findById()`
- **Update:** `findOneAndUpdate()` and `findByIdAndUpdate()`
- **Delete:** Understanding document deletion methods

### 5. Schema Validation

The `books.js` file demonstrates validation rules such as:

- `required` – Makes a field mandatory.
- `default` – Sets a default value.
- `min` – Defines a minimum numeric value.
- `runValidators` – Runs schema validators during supported update operations.

Example:

```javascript
const bookSchema = new mongoose.Schema({
    title: {
        type: String,
        required: true
    },
    author: String,
    price: {
        type: Number,
        min: [1, "Price is too low"]
    }
});
```

## Installation and Setup

### Prerequisites

- Node.js installed
- MongoDB installed and running
- Basic knowledge of JavaScript

### Step 1: Clone the Repository

```bash
git clone https://github.com/Ganesh-Machale/Mongoose.git
```

### Step 2: Open the Project

```bash
cd Mongoose
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Start MongoDB

Make sure your local MongoDB server is running.

### Step 5: Run the Examples

```bash
node index.js
```

To execute the book schema example:

```bash
node books.js
```

## Learning Outcomes

Through this project, I practiced:

- Connecting MongoDB with Node.js using Mongoose.
- Creating schemas and models.
- Understanding document creation and retrieval.
- Performing update operations.
- Applying schema validation.
- Working with MongoDB ObjectIds.
- Handling asynchronous database operations using Promises.

## Future Improvements

- Organize examples into separate folders.
- Add delete-operation examples.
- Implement a complete CRUD application.
- Add relationships using Mongoose references.
- Explore middleware and advanced validation.

## Author

**Ganesh Machale**

GitHub: [Ganesh-Machale](https://github.com/Ganesh-Machale)

## Repository

[View Mongoose Repository](https://github.com/Ganesh-Machale/Mongoose)

---

⭐ If you find this repository useful, consider giving it a star!
