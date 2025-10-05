# Portfolio Website - Vanilla HTML/CSS/JavaScript Version

## 📁 Folder Structure

```
portfolio/
├── index.html              # Main HTML file (renamed from portfolio.html)
├── css/
│   └── style.css          # All styles and design system
├── js/
│   └── main.js            # All JavaScript functionality
└── images/
    ├── logo.png           # Logo image
    ├── profile.jpg        # Profile/about image
    ├── project1.jpg       # Project 1 screenshot
    ├── project2.jpg       # Project 2 screenshot
    └── project3.jpg       # Project 3 screenshot
```

## 🚀 Features

### Design System
- **CSS Variables** for consistent theming (colors, gradients, shadows)
- **HSL Color Format** for easy color manipulation
- **Responsive Design** that works on all devices
- **Glassmorphism Navbar** with backdrop blur effect
- **Smooth Animations** and transitions

### Sections
1. **Navigation Bar**
   - Fixed glassmorphism navbar
   - Smooth scroll navigation
   - Mobile-responsive menu
   - Animated hover effects

2. **Hero Section**
   - Gradient background
   - Animated scroll down button
   - Call-to-action buttons

3. **About Section**
   - Profile image with glow effect
   - Professional bio

4. **Skills Section**
   - Grid layout with 6 skill cards
   - Icon SVGs inline
   - Hover animations

5. **Projects Section**
   - 3 project showcases
   - Project images
   - Tags and buttons

6. **Resume Section**
   - Download button
   - Clean card design

7. **Contact Section**
   - Email and phone information
   - Social media links
   - Hover effects

8. **Footer**
   - Copyright information
   - Dynamic year

## 🎨 Customization

### Colors
Edit the CSS variables in `css/style.css`:
```css
:root {
    --primary: 250, 70%, 55%;
    --primary-glow: 260, 80%, 65%;
    --accent: 280, 60%, 60%;
    /* Add more custom colors */
}
```

### Content
Edit text directly in `index.html`:
- Update name, title, bio
- Change email, phone, social links
- Modify project descriptions
- Add/remove skill cards

### Images
Replace images in the `images/` folder:
- `logo.png` - Your logo
- `profile.jpg` - Your photo
- `project1.jpg`, `project2.jpg`, `project3.jpg` - Project screenshots

## 📦 External Dependencies

This portfolio uses **NO external CDN dependencies**. All functionality is built with vanilla JavaScript and CSS, including:
- ✅ SVG icons inline (no icon library needed)
- ✅ Google Fonts (Inter) via CDN link in HTML
- ✅ Pure CSS animations
- ✅ Native JavaScript for interactivity

## 🌐 Browser Support

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers

## 🚀 Deployment

### Option 1: Simple Hosting
Upload all files to any web hosting service:
1. Upload `portfolio.html` (rename to `index.html`)
2. Upload `css/` folder
3. Upload `js/` folder
4. Upload `images/` folder

### Option 2: GitHub Pages
1. Create a new repository
2. Push all files
3. Rename `portfolio.html` to `index.html`
4. Enable GitHub Pages in repository settings

### Option 3: Netlify/Vercel
1. Drag and drop the entire folder
2. Rename `portfolio.html` to `index.html`
3. Site will be live instantly

## 📝 To-Do for Production

1. **Add Resume PDF**
   - Add your resume PDF to the project
   - Update `downloadResume()` function in `js/main.js`

2. **Update Social Links**
   - Replace placeholder links in `index.html` (or portfolio.html)
   - GitHub, LinkedIn, Twitter URLs

3. **SEO Optimization**
   - Update meta descriptions
   - Add Open Graph image
   - Create sitemap.xml
   - Add robots.txt (already exists)

4. **Performance**
   - Optimize images (compress JPG/PNG)
   - Consider WebP format for images
   - Add lazy loading for images below fold

5. **Analytics** (Optional)
   - Add Google Analytics code
   - Add privacy policy if needed

## 🛠️ JavaScript Features

The `js/main.js` file includes:
- Navbar scroll effect (glassmorphism + shadow)
- Mobile menu toggle
- Smooth scrolling to sections
- Active nav link highlighting
- Intersection Observer for scroll animations
- Resume download functionality
- Dynamic year in footer

## 💡 Tips

1. **Rename File**: Rename `portfolio.html` to `index.html` for deployment
2. **Test Locally**: Open `portfolio.html` directly in browser or use a local server
3. **Customize**: All styles are in one CSS file for easy customization
4. **Modern Syntax**: Uses modern JavaScript (ES6+) and CSS features

## 📞 Support

For questions about customization:
1. Check the comments in the code
2. All sections are clearly labeled
3. CSS is organized by component
4. JavaScript functions are documented

---

**Built with ❤️ using HTML, CSS, and JavaScript**
