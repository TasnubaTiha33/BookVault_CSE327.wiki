# Unit Testing with Pytest

## Introduction to Pytest

We will use Pytest as an unit testing tool for our project. Pytest is a popular testing framework for Python that allows us to write simple as well as scalable test cases for our application. It supports unit tests, integration tests, and functional tests, and has built-in support for fixtures, test discovery, and assertions. Pytest is known for its simplicity, scalability, and powerful features like parameterization, custom plugins, and rich output.

When we write tests using Pytest, we typically create test functions prefixed with `test_`. Pytest will automatically identify these test functions, run them, and provide a detailed output with the results, including any errors or failed tests. 

### Key Features of Pytest:
- **Simple syntax**: Test functions are easy to write and execute.
- **Powerful assertions**: Pytest provides rich assertion introspection, making it easier to identify issues in your code.
- **Fixtures**: We can set up common resources for our tests using fixtures, which are automatically passed to test functions.
- **Test Discovery**: Pytest automatically discovers tests based on their names and execution context.
- **Plugins**: Pytest has an extensible plugin system that allows us to extend its functionality with third-party plugins.

## Code Snippets
![Screenshot 2024-11-28 230018](https://github.com/user-attachments/assets/f27c46bd-bdd3-438c-b4bf-beaa9e7698e3)
## Here we tested our `home_view` function.
---
![Screenshot 2024-11-28 230524](https://github.com/user-attachments/assets/26bdaed1-1433-40ad-91ea-5214a111e497)
## Here we tested our `home_model` function.
---
![Screenshot 2024-11-28 230557](https://github.com/user-attachments/assets/3bdaba49-2cae-4c94-b849-e9e617626cd4)
## Here we tested our `home_controller` function.
---

![Screenshot 2024-11-28 225909](https://github.com/user-attachments/assets/03df6d82-8023-4b81-b4d8-5f46a4f99500)
---
### As we can see, `test_home_view.py` failed and rest of two passed.

---
## Thats how `Pytest` works!