# HTML and CSS Fundamentals Using Selectors

## Lab Title
**HTML and CSS Fundamentals Using Selectors**

## Assignment Description
This lab assignment demonstrates the fundamental concepts of HTML structure and CSS selectors. The project creates a Student Profile Web Page for an academic institution, showcasing student information, enrolled courses, hobbies, and contact details. The webpage is developed using only HTML and external CSS, with a strict focus on selector usage.

## Learning Objectives
- Create a well-structured HTML document
- Use semantic HTML elements correctly
- Apply CSS using element, class, ID, group, and descendant selectors
- Maintain separation between content and presentation
- Inspect and analyze applied CSS using browser developer tools

## Project Structure
```
student-profile/
├── index.html      # Main HTML file with semantic structure
├── style.css       # External CSS file with all selectors
└── README.md       # This documentation file
```

## HTML Structure
The `index.html` file includes the following sections:

1. **Header Section**
   - College Name (h1 heading)
   - Page Title (h2 heading)

2. **Student Information Section**
   - Student Name (with ID selector)
   - Roll Number
   - Program
   - Semester

3. **Course Information Section**
   - List of 6 enrolled courses (ordered list)

4. **Hobbies Section**
   - List of 5 hobbies (unordered list)

5. **Contact Information Section**
   - Email address
   - Phone number

6. **Footer Section**
   - Copyright information

## CSS Selectors Used

### 1. Universal Selector (*)
- Resets default margin and padding for all elements
- Applied in: `style.css` line 1-4

### 2. Element Selectors
- `h1`: Styles all level-one headings (centered, specific color)
- `p`: Styles all paragraph elements (font size, line height)
- `header`, `main`, `footer`: Styles semantic HTML elements
- Applied throughout `style.css`

### 3. Class Selector (.section-box)
- Reusable class for styling all sections
- Applied to: All section elements in HTML
- Provides: Border, padding, margin, background color, border-radius, box-shadow

### 4. ID Selector (#student-name)
- Distinct styling for student name
- Applied to: Student name span element
- Provides: Unique color (red), bold font weight, larger font size

### 5. Group Selector (h2, h3)
- Applies common styles to level-two and level-three headings
- Provides: Color, margin, font weight

### 6. Descendant Selectors
- `.course-list li`: Styles list items inside course list (green color, bold)
- `.hobbies-list li`: Styles list items inside hobbies list (purple color, italic)

## Inspection Task Documentation

### Class Selector Example
**Element:** `<section class="section-box">`
- **Location:** Multiple sections in the HTML file
- **CSS Rule:** `.section-box` in `style.css`
- **How to Identify:** 
  1. Open the webpage in a browser
  2. Right-click on any section and select "Inspect"
  3. In the Elements panel, you'll see `class="section-box"`
  4. In the Styles panel, you'll see the `.section-box` rule applied

### ID Selector Example
**Element:** `<span id="student-name">John Michael Smith</span>`
- **Location:** Student Information Section
- **CSS Rule:** `#student-name` in `style.css`
- **How to Identify:**
  1. Open the webpage in a browser
  2. Right-click on the student name and select "Inspect"
  3. In the Elements panel, you'll see `id="student-name"`
  4. In the Styles panel, you'll see the `#student-name` rule applied with red color and bold font

## Steps to Run the Project

### Prerequisites
- A modern web browser (Google Chrome, Mozilla Firefox, or equivalent)
- No additional software or server required

### Running Instructions

1. **Navigate to Project Directory**
   ```bash
   cd student-profile
   ```

2. **Open the HTML File**
   - **Method 1:** Double-click `index.html` to open in your default browser
   - **Method 2:** Right-click `index.html` → "Open with" → Choose your browser
   - **Method 3:** Drag and drop `index.html` into an open browser window
   - **Method 4:** In browser, press `Ctrl + O` (or `Cmd + O` on Mac) and select `index.html`

3. **View the Webpage**
   - The Student Profile page will display with all sections styled using CSS
   - All styles are applied from the external `style.css` file

4. **Inspect CSS Selectors (Required Task)**
   - Right-click on any element and select "Inspect" or "Inspect Element"
   - In the Developer Tools:
     - **Elements/Inspector Panel:** Shows the HTML structure
     - **Styles Panel:** Shows all CSS rules applied to the selected element
   - Identify elements using class selector (`.section-box`)
   - Identify elements using ID selector (`#student-name`)

## Screenshots Required

Please take screenshots of the following for submission:

1. **Full Page Screenshot**
   - Shows the complete Student Profile webpage
   - Demonstrates all sections and styling

2. **Browser Developer Tools - Class Selector**
   - Screenshot showing an element with `class="section-box"` selected
   - Styles panel showing the `.section-box` CSS rule
   - Highlight the class selector in the HTML and CSS

3. **Browser Developer Tools - ID Selector**
   - Screenshot showing the element with `id="student-name"` selected
   - Styles panel showing the `#student-name` CSS rule
   - Highlight the ID selector in the HTML and CSS

4. **File Structure Screenshot**
   - Shows the project folder structure (index.html, style.css, README.md)

## Code Organization

- **Separation of Concerns:** HTML structure is completely separated from CSS styling
- **Semantic HTML:** Uses proper semantic elements (header, main, section, footer)
- **External CSS:** All styles are in `style.css` file (no inline or internal CSS)
- **Comments:** HTML includes comments identifying class and ID selector examples
- **Readability:** Code is well-formatted and organized

## Constraints Followed

✅ No inline CSS  
✅ No internal style tags  
✅ No JavaScript  
✅ No advanced CSS (Flexbox, Grid, Media Queries, Animations)  
✅ Only basic CSS selectors used  
✅ External CSS file only  

## Technologies Used

- **HTML5** - Semantic markup language
- **CSS3** - Styling with basic selectors only
- **Web Browser** - For rendering and inspection

## Browser Compatibility

Tested and compatible with:
- Google Chrome (latest version)
- Mozilla Firefox (latest version)
- Microsoft Edge (latest version)
- Safari (latest version)

## Evaluation Criteria Coverage

- ✅ **HTML Structure and Semantics (10 Marks)** - Proper semantic elements used
- ✅ **CSS Selector Usage (15 Marks)** - All required selectors implemented
- ✅ **Inspection Task Completion (5 Marks)** - Comments added identifying selectors
- ✅ **Code Organization and Readability (5 Marks)** - Clean, well-organized code

## Academic Integrity

This work is submitted as original academic work. All code has been written following the assignment requirements and constraints.

## Student Details
- **Name:** Utsab Acharya
- **Roll Number:** 2410412031
- **Program:** Bachelor of Science in Computer Science
- **Semester:** 4th Semester

## Date
January 2024

