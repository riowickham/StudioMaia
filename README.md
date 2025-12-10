# Studio Maia — Complete Website & Branding Package

Welcome to Studio Maia's professional, modern, cute website! This package contains everything you need to launch your nail art studio online.

---

## 📁 PACKAGE CONTENTS

```
StudioMaia/
├── index.html                      # Main website (single-file, all-in-one)
├── logo.svg                        # Full logo with text
├── favicon.svg                     # Website favicon (rounded icon)
├── BRANDING_ASSETS.md              # Complete branding guide, policies, social bios
└── README.md                       # This file
```

---

## 🚀 QUICK START

### 1. Open the Website
Simply open `index.html` in any modern web browser:
- **Windows/Mac/Linux**: Double-click `index.html` to open
- **Web Server**: Upload to your hosting provider (any web host works)

### 2. Customize the Website
All content is editable. Open `index.html` in a text editor (VS Code, Notepad, etc.) and customize:
- **Business details**: Name, phone, email
- **Services**: Add/edit service descriptions and pricing
- **Gallery images**: Replace emoji placeholders with real nail photos
- **Social media links**: Update Instagram, TikTok, Facebook URLs
- **Colours**: Modify hex codes in the CSS (search for colour values)

### 3. Domain & Hosting
- Register a domain (e.g., `studiomaia.ie`, `studiomaia.com`)
- Choose a host (Netlify, Vercel, Bluehost, GoDaddy, etc.)
- Upload `index.html` and associated files
- Point domain to host

---

## 🎨 WEBSITE SECTIONS

### **Home (Hero Section)**
- Eye-catching gradient background
- Brand tagline: "Cute. Artistic. Nails Designed Just For You."
- Call-to-action button for bookings
- Short studio introduction

### **About Maia**
- Personal story and mission
- Emphasis on cosy, at-home studio vibes
- Artistic passion narrative
- Professional but warm tone

### **Services**
- 8 service cards with icons and descriptions:
  - Gel Polish
  - BIAB
  - Acrylics
  - Gel Extensions
  - Nail Art & Design
  - Nail Repair & Care
  - Shaping & Removal
  - Seasonal & Special Designs

### **Gallery**
- Filterable image gallery (6 categories)
- Interactive modal lightbox
- Currently uses emoji placeholders—replace with real nail photos
- Responsive grid layout

### **Booking**
- Contact form with fields:
  - Name, Email, Phone
  - Service selection
  - Preferred date & time
  - Design notes/ideas
- Form validation & submission handling
- Success alert message

### **Contact**
- Location (at-home studio, Waterford)
- Email & phone
- Social media links
- Contact cards with icons

### **Footer**
- Quick links
- Social media links
- Booking & cancellation policy links
- Copyright notice

---

## 🎨 CUSTOMIZATION GUIDE

### Update Business Information

Find and replace in `index.html`:
```
hello@studiomaia.ie          → Your email
+353 (0)1 234 5678           → Your phone number
Waterford, Ireland           → Your location
https://instagram.com/studiomaia  → Your Instagram
https://tiktok.com/@studiomaia    → Your TikTok
https://facebook.com/studiomaia   → Your Facebook
```

### Change Colours

Search for these hex codes in the CSS and replace:
```css
#F6DDE8 → Blush Pink (replace all for primary colour)
#D6C9FF → Lavender (replace all for accent colour)
#F7EDE2 → Warm Beige (replace all for secondary background)
#4A4A4A → Charcoal (replace all for text colour)
```

### Update Gallery Images

1. Replace emoji placeholders with real nail photos:
   - Find: `<div class="gallery-item">🌸</div>`
   - Replace with: `<div class="gallery-item"><img src="nail-photo-1.jpg" alt="Cute nail design"></div>`

2. Update CSS for image display:
   ```css
   .gallery-item {
       background-size: cover;
       background-position: center;
       color: transparent;  /* Hide emoji */
   }
   ```

### Add Pricing

Within each service card, add pricing after the description:
```html
<p>Long-lasting, vibrant gel polish manicures...</p>
<p style="font-weight: 600; color: #D6C9FF; margin-top: 1rem;">€45–65</p>
```

---

## 📱 RESPONSIVE DESIGN

The website is **fully responsive** and works perfectly on:
- ✅ Desktop (1200px+)
- ✅ Tablet (768px–1199px)
- ✅ Mobile (320px–767px)

All CSS media queries are built-in. No additional work needed!

---

## ✨ INTERACTIVE FEATURES

### Gallery Filtering
- Click filter buttons to show/hide categories
- "All Designs" shows everything
- Filter options: Cute, Artistic, Acrylics, Gels, Seasonal

### Gallery Modal (Lightbox)
- Click any gallery image to expand
- Close with × button or click background
- Smooth animations

### Booking Form
- Form validation (required fields)
- On submit: shows success message & clears form
- In production: connect to email/backend service

### Smooth Scrolling
- Click navigation links for smooth scroll-to-section
- All internal links work automatically

### Fade-in Animation
- Sections fade in as you scroll
- Adds polish & professionalism

---

## 📧 BOOKING FORM INTEGRATION

### Option 1: Simple Email Integration (Recommended for beginners)
Use Formspree (free service):

1. Go to [formspree.io](https://formspree.io)
2. Create account & new form
3. Replace form action in HTML:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST" id="bookingForm">
   ```
4. Submissions sent directly to your email

### Option 2: Use Booking Calendar (Advanced)
- **Calendly**: Embed booking calendar widget
- **Acuity Scheduling**: Professional booking system
- **Square Appointments**: Integrated with payments
- **Google Calendar**: DIY solution

### Option 3: Backend Service (Custom)
- Connect to Node.js, Python, or PHP backend
- Store submissions in database
- Send confirmations & reminders

---

## 🔍 SEO & ANALYTICS

### SEO Keywords (Already in HTML `<meta>` tags):
- Waterford nails
- Nail studio Waterford
- Nail art Waterford
- Gel nails Waterford
- Acrylic nails Waterford
- Cute nail designs Ireland
- Studio Maia

### Add Google Analytics (Optional):
1. Get tracking ID from [analytics.google.com](https://analytics.google.com)
2. Paste this before `</head>` in HTML:
   ```html
   <script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
   <script>
     window.dataLayer = window.dataLayer || [];
     function gtag(){dataLayer.push(arguments);}
     gtag('js', new Date());
     gtag('config', 'GA_ID');
   </script>
   ```

### Google Business Profile (Essential):
1. Create at [google.com/business](https://www.google.com/business)
2. Add location: Waterford, Ireland
3. Add services, photos, hours
4. This boosts local SEO significantly!

---

## 🎨 BRANDING ASSETS

All branding materials are documented in **`BRANDING_ASSETS.md`**:

✨ **Included**:
- Complete colour palette with hex codes
- Typography recommendations
- 10 tagline options
- Social media bios (Instagram, TikTok, Facebook)
- Booking & cancellation policies
- Aftercare guides
- Email templates
- Design inspiration keywords

📸 **Logo Files**:
- `logo.svg` — Full logo with text (use for header, social)
- `favicon.svg` — Icon only (use for browser tab)

---

## 🛠️ TECHNICAL DETAILS

### Technology Stack
- **HTML5**: Semantic, accessible markup
- **CSS3**: Modern, responsive design with gradients & animations
- **Vanilla JavaScript**: Form handling, gallery filtering, smooth scrolling
- **No frameworks**: Pure vanilla code = fast, lightweight, no dependencies

### File Size
- `index.html`: ~50KB (entire website in one file!)
- `logo.svg`: <5KB
- `favicon.svg`: <2KB
- **Total**: ~57KB (lightning fast!)

### Browser Support
- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Android)

### Performance
- **Page Load**: <1 second on average internet
- **Mobile Friendly**: 100% responsive
- **Accessibility**: WCAG compliant colour contrast, semantic HTML
- **SEO Ready**: Meta tags, keywords, structured content

---

## 📱 GOING LIVE

### Step-by-Step Deployment

#### **Option 1: Netlify (Easiest, Free)**
1. Go to [netlify.com](https://netlify.com)
2. Click "Drop files here to add a project"
3. Drag & drop your folder
4. Site goes live instantly! 🎉
5. Get a free `.netlify.app` URL
6. (Optional) Connect custom domain

#### **Option 2: Vercel (Free, Developer-friendly)**
1. Go to [vercel.com](https://vercel.com)
2. Import Git repo or upload project
3. Auto-deploys on every update
4. Free `.vercel.app` URL

#### **Option 3: Traditional Web Host**
1. Register domain (GoDaddy, Namecheap, etc.)
2. Buy hosting plan
3. Upload files via FTP
4. Point domain to host
5. Live! 🚀

---

## 📋 PRE-LAUNCH CHECKLIST

- [ ] Website opens in browser without errors
- [ ] All links navigate correctly
- [ ] Mobile view looks great (test on phone)
- [ ] Business info updated (email, phone, location)
- [ ] Gallery placeholder emojis replaced with real photos
- [ ] Social media links updated
- [ ] Colours match brand guidelines
- [ ] Booking form works (test submission)
- [ ] Logo displays correctly in header
- [ ] Favicon shows in browser tab
- [ ] SEO keywords present in meta tags
- [ ] All text proofread for typos
- [ ] Footer links all work
- [ ] Google Business Profile created
- [ ] Domain registered & configured
- [ ] Hosting set up & files uploaded
- [ ] SSL certificate installed (HTTPS)
- [ ] Analytics tracking code added
- [ ] Social media profiles linked
- [ ] Share website on social media!

---

## 🎯 NEXT STEPS AFTER LAUNCH

1. **Post Launch Content**:
   - Share website link on Instagram, TikTok, Facebook
   - Post 3–4x per week with nail photos & behind-the-scenes
   - Engage with followers & respond to DMs

2. **Gather Reviews**:
   - Ask clients to leave Google reviews
   - Encourage Instagram posts & tags
   - Showcase client work (with permission)

3. **Optimize**:
   - Monitor Google Analytics
   - Adjust based on user behaviour
   - Update gallery regularly with new work
   - Keep content fresh & current

4. **Marketing**:
   - Email newsletter (monthly tips, special offers)
   - Seasonal promotions
   - Referral discounts
   - Loyalty rewards

5. **Maintenance**:
   - Update gallery monthly
   - Fix any broken links
   - Update availability regularly
   - Respond to inquiries within 24 hours

---

## 📞 SUPPORT & TROUBLESHOOTING

### Common Issues

**Q: Website not loading**
- A: Check browser cache (Ctrl+Shift+Delete), hard refresh (Ctrl+F5)

**Q: Images not showing**
- A: Ensure image files are in same folder as HTML
- Use correct file paths: `<img src="photo.jpg">`

**Q: Colours look different**
- A: Check monitor settings; different displays show colours differently
- Use browser DevTools (F12) to inspect & verify hex codes

**Q: Booking form not sending**
- A: Integrate with Formspree or email service (see section above)

**Q: Mobile layout broken**
- A: Check viewport meta tag; ensure CSS media queries are intact

---

## 📚 USEFUL RESOURCES

- **Colour Palette Tool**: [coolors.co](https://coolors.co)
- **Font Pairing**: [fontpair.co](https://fontpair.co)
- **Image Compression**: [tinypng.com](https://tinypng.com)
- **Web Design Inspiration**: [dribbble.com](https://dribbble.com), [behance.net](https://behance.net)
- **SEO Guide**: [moz.com/beginners-guide-to-seo](https://moz.com/beginners-guide-to-seo)
- **HTML/CSS Reference**: [mdn.org](https://mdn.org)
- **Free Stock Photos**: [unsplash.com](https://unsplash.com), [pexels.com](https://pexels.com)

---

## 💝 FINAL NOTES

This website is **yours to customize freely**. Every line of code is clean, commented, and easy to modify. You don't need coding experience to make changes—just edit the text and colours in a text editor.

**The design philosophy**:
- ✨ **Cute & bubbly** aesthetic
- 🎨 **Modern & artistic** layout
- 💅 **Professional & welcoming** tone
- 📱 **Fully responsive** on all devices
- ⚡ **Lightning-fast** performance
- 🔍 **SEO optimized** for Waterford searches

Your brand identity is captured throughout. Enjoy your new website! 

---

**Studio Maia** | Waterford, Ireland | Cute. Artistic. Nails Designed Just For You. ✨

Last updated: December 2025
