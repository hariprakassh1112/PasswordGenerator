# Neumorphism Password Generator

This is a front-end web application for generating secure, random passwords. It features a modern "Neumorphism" design and includes a dark/light mode theme switcher.

## Features

* **Customizable Password Generation**: Users can specify the exact criteria for their password.
* **Password Length**: Set a password length between 4 and 20 characters.
* **Character Types**: Choose to include:
    * Uppercase Letters (A-Z)
    * Lowercase Letters (a-z)
    * Numbers (0-9)
    * Symbols (!@#$%^&*, etc.)
* **Copy to Clipboard**: Easily copy the generated password to the clipboard with a single click.
* **Theme Switcher**: Toggle between a light and dark mode, with the preference saved in local storage.
* **Neumorphism UI**: Styled with a soft, modern Neumorphism aesthetic using CSS drop shadows.

## Technologies Used

* **HTML5**
* **CSS3**: Uses CSS Variables for easy theming and `filter: drop-shadow` for the Neumorphism effect.
* **JavaScript (ES6+)**: Handles all logic for password generation, UI updates, and theme switching.
* **Font Awesome**: Used for icons on the buttons.

## How to Use

1.  Open the `index.html` file in any modern web browser.
2.  Select your desired password settings:
    * Adjust the "Password length" (4-20).
    * Check or uncheck the boxes for uppercase, lowercase, numbers, and symbols.
3.  Click the **"Generate"** button to create a new password.
4.  The new password will appear in the text area.
5.  Click the **"Copy"** button to copy the password to your clipboard.
6.  Use the toggle in the top-right corner to switch between light and dark themes.

## How It Works

The password generation logic in `script.js` works as follows:

1.  An event listener on the "Generate" button collects all the user's settings (length, and the four boolean toggles).
2.  It creates an array of functions to call based on which checkboxes are ticked (e.g., `getRandomUpper`, `getRandomLower`, etc.).
3.  It loops from 0 up to the desired `length`, incrementing by the number of *types* of characters selected (e.g., if uppercase and numbers are on, it increments by 2).
4.  Inside the loop, it calls one of each selected random character function, building up a password string.
5.  Finally, it slices the generated string from the beginning to the exact `length` specified by the user and displays it.
