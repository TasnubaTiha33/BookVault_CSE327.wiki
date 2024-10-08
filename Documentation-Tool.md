# Sphinx Installation Process

As we will be doing the entire project using Python language and frameworks of Python, we found out **Sphinx** is the most convenient tool for us to do our documentation throughout the whole project.

---

## Installation Process:

Follow the steps shown in the YouTube video below:

[Installation Video Link](https://www.youtube.com/watch?v=5s3JvVqwESA)

---

## Step 1: Install Sphinx

Open your terminal and use the following command to install Sphinx via `pip`:

```bash
pip install sphinx

## Step 2: Create a Documentation Directory

Navigate to the root of your project directory and create a folder for your documentation files. Then, initialize Sphinx using the `sphinx-quickstart` command:

```bash
sphinx-quickstart docs

## Step 3: Follow the Prompts

After running the `sphinx-quickstart` command, you will be prompted with several questions to configure your Sphinx documentation project. Here are the key prompts:

1. **Project name:** Enter the name of your project.
2. **Author name:** Provide the name(s) of the author(s).
3. **Project version:** Specify your project’s version (e.g., 1.0.0).
4. **Separate source and build directories:** Choose whether to separate source and build directories (you can answer `yes` or `no`).
5. **Autodoc extension:** Enable this if you wish to automatically generate documentation from your code’s docstrings.

Answer each question based on your project’s needs. Once completed, Sphinx will generate configuration files and folder structures in your `docs` directory, making it ready for your documentation project.

---

That's it for Step 3! You're now ready to customize your documentation with Sphinx.


