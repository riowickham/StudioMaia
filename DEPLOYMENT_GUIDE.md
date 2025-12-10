# Studio Maia — Deployment & Launch Checklist

*Complete guide to taking your Studio Maia website live.*

---

## 🚀 PRE-LAUNCH CHECKLIST

### ✅ Website Testing (Do This First!)

- [ ] Open `index.html` in web browser
- [ ] Test on desktop computer
- [ ] Test on mobile phone (landscape & portrait)
- [ ] Test on tablet
- [ ] Check all navigation links work
- [ ] Test booking form submission
- [ ] Click all buttons & verify they work
- [ ] Check gallery filtering & modal lightbox
- [ ] Verify social media links are correct
- [ ] Check email link opens default mail client
- [ ] Test phone link on mobile (should dial)
- [ ] Verify hero image/mockup displays correctly
- [ ] Check footer links all work
- [ ] Test smooth scrolling on all anchor links

### ✅ Content Review & Customization

- [ ] Update business name (if not "Studio Maia")
- [ ] Update email address (`hello@studiomaia.ie`)
- [ ] Update phone number (`+353 (0)1 234 5678`)
- [ ] Update location description
- [ ] Update "About Maia" section with real story
- [ ] Review service descriptions are accurate
- [ ] Add pricing to services (if desired)
- [ ] Update social media handles (Instagram, TikTok, Facebook)
- [ ] Proofread all text for typos & grammar
- [ ] Check for brand voice consistency
- [ ] Verify all contact information is accurate
- [ ] Update any placeholder text

### ✅ Visual & Design

- [ ] Logo displays correctly in header
- [ ] Favicon shows in browser tab
- [ ] Colours look cohesive & professional
- [ ] No broken images or missing elements
- [ ] Text is readable (good contrast)
- [ ] Spacing & padding looks balanced
- [ ] Hover states work on buttons & links
- [ ] Gallery placeholder emojis (OR real photos if using)
- [ ] No weird layout breaks on any screen size
- [ ] Animations play smoothly

### ✅ SEO Preparation

- [ ] Meta title is compelling (35–60 characters)
- [ ] Meta description is engaging (120–160 characters)
- [ ] Keywords are relevant & natural
- [ ] Heading hierarchy is correct (H1, H2, H3, etc.)
- [ ] Images have descriptive alt text (if using photos)
- [ ] No broken links
- [ ] Site loads quickly (test on slow connection)

### ✅ Technical Setup

- [ ] Choose hosting provider (Netlify, Vercel, etc.)
- [ ] Register domain name
- [ ] Set up SSL certificate (HTTPS)
- [ ] Create email address (hello@studiomaia.ie or similar)
- [ ] Create Google Business Profile
- [ ] Set up Google Analytics (optional)
- [ ] Install tracking codes (if using)

---

## 🌐 HOSTING OPTIONS (Pick One)

### Option 1: **Netlify** (⭐ Recommended for Beginners)

**Why**: Easiest, free, automatic deployments, excellent support

**Steps**:
1. Go to [netlify.com](https://netlify.com)
2. Click "Deploy Now" or "Drop files here"
3. Drag & drop your entire `StudioMaia` folder
4. **Done!** Site goes live instantly ✨
5. Get free URL: `yourname.netlify.app`
6. (Optional) Connect custom domain for €/year

**Cost**: Free (+ $0 for custom domain, optional)

**Pros**:
- Zero configuration needed
- Automatic HTTPS (SSL)
- Free subdomain included
- Excellent documentation
- Free email alerts for form submissions

**Cons**:
- Free subdomain is long
- Limited to Netlify's domain

---

### Option 2: **Vercel** (Free, Developer-Friendly)

**Why**: Fast, modern, integrates with Git, automatic deployments

**Steps**:
1. Go to [vercel.com](https://vercel.com)
2. Click "Create" → "From Git" or upload directly
3. Push project to GitHub (or import)
4. Vercel auto-deploys on every update
5. Get free URL: `yourname.vercel.app`

**Cost**: Free

**Pros**:
- Automatic deployments from Git
- Very fast global CDN
- Excellent performance
- Free SSL certificate

**Cons**:
- Requires Git setup (more technical)
- Can be overkill for simple sites

---

### Option 3: **Traditional Web Host** (GoDaddy, Bluehost, etc.)

**Why**: Full control, own domain immediately, familiar interface

**Steps**:
1. Choose host (GoDaddy, Namecheap, Bluehost, HostGator)
2. Register domain name (€5–15/year)
3. Buy hosting plan (€2–10/month)
4. Upload files via FTP (usually FileZilla)
5. Point domain to host nameservers
6. Wait 24–48 hours for DNS propagation

**Cost**: €5–15/year (domain) + €30–120/year (hosting)

**Pros**:
- Own domain immediately
- Full server control
- Can add custom email addresses
- 24/7 support available

**Cons**:
- More technical setup
- Requires FTP knowledge
- Need to manage renewals
- Slower than modern alternatives

---

### Option 4: **GitHub Pages + Cloudflare** (Free, Tech-Savvy)

**Why**: Completely free, GitHub integration, good for developers

**Steps**:
1. Create GitHub account
2. Create repo named `studiomaia`
3. Upload files to repo
4. Enable GitHub Pages in settings
5. Use Cloudflare for custom domain (free)

**Cost**: Free

**Pros**:
- Completely free
- Version control built-in
- Easy updates
- Good learning experience

**Cons**:
- Requires Git/GitHub knowledge
- Slower than paid alternatives
- Requires Cloudflare setup for custom domain

---

## 🎯 STEP-BY-STEP NETLIFY DEPLOYMENT (Easiest!)

### 1. Prepare Your Files

```
StudioMaia/
├── index.html
├── logo.svg
├── favicon.svg
├── README.md
├── BRANDING_ASSETS.md
├── POLICIES.md
└── COLOR_REFERENCE.html
```

All files in one folder.

### 2. Go to Netlify

Visit [netlify.com](https://netlify.com) and log in (or create account).

### 3. Deploy

**Option A: Drag & Drop (Easiest)**
- Click center of screen where it says "Drag files here"
- Drag entire `StudioMaia` folder
- **Done!** Site goes live in seconds ✨

**Option B: Git Integration**
- Push to GitHub repo
- Connect repo to Netlify
- Auto-deploys on every push

### 4. Configure Domain (Optional)

Under "Site Settings":
1. Click "Change site name"
2. Pick cool subdomain (e.g., `studiomaia`)
3. Your site: `studiomaia.netlify.app`

Or connect custom domain:
1. Buy domain (namecheap.com)
2. In Netlify: "Add custom domain"
3. Update nameservers at registrar
4. Done! (Wait 24–48 hours for propagation)

### 5. Share & Monitor

- Get live URL immediately
- Share on social media
- Netlify provides analytics
- Form submissions logged in Netlify dashboard

---

## 📧 BOOKING FORM INTEGRATION

### Option 1: Formspree (Simplest!)

**What**: Free email form service

**Steps**:
1. Go to [formspree.io](https://formspree.io)
2. Create account
3. Create new form → get form ID
4. In `index.html`, find this line:
   ```html
   <form class="booking-form" id="bookingForm">
   ```
5. Change to:
   ```html
   <form class="booking-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST" id="bookingForm">
   ```
6. Replace `YOUR_FORM_ID` with actual ID
7. Test submission
8. Emails come to your inbox!

**Cost**: Free (up to 50 submissions/month)

---

### Option 2: Calendly (Best for Scheduling)

**What**: Booking calendar widget

**Steps**:
1. Go to [calendly.com](https://calendly.com)
2. Create account & set up calendar
3. Configure availability
4. Get embed code
5. Paste into website
6. Clients book directly with auto-confirmations

**Cost**: Free (basic) or $8–12/month (premium)

---

### Option 3: Netlify Forms (Built-in)

**What**: Netlify's native form handling

**Steps**:
1. Keep form as-is in HTML
2. Add `netlify` attribute:
   ```html
   <form class="booking-form" netlify>
   ```
3. Deploy to Netlify
4. Submissions logged in Netlify dashboard
5. Configure email notifications in settings

**Cost**: Free with Netlify

---

## 🎨 REPLACING GALLERY EMOJI PLACEHOLDERS

### Current Gallery (Emojis)
```html
<div class="gallery-item" data-category="cute">🌸</div>
```

### With Real Images
```html
<div class="gallery-item" data-category="cute">
  <img src="nail-photo-1.jpg" alt="Cute pink nail design">
</div>
```

### CSS Update
Add to styles:
```css
.gallery-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

### Where to Get Nail Photos
- 📸 Take your own (best option!)
- [unsplash.com](https://unsplash.com) (free stock)
- [pexels.com](https://pexels.com) (free stock)
- [pixabay.com](https://pixabay.com) (free stock)

---

## 🔍 POST-LAUNCH TASKS

### ✅ Immediate (Day 1)

- [ ] Share website link on social media
- [ ] Post announcement: "Studio Maia is now online! 🎉"
- [ ] Share with close friends/family for feedback
- [ ] Test booking form with real submission
- [ ] Check that you received booking form email

### ✅ Week 1

- [ ] Create Google Business Profile (local SEO!)
- [ ] Add location, photos, services
- [ ] Post 3–4 Instagram posts with link
- [ ] Share TikTok videos directing to website
- [ ] Respond to any inquiries
- [ ] Verify analytics are tracking correctly
- [ ] Fix any issues reported by visitors

### ✅ Ongoing

- [ ] Post to social media 3–4x per week
- [ ] Share client nail photos (with permission)
- [ ] Update gallery monthly with new work
- [ ] Monitor booking form submissions
- [ ] Respond to inquiries within 24 hours
- [ ] Gather Google reviews
- [ ] Update website content seasonally

---

## 🐛 TROUBLESHOOTING

### Website not loading?
- Check domain DNS is pointing to host
- Wait 24–48 hours for DNS propagation
- Clear browser cache (Ctrl+Shift+Delete)
- Try different browser
- Check hosting status dashboard

### Images not showing?
- Verify image file names match HTML
- Ensure images in same folder as HTML
- Check file path is correct (case-sensitive on Linux)
- Compress images if too large

### Form not working?
- Check Formspree integration is correct
- Test with actual email address
- Verify form `action` attribute is set
- Check spam folder for submissions

### Website looks weird on mobile?
- Hard refresh browser (Ctrl+Shift+F5)
- Check viewport meta tag exists
- Test on actual phone (not just browser zoom)
- Ensure CSS media queries are intact

### Site slow?
- Compress images (tinypng.com)
- Minimize large files
- Test on slow connection
- Check Netlify speed metrics

---

## 📱 SOCIAL MEDIA LAUNCH

### Instagram Launch Post

```
Caption:
✨ NEW WEBSITE ALERT! ✨

Studio Maia is officially online! 🎉

Visit studiomaia.ie (link in bio) to:
📅 Book your appointment
🎨 Check out our gallery
💅 Learn about services & pricing
💬 Send design ideas

Cute. Artistic. Nails Designed Just For You.

(Tag location: Waterford, Ireland)
```

### TikTok Launch Video

```
Script:
"Studio Maia just went online! 🎉
Check out our website to book your next nail appointment.
Link in bio! ✨"

Hashtags:
#WaterfordNails #NailArtist #NailStudio #NewWebsite #BookNow
```

### Facebook Post

```
Studio Maia's brand new website is now LIVE! 🎉

Check it out: [link]

Visit to:
- 📅 Book appointments online
- 🎨 Browse our nail gallery
- 💅 Learn about our services
- 📞 Get in touch

We can't wait to see you in studio! ✨
```

---

## 💚 SUCCESS METRICS

**Track these after launch**:

- Website visitors/month (Google Analytics)
- Booking form submissions
- Social media traffic (referrals)
- Google Business reviews
- Return visitor rate
- Mobile vs. desktop traffic

**Goal**: 100+ visitors/month within 3 months

---

## 📞 ONGOING SUPPORT

### Need Help?
- **Netlify Support**: [netlify.com/support](https://netlify.com/support)
- **HTML/CSS Questions**: [mdn.org](https://mdn.org)
- **Design Inspiration**: [dribbble.com](https://dribbble.com)
- **Image Tools**: [tinypng.com](https://tinypng.com), [imageoptim.com](https://imageoptim.com)

### Update Website Regularly
- Every month: Add new gallery photos
- Every 3 months: Refresh testimonials or content
- Seasonal: Update with holiday promos
- As needed: Fix links, update contact info

---

## 🎉 LAUNCH TIMELINE

| When | What |
|------|------|
| **Week 1** | Customize website, test thoroughly |
| **Week 2** | Set up hosting, deploy to Netlify |
| **Day 1 Live** | Share on social media |
| **Week 1 Live** | Google Business Profile setup |
| **Month 1** | Monitor analytics, gather feedback |
| **Month 2** | Optimize based on analytics |
| **Month 3** | Regular content updates, social promotion |

---

## ✅ FINAL LAUNCH CHECKLIST

**Before you hit "Deploy":**

- [ ] All links tested & working
- [ ] Content proofread
- [ ] Business info accurate
- [ ] Forms integrated
- [ ] Mobile-friendly verified
- [ ] Social media accounts ready
- [ ] Email address active
- [ ] Phone number correct
- [ ] Google Business started
- [ ] Analytics code added
- [ ] SSL/HTTPS enabled
- [ ] Domain registered (optional but recommended)

**After deployment:**

- [ ] Site loads in browser
- [ ] Mobile view looks good
- [ ] Booking form works
- [ ] Social links correct
- [ ] Email works
- [ ] Share on social media
- [ ] Announce to network
- [ ] Monitor submissions

---

**Ready to launch? Let's go! 🚀**

Your Studio Maia website is ready to bring in bookings and showcase your beautiful work. The world is ready to see your nails! ✨

Cute. Artistic. Nails Designed Just For You.
