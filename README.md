# EncodedBytes - Official Website

![EncodedBytes](https://img.shields.io/badge/EncodedBytes-IT%20%7C%20AI%20%7C%20DevOps-blue)
![Jekyll](https://img.shields.io/badge/Built%20with-Jekyll-red)
![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-green)

Professional website for EncodedBytes - Expert solutions in Information Technology, Artificial Intelligence, Systems Administration, and DevOps.

## 🚀 Features

- **Modern Design**: Clean, professional design with smooth animations
- **Responsive**: Mobile-first approach, works on all devices
- **SEO Optimized**: Meta tags, Open Graph, and semantic HTML
- **Fast Performance**: Optimized assets and lazy loading
- **Accessibility**: WCAG compliant with keyboard navigation support
- **Interactive**: Engaging user experience with smooth scrolling and animations

## 🛠️ Technologies

- **Jekyll**: Static site generator
- **HTML5**: Semantic markup
- **CSS3**: Modern styling with CSS Grid and Flexbox
- **JavaScript**: Vanilla JS for interactivity
- **GitHub Pages**: Hosting

## 📦 Installation

### Prerequisites

- Ruby 2.7+
- Bundler
- Git

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/encodedbytes/encodedbytes.github.io.git
cd encodedbytes.github.io
```

2. Install dependencies:
```bash
bundle install
```

3. Run the development server:
```bash
bundle exec jekyll serve
```

4. Visit `http://localhost:4000` in your browser

## 📁 Project Structure

```
encodedbytes.github.io/
├── assets/
│   ├── css/
│   │   └── main.css
│   └── js/
│       └── main.js
├── images/
│   ├── logo.svg
│   ├── apple-touch-icon.png
│   └── og-image.png
├── _config.yml
├── CNAME
├── favicon.ico
├── Gemfile
├── index.html
└── README.md
```

## 🎨 Customization

### Colors

Edit CSS variables in `assets/css/main.css`:

```css
:root {
    --primary-color: #3b82f6;
    --secondary-color: #10b981;
    --accent-color: #8b5cf6;
    /* ... */
}
```

### Content

- **Company Info**: Edit `_config.yml`
- **Page Content**: Edit `index.html`
- **Styles**: Modify `assets/css/main.css`
- **Scripts**: Update `assets/js/main.js`

### Contact Form

The contact form posts to [Formspree](https://formspree.io/) (form ID set in the `action` attribute in `index.html`) and is submitted in the background by `assets/js/main.js`, showing an inline success or error message.

## 📝 Best Practices Implemented

- ✅ Semantic HTML5
- ✅ Mobile-first responsive design
- ✅ SEO optimization
- ✅ Performance optimization
- ✅ Accessibility (WCAG 2.1)
- ✅ Cross-browser compatibility
- ✅ Clean, maintainable code
- ✅ Progressive enhancement

## 🔒 Security

- No external dependencies vulnerabilities
- Content Security Policy ready
- HTTPS enforced via GitHub Pages
- No sensitive data exposure

## 📄 License

Copyright © 2025 EncodedBytes. All rights reserved.

## 🤝 Contributing

This is a private company website. For business inquiries, please contact us through the website.

## 📧 Contact

- **Email**: support@encodedbytes.com
- **GitHub**: [@encodedbytes](https://github.com/encodedbytes)

---

Built with ❤️ by EncodedBytes Team
