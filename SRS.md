[SRS Pdf](file:///C:/Users/ASUS/Downloads/CSE327_8_Group2_SRS.pdf)# Software Requirements Specification
## Book Vault: A Digital Library

### Prepared by:
- **Tasnuba Islam** (2012848042)
- **Fiaz Al Abid** (2111096642)
- **Miftahul Jannat** (2112276642)
- **Eershan Reza Khan** (2131804642)
- **Md Sayedul Karim Sikder** (2111494642)

**North South University**  
**Software Engineering (CSE - 327)**  
**September 30, 2024**

---

## Contents
1. [Introduction](#introduction)

    1.1 [Purpose](#purpose)  
    1.2 [Intended Audience](#intended-audience)  
    1.3 [Intended Use](#intended-use)  
    1.4 [Product Scope](#product-scope)
2. [Overall Description](#overall-description)

    2.1 [User Classes and Characteristics](#user-classes-and-characteristics)  
    2.2 [User Needs](#user-needs)  
    2.3 [Operating Environment](#operating-environment)  
    2.4 [Constraints](#constraints)  
    2.5 [Assumptions](#assumptions)
3. [Requirements](#requirements)

    3.1 [Functional Requirements](#functional-requirements)  
    3.2 [Non-Functional Requirements](#non-functional-requirements)
4. [Glossary](#glossary)

---

## Introduction
The Software Requirements Specification (SRS) for Book Vault provides a comprehensive description of the system that aims to manage, store, and retrieve books in a secure and organized digital environment. Book Vault is designed as a user-friendly platform for libraries or institutions to efficiently manage their collections, ensuring easy access and proper categorization of their books. This document outlines the functional and non-functional requirements, design constraints, and user interactions for Book Vault.

### 1.1 Purpose
1. **Centralized Book Management**: To allow users to store, organize, and manage their personal book collections digitally. Users can track books they own, have read, want to read, or plan to purchase.
2. **Book Discovery and Recommendations**: To help users discover new books through personalized recommendations based on their reading history, preferences, or social circles.
3. **Sharing and Community Building**: To create a platform where readers can share book reviews, ratings, and discussions with other users, fostering a reading community.
4. **Tracking Reading Progress**: To help users log and track their reading progress, set reading goals, and get insights or statistics on their reading habits.
5. **Secure Storage**: To securely store information about books and provide access to user libraries across devices.

### 1.2 Intended Audience
- Developers
- Testers
- Management team

### 1.3 Intended Use
#### Developers
Developers can use this SRS to easily understand what the project is about, which part they should focus on more, which part to improve, and find if there is anything to add.

#### Testers
Testers can use this SRS to test the software as per requirements. This will make the testing more organized, as from the SRS, testers can easily get an idea of where to look and what errors or bugs they should be looking for.

#### Management Team
The management team can use this SRS to get an idea about what they are going to manage and what the features of this project are, as well as how these features will help the clients or users.

### 1.4 Product Scope
This web-based application is for managing books to make a convenient environment for readers. While different websites offer similar features, none of them are well-known due to the lack of a user-friendly ecosystem.

**Benefits of this web application**:
1. Users can search for their required books.
2. Users can track where they ended last and can continue reading next.
3. Users can add books to their wish list.
4. Users can remove books.
5. Users can review books.
6. Users can share books with other users.
7. Users will have their profile updated with a book list and can also track previously read books.
8. Users will receive similar book recommendations.

**Objective**: Provide a user-friendly interface for all book lovers.

**Goals**:
1. Ensure that book lovers can get their favorites in one place.
2. Users can manage and share books with other enthusiastic readers.
3. Users can review books to help others know about them.

---

## Overall Description
Book Vault is a website where book enthusiasts can find many books according to their tastes and can enhance their reading experience by managing their book reading efficiently. This website also gives a platform for readers to rate and share their opinions about particular books.

### 2.1 User Classes and Characteristics
There are two main classes for the Book Vault system:
- **Service Seekers**:
    - Book lovers who love to read and explore new books online.
    - Writers who want to publish their book on an online platform.
- **Service Providers**:
    - Website admins offer readers an enhanced experience for managing and tracking their books.

### 2.2 User Needs
The project will allow readers to look for books by different authors and genres, ensuring every reader’s needs and tastes are considered. It will have an easy-to-use interface that allows users to search for and organize their reading schedules. Users can make a wish list of books they plan to read, track their reading progress, and review books. All these functionalities ensure readers can easily find books they are interested in and organize their reading activities.

### 2.3 Operating Environment
- **Accessibility**: The website should be accessible on any device that supports web browsing.
- **Database**: MySQL will be used to manage the database of readers and books.
- **Platform**: The website will be built using HTML, CSS, Python, and Flask.

### 2.4 Constraints
- Users must log in to use the review or ratings functions.
- Users can give one rating or review per book, and they must do it within a certain word limit.
- The rating interface should be limited to a 1-5 star rating for ease of use.
- The system should not slow down under heavy traffic.
- The project must be completed within 2 months.
- The user’s operating environment must be Windows.

### 2.5 Assumptions
- Users can use computers with basic knowledge and have a stable internet connection.
- Users are comfortable reading online versions of books.
- Users can rate and review books once they finish reading them.
- The platform will be accessible on both mobile and desktop.
- Each user will have only one account.

---

## Requirements

### 3.1 Functional Requirements
1. **Sign Up**: Users can create an account to read books, manage their book list, rate books, and share reviews.
    - While creating an account, users will be prompted to input credentials (Email, Password, etc.).
    - A password hint should display: “Password should contain special characters.”
    - After entering a valid email, a verification message will be sent to the user’s email.
    - After account creation, the message “Your account has been created successfully!” will be displayed.

**Confirmation**:
- Users should see visible input fields to enter credentials such as Email and Password.
- When entering a password, display: “Password should contain special characters.”
- After entering a valid email, send a verification message. Upon confirmation, display: “Thank you for verifying.”
- After entering all necessary credentials, display: “Your account has been created successfully!”

---

### 2. Log In
**As a User**,  
I want to log in to my account  
so that I can save my progress and manage my reading.

**Confirmation**:
- The login page should display input fields for email and password.
- When entering login details, the system should authenticate the user’s identity. If successful, the user should be logged in; otherwise, display an error message.
- Provide an option for users to reset their password if they forget it.

---

### 3. Add Books
**As a User**,  
I want to add books  
so that I can start reading and manage my book list.

**Confirmation**:
- Users should be able to add books to their list from the available collection.

---

### 4. Track Progress
**As a User**,  
I want to track the progress of books I am currently reading  
so that I can keep track and complete them.

**Confirmation**:
- Users should see the percentage of the book they have read.
- Once the reading percentage reaches 100%, the book should be moved to the “Completed” section.

---

### 5. Completed Books
**As a Reader**,  
I want to make a list of books I have finished reading  
so that I can track which books I’ve completed and start new ones.

**Confirmation**:
- When reading progress reaches 100%, the book should automatically be added to the "Completed Books" list.

---

### 6. Wishlist
**As a Reader**,  
I want to create a wishlist of books  
so that I can remember which books I plan to read.

**Confirmation**:
- Each book should have an “Add to Wishlist” option, which allows users to add books they plan to read in the future.


---

### 7. Book Rating
**As a User**,  
I want to rate the books that I have read as a registered user of the website  
so that I can provide feedback to others, help recommend good books, and assist others in choosing books.

**Confirmation**:
- Users must be logged in to submit a rating using their credentials.
- The system should record the rating within the given rating interface.
- After submitting the rating, display: “Your rating has been submitted successfully!”
- If the user modifies their rating, display: “Your rating has been updated.”
- The system should prevent any user from rating the same book twice, showing the message: “You already rated this book once!”

---

### 8. Book Review
**As a User**,  
I want to write and post reviews of the books I have read  
so that I can share my thoughts and opinions with the reader's community.

**Confirmation**:
- After submitting a review, display: “Thanks for your review!”
- If the user tries to edit or delete a review, display: “Your review has been updated” or “Your review has been removed.”
- If a user tries to submit a review without logging in, display: “Please log in to submit a review.”
- If the review exceeds the 1000-word limit, display: “Review too long.”

---

### 9. Category-wise Display of Books
**As a User**,  
I want to view books organized by specific categories  
so that I can easily find books within genres or categories that interest me.

**Confirmation**:
- When a user selects a specific category, the system will display a list of books belonging to that category.
- Categories may include Genre, Author, Publication Year, and Language.
- Each book in the category listing must display key details, such as the Book Title, Author Name, and Cover Image.

---

### 10. Display Book Details
**As a User**,  
I want to view detailed information about a specific book  
so that I can learn more about the book’s content, author, and other relevant information before deciding to read, purchase, or review it.

**Confirmation**:
- When the user selects a book from the book list or search results, the system will display a detailed view of the book.
- The detailed view will include Book Title, Author(s), Genre(s), and Publication Date.

---

### 11. Book Sharing
**As a User of the Book Vault website**,  
I want to share my books with other users  
so that I can help fellow readers discover new titles.

**Confirmation**:
- When the user selects a book from the book list or search results, the system will display a detailed view of the book.
- There will be a share option where users can share books with other users by clicking on their enrolled user ID.

---

### 12. User Profile
**As a User of the Book Vault website**,  
I want to create and manage my profile  
so that I can showcase my book collection, share reading preferences, and connect with other readers.

**Confirmation**:
- Users can easily edit their profile information.
- Profiles can be set to public, private, or viewable only by connections, offering flexibility in user engagement with the community.
- Users can list their favorite genres and authors on their profile.

---

## 3.2 Non-Functional Requirements

### Performance Requirements:
- The website should load and work with all functionalities within **3 seconds**.
- The system must be able to handle a large number of concurrent users efficiently.
- The error rate of the functions should be minimized to ensure smooth operation.
- The website should be **optimized** for performance to provide a seamless user experience.

---

### Security Requirements:
- The **database** must be secured and encrypted to protect user data.
- **User sessions** must be secured to prevent unauthorized access.
- Users' **personal information** must be protected and comply with data privacy standards.

---

### Error Handling:
- The system should handle errors that could lead to **data loss** or **leakage** of users’ sensitive information.
- Incorrect input from the user, such as a wrong password, must be handled gracefully with appropriate error messages.

---

### Safety Requirements:
- The system must ensure the **safety** of users' data and interactions.
- The website should facilitate successful and secure communication between the user and the system to ensure data integrity.

---

## Chapter 4: Glossary

**SRS**:  
A **Software Requirements Specification (SRS)** describes a software system to be developed. The SRS outlines the system’s **functional** and **non-functional** requirements, serving as a blueprint for the entire development process.

The SRS acts as a communication tool, bridging the gap between **developers**, **clients**, **managers**, and everyone else involved in the project. It ensures that all stakeholders have a clear understanding of the system’s scope, purpose, and expected behavior.
