# Book Vault Wiki

![Library](https://github.com/user-attachments/assets/58e66a51-31c3-4b28-923f-f0c0ae3fa734)


## 1. Overview

Welcome to **Book Vault**! Book Vault is an online platform that allows users to **read books**, **add books** to their collection, **track their reading progress**, **rate and review books**, and **share books** with others. Whether you're an avid reader or someone who enjoys discovering new books, Book Vault is designed to enhance your reading experience and help you keep track of your literary journey.

**Key Features:**
- **Read Books**: Explore your book collection.
- **Add Books**: Add your favorite books to the platform.
- **Track Progress**: Keep track of your reading progress.
- **Rate & Review**: Rate and write reviews for books you've read.
- **Share Books**: Share books with your friends or the community.

### Technology Stack:
- **Backend**: Flask (Python web framework)
- **Database**: SQLAlchemy with MySQL database
- **Frontend**: HTML, CSS, Jinja templating

---

## 2. Features

### Reading Books
Users can explore the collection of books available on Book Vault. Each book page contains detailed information like the title, author, description, and a list of user reviews and ratings.

### Adding Books
Admins and users with appropriate permissions can add new books to the Book Vault. The "Add Book" feature allows users to input the book’s title, author, description, and other relevant details. This feature ensures that the library grows and includes a diverse range of books.

### Tracking Reading Progress
Book Vault allows users to track their reading progress. Books can be marked as:
- **Currently Reading**
- **Finished**
- **Wishlist**

This helps users visualize their reading journey and stay motivated to finish their books.

### Review & Rating
After reading a book, users can leave a review and rate the book on a scale of 1 to 5. This feature helps others decide whether they want to read a book based on the reviews and ratings from the community.

### Sharing Books
Users can share books with others through the platform. If sharing functionality is available, users can invite others to join the app or recommend books they have read.

---

## 3. Installation and Setup

Follow the steps below to set up **Book Vault** on your local machine:

### Prerequisites:
- Python 3.x
- MySQL (or any SQL-compatible database)
- Virtual environment (recommended)

### Steps to Install:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/TasnubaTiha33/book-vault.git
   cd book-vault

