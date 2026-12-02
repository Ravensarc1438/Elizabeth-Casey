const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");

const app = express();

app.use(cors());
app.use(express.json());

mongoose.connect("mongodb://127.0.0.1:27017/samsidh_library")
.then(() => console.log("MongoDB Connected"))
.catch(err => console.log(err));

const BookSchema = new mongoose.Schema({
    title: String,
    author: String,
    category: String,
    available: {
        type: Boolean,
        default: true
    }
});

const Book = mongoose.model("Book", BookSchema);

// Add Book
app.post("/books", async (req, res) => {
    const book = new Book(req.body);
    await book.save();
    res.json(book);
});

// Get All Books
app.get("/books", async (req, res) => {
    const books = await Book.find();
    res.json(books);
});

// Search Book
app.get("/books/search/:title", async (req, res) => {
    const books = await Book.find({
        title: { $regex: req.params.title, $options: "i" }
    });
    res.json(books);
});

// Issue Book
app.put("/books/issue/:id", async (req, res) => {
    const book = await Book.findByIdAndUpdate(
        req.params.id,
        { available: false },
        { new: true }
    );
    res.json(book);
});

// Return Book
app.put("/books/return/:id", async (req, res) => {
    const book = await Book.findByIdAndUpdate(
        req.params.id,
        { available: true },
        { new: true }
    );
    res.json(book);
});

app.listen(5000, () => {
    console.log("Server running on port 5000");
});





