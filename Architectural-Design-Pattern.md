# MVC Architectural Design Pattern in BookVault (Library Management System)

In our **BookVault Library Management System**, we implemented the **MVC (Model-View-Controller)** architectural design pattern. This pattern helps organize the application by separating the logic for data, UI, and user interaction, making the system more modular, maintainable, and scalable.

### How It Works:
- **Model**: Holds the data and business logic. In the `home_model.py` class, you define and manage the message data.
- **View**: Displays the data to the user. The `home_view.py` file contains the logic to render a template (`home.html`) and pass the data from the model to it.
- **Controller**: Acts as the intermediary between the model and the view. The `home_controller.py` file defines the route for the home page and fetches the message data from the model, then passes it to the view for rendering.
![B05034_10_01](https://github.com/user-attachments/assets/3c0b3483-3045-4e73-b098-34d884bc6a6e)

# HomeModel - Model for Home Page in BookVault

The **HomeModel** is part of the **Model** in the **MVC (Model-View-Controller)** architecture. It contains the data and business logic related to the home page of the **BookVault Library Management System**. In this case, the model contains a simple message that is displayed on the home page.

## **Code Explanation**

### HomeModel Class

Below is a screenshot of the `HomeModel` code.

![Screenshot 2024-11-28 205908](https://github.com/user-attachments/assets/6fa57f11-a4c6-42b1-a337-d203aa1370e8)

- **`__init__` Method**: This is the constructor for the **HomeModel** class. It initializes the `message` attribute with a string "Welcome to the Home Page!".
- **`get_message` Method**: This method returns the `message` data. In a real application, this could be data fetched from a database or an external source.

In this implementation, the model is very simple, containing only one piece of data: the `message` to be shown on the home page.

---

## **How the Model Fits in MVC**

- **Model**: The `HomeModel` class is responsible for storing and providing the message to be displayed on the **Home Page**.
- **View**: The view (HTML template) will use this data (the message) to render the home page to the user.
- **Controller**: The controller will call the `get_message` method of the model to fetch the data and pass it to the view for rendering.

This class could be extended in the future to interact with a database, load dynamic content, or contain more complex business logic.

---

## **Usage in the Controller**

Here is a screenshot of how this **HomeModel** might be used in the **Controller**.

![Screenshot 2024-11-28 210054](https://github.com/user-attachments/assets/deabac58-6660-4a29-b0bc-fa1b913fdc21)

In this code, the `home` controller fetches the `message` from the `HomeModel` by calling the `get_message` method, and then passes the message to the view template (`home.html`) to be rendered.

---
# HomeView - View for Home Page in BookVault

The **HomeView** is part of the **View** in the **MVC (Model-View-Controller)** architecture for the **BookVault Library Management System**. It is responsible for rendering the home page's content and displaying the message retrieved from the **HomeModel** by the **HomeController**.

## **Code Explanation**

### HomeView HTML Template

Below is a screenshot of the `home.html` template, which serves as the **View** in our MVC architecture:

![Screenshot 2024-11-28 210308](https://github.com/user-attachments/assets/c54d645a-0dbc-49ad-b59a-b95e850b8eef)


- **`{{ message }}`**: This placeholder is used to dynamically insert the message that is passed from the **HomeController**. The **Controller** fetches the message from the **HomeModel** and passes it to the view for rendering.
- **HTML Structure**: The structure contains a simple `div` that displays the message on the home page.
- **Jinja2**: The `{{ message }}` is rendered using **Jinja2** templating, which Flask uses by default for rendering dynamic content.
---
![Screenshot 2024-11-28 213828](https://github.com/user-attachments/assets/d088e7e4-8375-4e71-810e-4e6b1fa70536)
This is the output of the home page when the MVC design pattern is applied.

