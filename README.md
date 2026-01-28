# Sania Iftikhar - Personal Portfolio Website

A beautiful, modern, and fully responsive portfolio website built with HTML, CSS, and JavaScript.

## ✨ Features

- **Fully Responsive Design** - Works perfectly on all devices (desktop, tablet, mobile)
- **Light/Dark Mode Toggle** - Seamless theme switching with saved preferences
- **Smooth Animations** - Elegant fade-in, slide-in, and hover effects
- **Sticky Navigation** - Smooth scrolling with active link highlighting
- **Back to Top Button** - Easy navigation for better user experience
- **Modern UI/UX** - Clean, minimalistic, and professional design
- **Premium Typography** - Using Cormorant Garamond and Montserrat fonts
- **Optimized Performance** - Fast loading and smooth interactions

## 📁 File Structure

```
portfolio/
│
├── index.html          # Main HTML file
├── style.css           # All CSS styles
├── script.js           # JavaScript functionality
├── profile.jpg         # Your profile image (add this)
└── README.md           # This file
```

## 🚀 Quick Setup

### Step 1: Add Your Profile Image

1. **Prepare your profile photo:**
   - Use a professional, clear headshot
   - Recommended size: 800x800 pixels or larger
   - Supported formats: .jpg, .jpeg, or .png

2. **Save the image:**
   - Name it: `profile.jpg` (or keep your original name)
   - Place it in the same folder as your HTML file

3. **Update the HTML if needed:**
   - If you use a different filename, update these lines in `index.html`:
   ```html
   <!-- Line 64 in Hero Section -->
   <img src="your-image-name.jpg" alt="Sania Iftikhar" class="profile-img">
   
   <!-- Line 92 in About Section -->
   <img src="your-image-name.jpg" alt="Sania Iftikhar" class="about-img">
   ```

### Step 2: Open the Website

Simply double-click `index.html` to open it in your default browser.

Alternatively:
- Right-click `index.html` → Open with → Choose your browser

## 🎨 Customization Guide

### Changing Colors

Edit the CSS variables in `style.css` (lines 11-33):

```css
:root {
    --accent-primary: #8B7355;    /* Main accent color */
    --accent-secondary: #A68A6D;  /* Secondary accent */
    --accent-light: #D4C4B0;      /* Light accent */
}
```

**Popular color schemes:**
- **Professional Blue:** `#2563EB`, `#3B82F6`, `#93C5FD`
- **Creative Purple:** `#7C3AED`, `#8B5CF6`, `#C4B5FD`
- **Modern Green:** `#059669`, `#10B981`, `#6EE7B7`

### Changing Fonts

The website uses:
- **Display Font:** Cormorant Garamond (elegant serif)
- **Body Font:** Montserrat (clean sans-serif)

To change fonts:

1. **Visit Google Fonts:** https://fonts.google.com
2. **Select your fonts** and copy the `<link>` tag
3. **Replace line 11-13** in `index.html` with your new font link
4. **Update CSS variables** in `style.css` (lines 21-22):
```css
--font-display: 'YourDisplayFont', serif;
--font-body: 'YourBodyFont', sans-serif;
```

### Adding Your Projects

Edit the project cards in `index.html` (starting around line 248):

```html
<div class="project-card">
    <div class="project-image">
        <img src="your-project-image.jpg" alt="Project Name">
        ...
    </div>
    <div class="project-content">
        <h3 class="project-title">Your Project Title</h3>
        <p class="project-description">
            Describe your project here...
        </p>
        <div class="project-tags">
            <span class="tag">Technology 1</span>
            <span class="tag">Technology 2</span>
        </div>
    </div>
</div>
```

**Free stock images for projects:**
- https://unsplash.com
- https://pexels.com
- https://pixabay.com

## 📱 Responsive Breakpoints

The website adapts to these screen sizes:
- **Desktop:** 1200px and above
- **Tablet:** 968px - 1199px
- **Mobile:** 640px - 967px
- **Small Mobile:** Below 640px

## 🌐 Deployment Options

### Option 1: GitHub Pages (Free)

1. Create a GitHub account at https://github.com
2. Create a new repository named `your-username.github.io`
3. Upload all files (index.html, style.css, script.js, profile.jpg)
4. Your site will be live at: `https://your-username.github.io`

### Option 2: Netlify (Free)

1. Visit https://www.netlify.com
2. Sign up for a free account
3. Drag and drop your project folder
4. Get instant live URL

### Option 3: Vercel (Free)

1. Visit https://vercel.com
2. Sign up with GitHub
3. Import your repository
4. Automatic deployment on every update

## 🔧 Browser Support

Works perfectly on:
- ✅ Chrome (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Opera

## 📝 Adding More Sections

To add new sections, follow this template in `index.html`:

```html
<section id="section-name" class="section-name">
    <div class="container">
        <div class="section-header">
            <span class="section-label">Label Text</span>
            <h2 class="section-title">Section Title</h2>
        </div>
        <!-- Your content here -->
    </div>
</section>
```

Don't forget to:
1. Add the section link to navigation (line 27-33)
2. Add corresponding CSS styles in `style.css`

## 💡 Tips for Best Results

1. **Optimize Images:**
   - Compress images before uploading using TinyPNG.com
   - Keep images under 500KB for faster loading

2. **Test Responsiveness:**
   - Use browser DevTools (F12) to test mobile views
   - Test on actual mobile devices

3. **SEO Optimization:**
   - Update the `<title>` tag (line 6)
   - Add meta description for better search rankings

4. **Accessibility:**
   - Always use descriptive `alt` text for images
   - Maintain good color contrast
   - Test with keyboard navigation (Tab key)

## 🎯 Next Steps

1. ✅ Add your profile image
2. ✅ Customize colors to match your brand
3. ✅ Add your actual project details
4. ✅ Test on different devices
5. ✅ Deploy to the web
6. ✅ Share your portfolio link!

## 🆘 Troubleshooting

**Images not showing?**
- Check file path is correct
- Ensure image is in the same folder
- Try using relative path: `./profile.jpg`

**Theme toggle not working?**
- Clear browser cache (Ctrl + Shift + Delete)
- Check browser console for errors (F12)

**Mobile menu not opening?**
- Ensure JavaScript file is linked correctly
- Check for JavaScript errors in console

## 📧 Support

If you need help customizing this portfolio:
- Email: saniaiftikhar03@gmail.com
- LinkedIn: https://www.linkedin.com/in/sania-jutt-4414a5351

## 📄 License

This template is free to use for personal projects.

---

**Built with ❤️ for Sania Iftikhar**
*Last Updated: January 2025*
