# Welcome to DevPad Wiki! 👋

DevPad is a beginner-friendly code editor designed to help you learn web development easily. This wiki will guide you through everything you need to know.

## Quick Navigation

- [Getting Started](./Getting-Started) - Learn how to start using DevPad
- [Basic Tutorial](./Basic-Tutorial) - Your first webpage with DevPad
- [Features Guide](./Features-Guide) - Explore DevPad's features
- [Keyboard Shortcuts](./Keyboard-Shortcuts) - Learn helpful shortcuts
- [Tips and Tricks](./Tips-and-Tricks) - Useful tips for beginners
- [FAQ](./FAQ) - Common questions and answers

## Why DevPad?

DevPad is perfect for beginners because:
- No installation needed - just open and start coding
- See your changes instantly
- Simple, clean interface without distractions
- Learn HTML, CSS, and JavaScript basics easily
- Save and share your work with friends

## Need Help?

- Check our [FAQ](./FAQ) page
- Visit [Basic Tutorial](./Basic-Tutorial) for step-by-step guidance
- Create an [issue](../../issues) if you find a problem

# Getting Started with DevPad 🚀

Welcome to DevPad! Let's get you started with web development.

## Starting DevPad

1. Download DevPad from the [releases page](../../releases)
2. Unzip the files
3. Open `index.html` in your browser
   - Double-click the file, or
   - Drag it into your browser window

## Understanding the Interface

DevPad has three main panels:

### 1. HTML Panel 📝
- Where you write your webpage structure
- Use tags like `<h1>`, `<p>`, `<div>`
- Example:
  ```html
  <h1>My First Webpage</h1>
  <p>Hello, World!</p>
  ```

### 2. CSS Panel 🎨
- Where you style your webpage
- Make things colorful and organized
- Example:
  ```css
  h1 {
    color: blue;
    text-align: center;
  }
  ```

### 3. JavaScript Panel ⚡
- Where you add interactivity
- Make your webpage respond to actions
- Example:
  ```javascript
  document.querySelector('h1').onclick = function() {
    alert('Hello!');
  }
  ```

### Preview Panel 👀
- Shows how your webpage looks
- Updates automatically as you type
- Test your webpage here

## Basic Controls

- **Save**: Click the 💾 icon or press Ctrl+S
- **Change Theme**: Click the 🎨 icon
- **Reset**: Click the 🔄 icon to start fresh
- **Share**: Click the 📤 icon to share your work

## Next Steps

1. Try our [Basic Tutorial](./Basic-Tutorial)
2. Explore [Features Guide](./Features-Guide)
3. Learn [Keyboard Shortcuts](./Keyboard-Shortcuts)

## Need Help?

- Check our [FAQ](./FAQ)
- Look at [Tips and Tricks](./Tips-and-Tricks)
- Ask questions in [Issues](../../issues)

# Basic Tutorial: Create Your First Webpage 🎨

Let's create a simple webpage together using DevPad!

## Project: Personal Introduction Card

We'll create a card that shows:
- Your name
- A brief bio
- Your favorite color

## Step 1: HTML Structure 📝

Copy this code into the HTML panel:

```html
<div class="card">
  <h1>Your Name</h1>
  <p class="bio">Web Developer in Training</p>
  <p class="favorite-color">My favorite color is blue!</p>
  <button id="changeColor">Change Color</button>
</div>
```

## Step 2: Adding Style 🎨

Copy this code into the CSS panel:

```css
.card {
  width: 300px;
  padding: 20px;
  margin: 20px auto;
  text-align: center;
  border-radius: 10px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.2);
  background-color: white;
}

h1 {
  color: #333;
  margin-bottom: 10px;
}

.bio {
  color: #666;
  font-style: italic;
}

.favorite-color {
  font-weight: bold;
  color: blue;
}

button {
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  background-color: #007bff;
  color: white;
  cursor: pointer;
}

button:hover {
  background-color: #0056b3;
}
```

## Step 3: Adding Interactivity ⚡

Copy this code into the JavaScript panel:

```javascript
const colors = ['blue', 'red', 'green', 'purple', 'orange'];
let currentColor = 0;

document.getElementById('changeColor').onclick = function() {
  currentColor = (currentColor + 1) % colors.length;
  const newColor = colors[currentColor];
  
  document.querySelector('.favorite-color').style.color = newColor;
  document.querySelector('.favorite-color').textContent = 
    `My favorite color is ${newColor}!`;
};
```

## Try It Out! 🎉

Now you should see:
1. A nicely styled card
2. Your name and bio
3. A button that changes the favorite color

## Customize It! 🎨

Try changing:
1. Your name in the HTML
2. The card width in CSS
3. The colors list in JavaScript

## What You Learned 📚

- HTML: Structure and elements
- CSS: Styling and layout
- JavaScript: Interactivity and events
- How they work together

## Next Steps 🚀

1. Try changing more styles
2. Add more buttons
3. Add your own features
4. Check out [Tips and Tricks](./Tips-and-Tricks)

Need help? Check our [FAQ](./FAQ) or ask in [Issues](../../issues)!

# Keyboard Shortcuts ⌨️

Learn these shortcuts to code faster in DevPad!

## Basic Shortcuts

### File Operations
- `Ctrl + S` - Save your work
- `Ctrl + O` - Open a saved project
- `Ctrl + N` - Start new project

### Editor Shortcuts
- `Ctrl + Z` - Undo
- `Ctrl + Y` - Redo
- `Ctrl + A` - Select all
- `Ctrl + C` - Copy
- `Ctrl + V` - Paste
- `Ctrl + X` - Cut

### Code Helpers
- `Tab` - Auto-indent
- `Shift + Tab` - Remove indent
- `Ctrl + /` - Comment/uncomment line
- `Ctrl + Space` - Show code suggestions

### Preview
- `F5` or `Ctrl + R` - Refresh preview
- `Ctrl + B` - Toggle preview panel

## HTML Shortcuts

### Quick Tags
- `!` then `Tab` - Create HTML template
- `.classname` then `Tab` - Create div with class
- `#idname` then `Tab` - Create div with ID

### Common Elements
- `a` then `Tab` - Create link
- `img` then `Tab` - Create image
- `div` then `Tab` - Create div
- `p` then `Tab` - Create paragraph

## Tips

1. Practice these shortcuts regularly
2. Start with the basic ones first
3. Add more as you get comfortable

Need more help? Check our [FAQ](./FAQ) or [Basic Tutorial](./Basic-Tutorial)!

# Frequently Asked Questions (FAQ) ❓

## General Questions

### What is DevPad?
DevPad is a simple, browser-based code editor designed specifically for beginners learning web development. It lets you write HTML, CSS, and JavaScript with instant preview.

### Do I need to install anything?
No! DevPad works right in your web browser. Just open the `index.html` file and start coding.

### Which browsers support DevPad?
DevPad works in all modern browsers:
- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari

### Is DevPad free?
Yes! DevPad is completely free and open source.

## Usage Questions

### How do I save my work?
Click the save icon (💾) or press `Ctrl + S`. Your work is also auto-saved in your browser.

### Can I share my projects?
Yes! Click the share icon (📤) to get a link or download your project.

### How do I start a new project?
Click the new file icon (📄) or press `Ctrl + N`.

### Why can't I see my changes in the preview?
Make sure:
1. Your code has no errors
2. The preview panel is open
3. Try refreshing with F5

## Learning Questions

### I'm new to coding. Where should I start?
1. Read our [Getting Started](./Getting-Started) guide
2. Follow the [Basic Tutorial](./Basic-Tutorial)
3. Practice with simple projects
4. Learn [Keyboard Shortcuts](./Keyboard-Shortcuts)

### What should I learn first?
1. Start with HTML - it's the structure
2. Add CSS for styling
3. Then learn JavaScript for interactivity

### Where can I find example projects?
Check our [Basic Tutorial](./Basic-Tutorial) for starter projects!

## Technical Questions

### My code isn't working! What should I do?
1. Check for spelling errors
2. Make sure all tags are closed
3. Look for error messages
4. Try the code in [Basic Tutorial](./Basic-Tutorial)

### Can I use external libraries?
Yes! Add them using CDN links in your HTML:
```html
<script src="https://cdn.example.com/library.js"></script>
```

### Still Need Help?
- Check our other [Wiki pages](./Home)
- Create an [Issue](../../issues)
- Follow our [Basic Tutorial](./Basic-Tutorial)
