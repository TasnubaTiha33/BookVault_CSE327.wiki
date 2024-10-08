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

After running the `sphinx-quickstart` command, you will be prompted with several questions to set up your Sphinx project. Here's a summary of the main prompts:

1. **Project name:** Enter the name of your project.
2. **Author name:** Provide the name of the author(s).
3. **Project version:** Specify your project's version (e.g., 1.0.0).
4. **Separate source and build directories:** Choose `yes` or `no` depending on whether you want separate directories for the source and build files.
5. **Autodoc extension:** Select `yes` if you want to generate documentation automatically from your Python docstrings.

After answering these prompts, Sphinx will generate the necessary configuration files and directory structure for your documentation in the `docs` folder.

