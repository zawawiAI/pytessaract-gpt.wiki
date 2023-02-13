Welcome to the pytessaract-gpt wiki!


Introduction
This is a GUI-based Python program that generates a summary of a book based on its cover image. The program uses OpenAI's GPT-3 and Tesseract OCR to process the image and extract the book title, which is then passed as a prompt to OpenAI's API to generate a summary. The GUI is built using the tkinter library, OCR functionality is provided by pytesseract, and the image processing is done using PIL. This program is a great tool for book lovers who want to quickly get an idea of what a book is about without reading it in its entirety.

Getting Started
These instructions will help you set up the program on your local machine.

Prerequisites
You will need the following software installed on your machine:

Python 3.x
Git (optional)
Installing
Clone the repository to your local machine using the following command:
bash


git clone this repo

Navigate to the repository directory:
bash

cd book-summary
Install the required dependencies using the following command:

pip install -r requirements.txt
Replace the value of API_KEY with your OpenAI API key.

Run the program using the following command:


Copy code
python pytessaract_gpt.py


Usage
Select an image of the book cover by clicking on the "Select Image" button.
The program will extract the book title from the image and generate a summary based on it.
The summary will be displayed on the right side of the GUI along with the cover image.
To clear the display, click on the "Clear All" button.
Contributions
We welcome contributions to this project! If you have an idea for a new feature or have found a bug, please open an issue on the repository. If you would like to contribute code, please fork the repository and create a pull request with your changes.

License
This project is licensed under the MIT License. For more information, see the [LICENSE](https://chat.openai.com/LICENSE) file.