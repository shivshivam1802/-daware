# Daware.in - Digital Marketing & Web Development Agency Landing Page

A modern, high-converting landing page for **Daware.in**, a full-service Digital Marketing, Web Development, Branding, and Growth Agency.

## 🎨 Features

### Design & UX
- **Premium, Clean Modern UI** - Professional design with smooth animations
- **Dark Blue & White Color Scheme** - With vibrant cyan and purple accents
- **Fully Responsive** - Mobile-first design that works on all devices
- **Smooth Animations & Micro-interactions** - Engaging user experience
- **Fast Loading** - Optimized for performance
- **Conversion-Focused Layout** - Strategic CTAs throughout

### Sections Included

1. **Navigation Bar** - Sticky navbar with smooth scrolling
2. **Hero Section** - Compelling headline with trust indicators
   - 100+ Clients Served
   - 500+ Campaigns Managed
   - ₹10Cr+ Ad Spend Managed
   - 4.9/5 Client Satisfaction

3. **Services** - 8 core services:
   - Meta Ads Management
   - Google Ads
   - Website Development
   - SEO Optimization
   - WhatsApp Marketing
   - Branding & Design
   - Lead Generation
   - Social Media Management

4. **Why Choose Us** - 6 key differentiators:
   - Results-Driven Strategy
   - Dedicated Account Manager
   - Transparent Reporting
   - Fast Support
   - ROI-Focused Campaigns
   - Growth at Scale

5. **Portfolio** - 6 successful project showcases with metrics

6. **Case Studies** - 3 detailed success stories with real numbers

7. **Testimonials** - 4 client reviews with ratings

8. **Process** - 5-step growth methodology:
   - Strategy Call
   - Research & Planning
   - Execution
   - Optimization
   - Growth & Scaling

9. **Pricing** - 3 flexible plans:
   - Starter Plan (₹25,000/month)
   - Growth Plan (₹65,000/month) - Most Popular
   - Enterprise Plan (Custom Quote)

10. **FAQ** - 8 comprehensive Q&As

11. **Final CTA** - Call-to-action section

12. **Footer** - Contact info, social links, quick navigation

### Interactive Features

- **Modal Popups** - For consultations and strategy calls
- **FAQ Accordion** - Expandable questions and answers
- **Form Validation** - Contact form with validation
- **Smooth Scrolling** - Anchor link navigation
- **Notification System** - Success messages
- **Floating WhatsApp Button** - Direct messaging button
- **Intersection Observer** - Lazy animations on scroll
- **Counter Animation** - Animated statistics

## 📁 Project Structure

```
-daware/
├── index.html          # Main HTML file
├── styles.css          # All styling
├── script.js           # JavaScript functionality
└── README.md           # Documentation
```

## 🚀 Getting Started

### Prerequisites
- A modern web browser
- No external dependencies required (uses CDN for Font Awesome icons)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/shivshivam1802/-daware.git
cd -daware
```

2. Open `index.html` in your browser:
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server

# Or simply open the file
open index.html
```

3. The site will be available at `http://localhost:8000`

## 📱 Responsive Breakpoints

- **Desktop**: 1200px+
- **Tablet**: 768px - 1199px
- **Mobile**: 480px - 767px
- **Small Mobile**: < 480px

## 🎯 Color Scheme

- **Primary**: #1a3a52 (Dark Blue)
- **Secondary**: #00d4ff (Cyan)
- **Accent**: #ff6b6b (Red)
- **Light**: #f8f9fa (Light Gray)
- **Dark**: #0f1419 (Almost Black)

## 🔧 Customization

### Update Contact Information
Edit the footer section in `index.html`:
```html
<a href="mailto:hello@daware.in">hello@daware.in</a>
<a href="tel:+919876543210">+91 98765 43210</a>
<a href="https://wa.me/919876543210">WhatsApp</a>
```

### Update Social Links
Modify the social media links in the footer:
```html
<a href="#" title="Facebook"><i class="fab fa-facebook-f"></i></a>
```

### Change Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary: #1a3a52;
    --secondary: #00d4ff;
    --accent: #ff6b6b;
    ...
}
```

### Customize Content
All content is in `index.html`. Simply find and replace text as needed.

## 📊 Performance Optimizations

- CSS Grid & Flexbox for efficient layouts
- Hardware-accelerated animations
- Minimal JavaScript for fast load times
- Optimized Font Awesome CDN usage
- Mobile-first responsive design
- Lazy loading support

## 🔐 Security Considerations

- Forms are client-side only (connect to backend)
- No sensitive data stored locally
- Ready for integration with backend services

## 📈 SEO Features

- Semantic HTML structure
- Proper heading hierarchy
- Meta tags support
- Fast loading speeds
- Mobile-friendly design
- Accessibility considerations

## 🎬 Animation Effects

- Floating cards in hero
- Smooth hover transitions
- Counter animations on scroll
- Modal slide-up animations
- Pulse effect on WhatsApp button
- Scroll-triggered element animations

## 📧 Form Integration

The forms are ready to be integrated with a backend service. Currently, they show success notifications. To connect to a backend:

1. Update form submission in `script.js`
2. Send data to your server endpoint
3. Implement email notifications

Example:
```javascript
// In script.js
const response = await fetch('/api/contact', {
    method: 'POST',
    body: JSON.stringify(data)
});
```

## 🤝 Contributing

Feel free to customize and improve this template for your needs!

## 📄 License

This template is free to use and modify.

## 📞 Support

For questions or customization needs, contact Daware.in:
- Email: hello@daware.in
- WhatsApp: +91 98765 43210

## 🎉 Credits

Built with modern web technologies:
- HTML5
- CSS3 (with custom properties)
- Vanilla JavaScript (ES6+)
- Font Awesome Icons

---

**Last Updated**: 2024
**Version**: 1.0.0
