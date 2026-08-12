# 📚 Mongoose

A beginner-friendly Node.js project created to learn and practice **Mongoose**, an ODM (Object Data Modeling) library for MongoDB.

This project demonstrates how to define MongoDB data models using Mongoose and perform basic database operations with a simple **Books** example.

## 🚀 Technologies Used

* **Node.js**
* **Mongoose**
* **MongoDB**
* **JavaScript**
* **npm**

## 📂 Project Structure

```text
Mongoose/
│
├── books.js
├── index.js
├── package.json
├── package-lock.json
└── README.md
```

### 📄 `index.js`

The main JavaScript file used to connect the application with MongoDB and work with Mongoose.

### 📄 `books.js`

Contains the book-related Mongoose schema/model used for practicing database operations.

### 📄 `package.json`

Contains the project configuration and required npm dependencies.

## 🧠 Concepts Covered

This project focuses on understanding:

* Connecting Node.js with MongoDB using Mongoose
* Creating Mongoose schemas
* Creating Mongoose models
* Working with MongoDB documents
* Inserting data into a collection
* Reading data from MongoDB
* Updating documents
* Deleting documents
* Understanding basic Mongoose methods

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Ganesh-Machale/Mongoose.git
```

### 2. Open the project

```bash
cd Mongoose
```

### 3. Install dependencies

```bash
npm install
```

### 4. Make sure MongoDB is running

You can use either:

* MongoDB Community Server locally
* MongoDB Atlas

### 5. Run the project

```bash
node index.js
```

## 📝 Basic Mongoose Example

A Mongoose schema defines the structure of documents stored in MongoDB.

```javascript
const mongoose = require("mongoose");

const bookSchema = new mongoose.Schema({
    title: String,
    author: String,
    price: Number
});

const Book = mongoose.model("Book", bookSchema);
```

A document can then be created using the model:

```javascript
const book = new Book({
    title: "JavaScript Basics",
    author: "Ganesh Machale",
    price: 500
});

await book.save();
```

## 🔄 Basic CRUD Operations

### Create

```javascript
await Book.create({
    title: "JavaScript Basics",
    author: "Ganesh Machale",
    price: 500
});
```

### Read

```javascript
const books = await Book.find();
console.log(books);
```

### Update

```javascript
await Book.updateOne(
    { title: "JavaScript Basics" },
    { price: 600 }
);
```

### Delete

```javascript
await Book.deleteOne({
    title: "JavaScript Basics"
});
```

## 🎯 Learning Objective

The main objective of this project is to build a strong foundation in **Mongoose and MongoDB integration with Node.js** before moving toward larger backend and MERN Stack applications.

## 🔮 Future Improvements

* Add Express.js
* Create REST APIs
* Implement complete CRUD endpoints
* Add input validation
* Add error handling
* Use environment variables with `.env`
* Implement MVC architecture
* Connect the project with a frontend

## 👨‍💻 Author

**Ganesh Machale**

GitHub: https://github.com/Ganesh-Machale

---

⭐ If you find this project useful, consider giving the repository a star.

**Happy Coding! 🚀**
