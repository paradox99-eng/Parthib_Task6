# Task 6 - Laundry Mart Login Page

## Project Overview

This project is a simple **Laundry Mart Login Page** created using **HTML and CSS**.

The main purpose of this task is to practice **CSS Flexbox** and basic CSS styling by creating a split-screen login interface.

## Features

- Split-screen layout using Flexbox
- Laundry illustration on the left side
- Login form on the right side
- Email input field
- Password input field
- Forgot Password link
- Login button with hover effect
- Register Now link
- Full-screen layout using `100vh`
- Centered content using Flexbox
- Clean spacing and typography

## Technologies Used

- HTML5
- CSS3
- CSS Flexbox

## Page Structure

```text
Container
│
├── Left Section
│   └── Laundry Image
│
└── Right Section
    └── Login Box
        ├── Heading
        ├── Welcome Message
        ├── Email Input
        ├── Password Input
        ├── Forgot Password
        ├── Login Button
        └── Register Now
```

## CSS Concepts Used

### 1. Flexbox

The main container uses:

```css
.container {
    display: flex;
}
```

This places the left and right sections side by side.

Flexbox is also used to center the image and login form:

```css
display: flex;
justify-content: center;
align-items: center;
```

### 2. Full-Screen Layout

The sections use:

```css
height: 100vh;
```

This makes both sections cover the full height of the browser window.

### 3. Box Sizing

```css
* {
    box-sizing: border-box;
}
```

This makes width and height calculations easier by including padding and borders inside the element's dimensions.

### 4. Input Styling

The email and password fields are styled with:

- Fixed height
- Rounded corners
- No default border
- Padding
- Placeholder text styling

### 5. Button Hover Effect

The Login button changes color when the mouse is placed over it:

```css
.login-box button:hover {
    background-color: #0079bb;
}
```

## Project Files

```text
Task6/
│
├── index.html
├── style.css
└── laundry.webp
```

### `index.html`

Contains the structure of the login page.

### `style.css`

Contains all the styling and Flexbox layout.

### `laundry.webp`

The laundry illustration displayed in the left section.

## How to Run

1. Download or clone the project.
2. Make sure `index.html`, `style.css`, and `laundry.webp` are in the correct locations.
3. Open `index.html` in a web browser.

If using VS Code, you can use **Live Server** to preview the page.

## Learning Objective

The goal of this task is to understand and practice:

- HTML page structure
- CSS selectors
- CSS properties
- Flexbox
- `justify-content`
- `align-items`
- Width and height
- Margins and padding
- Input and button styling
- Hover effects

## Final Result

The final page contains a blue laundry illustration section on the left and a light-colored login section on the right, arranged using CSS Flexbox.
