# Book Unity - Bookshop System

Book Unity is a Python desktop application for managing a small bookshop. It was developed as a university group assignment to bring basic book inventory and customer purchasing tasks into one interface.

## Assignment and purpose

The assignment is to build a desktop bookshop system with separate administrator and buyer activities. The project demonstrates a graphical interface, persistent records, and a simple purchase flow.

## Features

- Register and sign in to user accounts.
- Manage the book catalogue, including adding, editing, deleting, searching, and viewing books.
- Let buyers browse books, use a shopping cart, and complete the purchase flow.
- Store user, book, and shopping data in SQLite.

## Technology

- Python 3
- Tkinter and `ttk` for the desktop interface
- SQLite (`sqlite3`) for local data

## Run

Run the application from its source directory because the database path is relative to the current working directory:

```powershell
cd AFIF_DZAKIRIN-ILYANI_SHAHNAZ-MUHAMMAD_ZAFRI-RAFIE
python BookshopUnity.py
```

The `storage.db` database and logo images are in that directory. Python's Tkinter support must be available in the Python installation.
