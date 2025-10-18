# Basil Vegan Thai & Sushi Website & Technical Blueprint

## Executive Summary

This technical blueprint provides detailed specifications for Basil Vegan Thai & Sushi's digital infrastructure, focusing on a Squarespace-based website with integrated marketing tools. The architecture prioritizes mobile-first design, ease of content management by restaurant staff, and seamless integration with email marketing (Klaviyo), online ordering (ChowNow), and analytics platforms (Google Analytics 4).

**Primary Goals:**
- Enable customers to discover restaurant, view menu, and place orders online
- Provide restaurant staff with no-code tools for ongoing content management
- Integrate marketing systems for email capture, customer tracking, and attribution
- Achieve Google PageSpeed score of 85+ and sub-3-second load times
- Ensure WCAG 2.1 AA accessibility compliance

**Technology Stack:**
- **Website Platform:** Squarespace (Commerce Plan)
- **Email Marketing:** Klaviyo
- **Online Ordering:** ChowNow
- **Social Scheduling:** Later
- **Analytics:** Google Analytics 4, Google Search Console
- **Domain:** basilveganthai.com

---

## System Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Customer Touchpoints                     │
├──────────┬──────────┬──────────┬──────────┬─────────────────┤
│  Google  │Instagram │  Email   │  Yelp/   │   Direct        │
│  Search  │ Stories  │ Campaign │  Reviews │   Traffic       │
└────┬─────┴────┬─────┴────┬─────┴────┬─────┴────┬────────────┘
     │          │          │          │          │
     └──────────┴──────────┴──────────┴──────────┘
                        │
                        ▼
         ┌──────────────────────────────────┐
         │   Squarespace Website            │
         │   (basilveganthai.com)           │
         │                                  │
         │  ┌────────────────────────────┐ │
         │  │  Homepage                  │ │
         │  │  Menu Pages                │ │
         │  │  About/Contact             │ │
         │  │  Online Ordering (ChowNow)│ │
         │  │  Email Signup (Klaviyo)    │ │
         │  └────────────────────────────┘ │
         └──────────────┬───────────────────┘
                        │
         ┌──────────────┴───────────────────┐
         │                                  │
    ┌────▼────┐    ┌────▼────┐    ┌────▼───────┐
    │ Klaviyo │    │ ChowNow │    │  Google    │
    │  Email  │    │ Ordering│    │ Analytics  │
    │ & SMS   │    │  System │    │     4      │
    └─────────┘    └─────────┘    └────────────┘
         │              │               │
         └──────────────┴───────────────┘
                        │
                        ▼
              ┌─────────────────┐
              │  Analytics &    │
              │  Reporting      │
              │  Dashboard      │
              └─────────────────┘
```

---

## Website Platform: Squarespace Specification

### Selected Template & Customization

**Recommended Template:** **"Bedford"** or **"Brine"** (Restaurant-optimized templates)

**Rationale:**
- Mobile-first responsive design
- Built-in restaurant features (menu sections, location maps, online ordering integration)
- Clean, modern aesthetic that can be customized to Basil's branding
- Fast page load performance out-of-the-box
- Easy content management for non-technical staff

**Required Squarespace Plan:** **Commerce Basic** ($27/month billed annually)
- Allows ChowNow integration via embed/iframe
- Includes unlimited pages and galleries
- SSL certificate included
- 3% transaction fee on Squarespace transactions (waived if using ChowNow/external processor)
- Email campaign integration with Klaviyo

**Customization Requirements:**

1. **Color Scheme:**
   - Primary: Deep Green (#2C5F2D - basil/plant-based)
   - Secondary: Warm Gold (#D4AF37 - Thai curry)
   - Accent: Thai Red (#C41E3A)
   - Background: Crisp White (#FFFFFF)
   - Text: Charcoal (#333333)

2. **Typography:**
   - Headings: Montserrat (Google Fonts) - clean, modern sans-serif
   - Body Text: Merriweather (Google Fonts) - elegant serif for readability
   - Menu Items: Lato (Google Fonts) - clear, legible sans-serif

3. **Logo & Branding:**
   - Upload custom logo (if available) or use text-based logo with basil leaf icon
   - Favicon: Basil leaf icon in 32x32px and 192x192px sizes
   - Consistent branding across all pages

### Site Map & Page Structure

```
Home
├── Menu
│   ├── Appetizers
│   ├── Soups & Salads
│   ├── Curries
│   ├── Noodles & Rice
│   ├── Sushi Rolls
│   ├── Beverages
│   └── Desserts
├── About
│   ├── Our Story
│   ├── Chef Mindy Lim
│   └── Our Philosophy
├── Order Online
│   └── ChowNow Integration
├── Contact & Location
│   ├── Hours & Location
│   ├── Contact Form
│   └── Directions
├── Gallery
│   └── Food Photography
└── Join Our Email List
    └── Email Signup Landing Page
```

**Additional Pages:**
- Privacy Policy
- Terms of Service
- Accessibility Statement
- FAQ

---

## Homepage Specifications

### Above-the-Fold Section (Hero)

**Components:**
1. **Hero Image:** Full-width, high-quality photo of signature dish (Green Curry or premium sushi roll)
   - Dimensions: 2400x1350px (optimized for Retina displays)
   - File format: WebP with JPG fallback
   - Alt text: "Vibrant green curry with fresh vegetables and crispy tofu at Basil Vegan Thai & Sushi, Las Vegas"

2. **Headline:** "Authentic Vegan Thai & Sushi in Las Vegas"
   - Font: Montserrat Bold, 48px on desktop, 32px on mobile
   - Color: White text with subtle shadow for readability over image

3. **Subheadline:** "Chef-driven plant-based cuisine using whole foods, not mock meats"
   - Font: Merriweather, 24px on desktop, 18px on mobile
   - Color: White

4. **Primary CTAs:** Three prominent buttons (equal visual weight)
   - "Order Online" (links to ChowNow integration) - Gold background, white text
   - "View Menu" (links to /menu) - Green background, white text
   - "Get Directions" (links to Google Maps) - Red background, white text
   - Button specs: 180px wide, 50px tall, 8px border radius, 16px font size

### Below-the-Fold Sections

**Section 1: Welcome Message**
- 2-3 paragraphs introducing Basil Vegan Thai & Sushi
- Highlight: Chef Mindy Lim, whole-food philosophy, cousin restaurant to Daikon
- Include small headshot photo of Chef Mindy (300x300px, circular crop)
- CTA: "Read Our Full Story" linking to /about

**Section 2: Featured Dishes**
- 3-column grid (stacked on mobile)
- Each featuring one signature dish with photo, name, brief description
- Example dishes: "Legendary Green Curry," "Rainbow Dragon Roll," "Tom Yum Soup"
- Photos: 600x600px, WebP format
- CTA below each: "See Full Menu"

**Section 3: Customer Reviews**
- Rotating carousel of 5-7 customer testimonials from Yelp/Google
- Star ratings displayed prominently
- Customer name and review date
- Link to "Read More Reviews on Google/Yelp"

**Section 4: Instagram Feed Embed**
- 6 most recent Instagram posts in 2-row grid
- Native Instagram embed or Squarespace Instagram Block
- Heading: "Follow Us @basilveganthai"
- CTA: "Follow on Instagram" button

**Section 5: Email Signup**
- Eye-catching section with contrasting background color (light green)
- Heading: "Join Our VIP List"
- Subheading: "Get 10% off your first order plus exclusive updates"
- Email input field integrated with Klaviyo
- "Sign Up" button
- Privacy policy link: "We respect your privacy. See our privacy policy."

**Footer:**
- Address: 500 E Windmill Ln, Ste 145, Las Vegas, NV 89123
- Phone: (clickable tel: link)
- Hours: Monday-Saturday 11:30am-9:30pm, Sunday 3:00pm-9:30pm
- Social media icons: Instagram, Facebook, Twitter
- Secondary navigation: Privacy Policy, Terms, Accessibility, Contact
- Copyright: © 2025 Basil Vegan Thai & Sushi. All rights reserved.

---

## Menu Page Specifications

### Design & Layout

**Structure:** Vertical scrolling single-page menu with anchor navigation

**Category Navigation:**
- Sticky top bar on desktop, collapsible accordion on mobile
- Anchor links to each menu category
- Categories: Appetizers, Soups & Salads, Curries, Noodles & Rice, Sushi Rolls, Beverages, Desserts

**Menu Item Template:**

```
┌──────────────────────────────────────────────┐
│  [Dish Photo - 400x400px]   Dish Name        │
│                                               │
│  Description of dish ingredients and flavors │
│  ⚠️ Spicy Level  🥜 Contains Nuts             │
│                                               │
│                              Price: $12.95    │
└──────────────────────────────────────────────┘
```

**Menu Item Specifications:**
- **Photo:** Professional food photography, 400x400px, WebP format with JPG fallback
- **Name:** Montserrat Semi-Bold, 20px, Deep Green color
- **Description:** Merriweather, 16px, Charcoal color, 2-3 sentences max
- **Icons:** Display dietary/allergy info (spicy levels, gluten-free, contains nuts)
- **Price:** Lato Bold, 18px, Warm Gold color, right-aligned
- **Spacing:** 32px margin between menu items for readability

**Downloadable Menu:**
- Button at top of page: "Download PDF Menu"
- PDF file: Professionally designed 2-page menu (can be printed or shared)
- Updated monthly as menu changes

**SEO Optimization:**
- Each menu category has H2 heading with keywords (e.g., "Vegan Thai Curries")
- Menu item names use H3 headings
- Schema.org Menu markup for rich snippets in Google Search

---

## Online Ordering Integration (ChowNow)

### Implementation Method

**Integration Type:** Embedded iFrame + Direct Link

**Options Provided:**

1. **Embedded Ordering Page:** Dedicated `/order-online` page with ChowNow iframe embedded
   - Full-screen ordering experience within basilveganthai.com domain
   - Seamless user experience (no redirect to external site)
   - ChowNow branding minimal

2. **Direct Link Buttons:** "Order Online" buttons throughout site link directly to ChowNow-hosted ordering page
   - Faster load time
   - Mobile app deep linking for ChowNow mobile users
   - Used as fallback if iframe has compatibility issues

**ChowNow Setup Requirements:**

1. **Account Configuration:**
   - Create ChowNow restaurant account
   - Upload complete menu with photos, descriptions, prices
   - Configure order types: Pickup, Delivery (via DoorDash partnership or ChowNow Delivery)
   - Set operating hours matching restaurant hours
   - Configure minimum order amounts and delivery radius

2. **Payment Processing:**
   - Integrate with ChowNow's payment processor (Stripe)
   - Accept credit/debit cards, Apple Pay, Google Pay
   - No cash payment option (online only)

3. **Order Management:**
   - ChowNow tablet or printer in kitchen for order notifications
   - Email/SMS notifications to restaurant manager for new orders
   - Integration with POS system if available (future enhancement)

4. **Branding:**
   - Upload Basil logo and brand colors to ChowNow dashboard
   - Customize order confirmation emails with Basil branding
   - Add custom messaging (e.g., "Thank you for supporting local vegan cuisine!")

**Technical Specifications:**

```html
<!-- Embedded ChowNow iframe -->
<iframe
  src="https://ordering.chownow.com/order/[RESTAURANT_ID]/locations/[LOCATION_ID]"
  width="100%"
  height="1200px"
  frameborder="0"
  scrolling="auto"
  title="Order Online from Basil Vegan Thai & Sushi"
></iframe>
```

**Responsive Behavior:**
- Desktop: iframe width 100%, height auto-adjusts
- Mobile: Full-screen takeover for optimal mobile ordering experience
- Back button returns to Basil website

---

## Email Marketing Integration (Klaviyo)

### Klaviyo Implementation

**Setup Steps:**

1. **Account Configuration:**
   - Create Klaviyo account (free up to 250 subscribers, then tiered pricing)
   - Connect to Squarespace via native integration
   - Configure sender domain authentication (klaviyo@basilveganthai.com)

2. **Subscriber Collection Points:**

   a) **Website Footer Signup:**
   ```html
   <!-- Klaviyo Embedded Form -->
   <div class="klaviyo-form-[FORM_ID]"></div>
   <script async type="text/javascript" src="https://static.klaviyo.com/onsite/js/klaviyo.js?company_id=[COMPANY_ID]"></script>
   ```
   - Fields: Email, First Name (optional)
   - Privacy checkbox: "I agree to receive emails from Basil Vegan Thai & Sushi"
   - Double opt-in enabled (compliance best practice)

   b) **Dedicated Signup Landing Page (/join-our-list):**
   - Hero image of exclusive dish or chef
   - Headline: "Join the Basil VIP List"
   - Benefits: "10% off first order, early access to new menu items, exclusive recipes"
   - Klaviyo signup form (email + first name + phone for SMS opt-in)

   c) **Exit-Intent Popup (desktop only):**
   - Triggers when user moves cursor toward browser close/back button
   - Offer: "Wait! Get 10% off your first order"
   - Frequency: Once per user per 7 days (not annoying)

   d) **In-Restaurant Signup:**
   - QR code on table tents linking to `/join-our-list`
   - Receipt inserts with handwritten "Join our email list!" note and URL
   - Staff mention during checkout: "Would you like to join our email list for 10% off next visit?"

3. **List Segmentation:**
   - **New Subscribers:** Joined within last 30 days
   - **Engaged:** Opened email in last 90 days
   - **VIPs:** Placed 3+ orders
   - **Lapsed:** No email open in 90+ days
   - **Location-Based:** Zip code segmentation (future enhancement)

### Email Templates & Automations

**Welcome Series (3 emails):**

**Email 1:** Welcome + Discount Code (sent immediately)
- Subject: "Welcome to Basil! Here's 10% Off 🌿"
- Preview text: "Thanks for joining our community. Enjoy authentic vegan Thai & sushi."
- Content: Welcome message, discount code (WELCOME10), CTA to order online, social media links
- Design: Mobile-responsive, branded header, appetizing hero image

**Email 2:** Our Story (sent day 3)
- Subject: "Meet Chef Mindy & Discover Our Whole-Food Philosophy"
- Content: Chef bio, restaurant origin story, what makes Basil different (no mock meats), customer testimonials
- CTA: "Read More About Us" linking to /about page

**Email 3:** Menu Highlights (sent day 7)
- Subject: "Must-Try Dishes at Basil Vegan Thai & Sushi"
- Content: 3 signature dishes with photos and descriptions (Green Curry, Rainbow Roll, Tom Yum Soup)
- CTA: "Order Your Favorites Now" linking to ChowNow

**Monthly Newsletter Template:**
- Subject line A/B tested monthly
- Sections:
  1. Greeting from Chef Mindy
  2. Featured dish of the month
  3. Customer spotlight / review highlight
  4. Upcoming events or specials
  5. Exclusive subscriber-only offer (e.g., "Show this email for free appetizer")
  6. Instagram highlights (embedded recent posts)
- Design: Scannable with clear headings, lots of whitespace, mobile-optimized
- Send schedule: First Tuesday of each month at 10:00 AM PT

**Automated Flows:**

1. **Abandoned Cart Recovery** (if ChowNow supports):
   - Trigger: User adds items to cart but doesn't complete order
   - Email sent 1 hour later: "Forgot something? Your cart is waiting 🛒"
   - Include cart contents, easy checkout link

2. **Re-engagement Campaign:**
   - Trigger: No email open in 90 days
   - Email 1 (day 90): "We miss you! Here's 15% off your next visit"
   - Email 2 (day 100): "Last chance to save 15%"
   - If no engagement, suppress from future campaigns (list hygiene)

3. **Birthday Campaign** (future enhancement):
   - Collect birthdays via profile update
   - Send birthday email with special offer: "Happy Birthday! Free dessert on us 🎂"

### SMS Marketing (Optional Phase 2)

- Collect phone numbers during email signup (optional field)
- Use for time-sensitive offers: "Today only: $5 off orders over $30"
- Compliance: Opt-in required, easy opt-out via "STOP" reply
- Frequency: Maximum 2 SMS per month

---

## Analytics & Tracking Implementation

### Google Analytics 4 Setup

**Implementation:**

1. **GA4 Property Creation:**
   - Create new GA4 property in Google Analytics
   - Install Global Site Tag (gtag.js) in Squarespace Settings > Advanced > Code Injection > Header
   ```html
   <!-- Google tag (gtag.js) -->
   <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
   <script>
     window.dataLayer = window.dataLayer || [];
     function gtag(){dataLayer.push(arguments);}
     gtag('js', new Date());
     gtag('config', 'G-XXXXXXXXXX');
   </script>
   ```

2. **Enhanced Measurement (Auto-enabled in GA4):**
   - Page views
   - Scrolls
   - Outbound clicks
   - Site search
   - Video engagement
   - File downloads

3. **Custom Event Tracking:**

   **Events to Track:**
   - `email_signup` - When user submits email signup form
   - `online_order_start` - User clicks "Order Online" button
   - `menu_view` - User views menu page
   - `phone_click` - User clicks phone number (mobile)
   - `directions_click` - User clicks "Get Directions"
   - `social_click` - User clicks social media icons

   **Implementation Example:**
   ```javascript
   // Email signup event
   document.querySelector('.klaviyo-form').addEventListener('submit', function() {
     gtag('event', 'email_signup', {
       'event_category': 'engagement',
       'event_label': 'footer_form'
     });
   });
   ```

4. **E-commerce Tracking (ChowNow Integration):**
   - If ChowNow supports GA4 e-commerce tracking, enable:
   - Track: order_id, transaction_value, items, quantity
   - Measure: average order value, conversion rate, revenue

5. **Conversion Goals:**
   - Email signup (high priority)
   - Online order initiation (high priority)
   - Phone calls (medium priority)
   - Menu PDF downloads (low priority)

### Google Search Console Setup

1. **Property Verification:**
   - Add basilveganthai.com property in Google Search Console
   - Verify ownership via Google Analytics (easiest method) or DNS TXT record

2. **Sitemap Submission:**
   - Squarespace auto-generates sitemap at basilveganthai.com/sitemap.xml
   - Submit sitemap URL in Search Console

3. **Monitoring:**
   - Weekly review of search queries driving traffic
   - Fix any crawl errors or mobile usability issues
   - Monitor page indexing status

### UTM Parameter Strategy

**Naming Convention:**
```
utm_source=[traffic_source]      // instagram, email, yelp, facebook
utm_medium=[campaign_type]        // social, email, cpc, organic
utm_campaign=[specific_campaign]  // welcome_series, monthly_newsletter, dec_promo
utm_content=[variant]             // button_a, hero_cta, footer_link (for A/B testing)
```

**Example URLs:**
- Instagram bio link: `basilveganthai.com?utm_source=instagram&utm_medium=social&utm_campaign=bio_link`
- Email newsletter CTA: `basilveganthai.com/order-online?utm_source=email&utm_medium=email&utm_campaign=monthly_newsletter&utm_content=order_now_button`
- Yelp listing: `basilveganthai.com?utm_source=yelp&utm_medium=referral&utm_campaign=profile_link`

**URL Management:**
- Maintain spreadsheet of all campaign URLs for consistency
- Use Google Campaign URL Builder for standardization
- Shorten URLs with Bitly for social media posts (still contains UTM parameters)

---

## Performance Optimization

### Speed & Load Time Requirements

**Target Metrics:**
- **Mobile PageSpeed Score:** 85+
- **Desktop PageSpeed Score:** 90+
- **Largest Contentful Paint (LCP):** Under 2.5 seconds
- **First Input Delay (FID):** Under 100 milliseconds
- **Cumulative Layout Shift (CLS):** Under 0.1
- **Total Page Weight:** Under 2 MB for homepage

### Optimization Strategies

1. **Image Optimization:**
   - All images compressed via TinyPNG or Squarespace auto-compression
   - Use WebP format with JPG fallback
   - Lazy loading for below-the-fold images (Squarespace default)
   - Responsive images (srcset) for different device sizes
   - Maximum dimensions: 2400px width (Retina display support)

2. **Code Minification:**
   - Squarespace automatically minifies CSS and JavaScript
   - Remove unused CSS via Squarespace template optimization
   - Defer non-critical JavaScript

3. **Caching:**
   - Squarespace CDN (Fastly) provides automatic global caching
   - Browser caching headers set automatically
   - Cache TTL: 1 year for static assets, 1 hour for HTML

4. **Third-Party Scripts:**
   - Limit to essential only: Google Analytics, Klaviyo, ChowNow
   - Load non-essential scripts asynchronously
   - Use Google Tag Manager to consolidate tags (future optimization)

5. **Font Optimization:**
   - Use Google Fonts with font-display: swap to prevent FOIT (flash of invisible text)
   - Load only required font weights and styles
   - Preconnect to fonts.googleapis.com for faster DNS resolution

### Mobile Optimization

- **Touch Targets:** Minimum 44x44px for all clickable elements (Apple iOS guidelines)
- **Readable Font Sizes:** Minimum 16px for body text (prevents auto-zoom on mobile)
- **Viewport Meta Tag:** `<meta name="viewport" content="width=device-width, initial-scale=1">`
- **Mobile Menu:** Hamburger menu for navigation, expanding to full-screen overlay
- **Tap-to-Call:** Phone numbers automatically formatted as tel: links on mobile
- **Accelerated Mobile Pages (AMP):** Not required for restaurant site, standard mobile optimization sufficient

---

## Accessibility (WCAG 2.1 AA Compliance)

### Accessibility Audit Checklist

**Perceivable:**
- ✅ All images have descriptive alt text
- ✅ Color contrast ratio minimum 4.5:1 for normal text, 3:1 for large text
- ✅ Video content has captions (if added in future)
- ✅ Text resizable up to 200% without loss of functionality

**Operable:**
- ✅ All functionality available via keyboard (no mouse required)
- ✅ Focus indicators visible on all interactive elements
- ✅ No keyboard traps (users can navigate away from all elements)
- ✅ Skip to main content link for screen readers

**Understandable:**
- ✅ Clear, consistent navigation across all pages
- ✅ Form labels clearly associated with inputs
- ✅ Error messages specific and helpful ("Please enter a valid email address")
- ✅ Language attribute set on HTML element (`<html lang="en">`)

**Robust:**
- ✅ Valid HTML5 markup (validated via W3C validator)
- ✅ ARIA labels for complex interactive components
- ✅ Screen reader testing with NVDA (Windows) and VoiceOver (Mac/iOS)

### Accessibility Statement Page

Create dedicated `/accessibility` page with:
- Commitment to accessibility
- Contact information for accessibility issues: accessibility@basilveganthai.com
- WCAG 2.1 AA conformance statement
- Known limitations and ongoing improvements
- Assistive technology compatibility information

---

## Security & Compliance

### SSL/HTTPS

- Squarespace provides free SSL certificate for all custom domains
- Automatic HTTPS enforcement (HTTP requests redirected to HTTPS)
- Certificate auto-renewal (Let's Encrypt or Squarespace-managed)

### Privacy Policy & Terms of Service

**Privacy Policy Must Include:**
- Data collection practices (email, name, phone, order history)
- Cookie usage and tracking (Google Analytics, Klaviyo)
- Third-party data sharing (ChowNow, Klaviyo, Google)
- User rights (access data, request deletion, opt-out of marketing)
- GDPR compliance (for EU visitors) and CCPA compliance (California residents)
- Contact information for privacy inquiries

**Terms of Service Must Include:**
- Website usage terms
- Intellectual property rights (photos, menu content)
- Limitation of liability
- Refund and cancellation policy for online orders
- Dispute resolution and governing law (Nevada state law)

**Cookie Consent Banner:**
- Required for GDPR compliance
- Squarespace extension: "Cookie Banner" or custom implementation
- Options: Accept All, Reject Non-Essential, Customize Preferences
- Links to Privacy Policy and Cookie Policy

### Data Backup & Recovery

**Squarespace Automatic Backups:**
- Daily automatic backups of all website content
- 30-day version history for all pages
- Ability to revert to previous versions via Squarespace admin

**Manual Backups (Quarterly):**
- Export all pages as PDF for archival
- Export email list from Klaviyo (CSV format)
- Download all professional photography to Google Drive and external hard drive
- Document all integration settings (ChowNow, Klaviyo, GA4) in operations manual

**Disaster Recovery Plan:**
- If Squarespace experiences outage: Monitor status at status.squarespace.com
- If custom domain DNS issues: Contact domain registrar (Squarespace Domains or external)
- If data loss: Restore from Squarespace version history or contact Squarespace support
- RTO (Recovery Time Objective): 4 hours
- RPO (Recovery Point Objective): 24 hours (daily backups)

---

## Content Management Workflows

### Roles & Permissions

**Squarespace User Roles:**

1. **Owner** (Chef Mindy Lim or General Manager):
   - Full access to all settings, billing, integrations
   - Ability to add/remove contributors

2. **Administrator** (Marketing Coordinator):
   - Edit all pages and content
   - Manage blog posts (if added in future)
   - View analytics
   - No access to billing or advanced settings

3. **Content Editor** (Restaurant Staff):
   - Edit menu pages only
   - Update hours and contact information
   - Upload photos to gallery
   - No access to site structure or integrations

### Menu Update Process

**Frequency:** Weekly or as needed (new dishes, price changes, seasonal items)

**Steps:**
1. Marketing Coordinator receives menu changes from Chef Mindy
2. Update Menu page in Squarespace:
   - Edit existing menu item (change description, price) or add new item
   - Upload new food photography if new dish added
   - Save and preview changes
3. Update ChowNow menu to match:
   - Log into ChowNow dashboard
   - Edit items, prices, availability
   - Sync with Squarespace menu (manual check for consistency)
4. Update downloadable PDF menu:
   - Edit menu in Canva or Google Docs
   - Export as PDF
   - Upload to Squarespace Downloads section
5. Announce menu changes:
   - Instagram post featuring new dish
   - Email newsletter callout (if major addition)
   - Google Business Profile post

**Approval Process:**
- All menu changes reviewed by Chef Mindy before publishing
- Pricing changes approved by ownership
- Test online ordering after changes to verify functionality

### Blog Post Workflow (Future Phase)

**Purpose:** SEO content marketing (e.g., "5 Health Benefits of Plant-Based Thai Cuisine")

**Frequency:** Monthly (1-2 posts)

**Process:**
1. Marketing Coordinator drafts blog post (800-1,200 words)
2. Includes 2-3 optimized images, internal links to menu, external links to sources
3. Chef Mindy reviews for accuracy (especially culinary/nutrition claims)
4. Publish on Squarespace blog, share on social media, include in next newsletter

---

## Staff Training Requirements

### Initial Training (2-Hour Session)

**Attendees:** Owner, managers, front-of-house staff involved in marketing

**Topics Covered:**

1. **Squarespace Basics:**
   - Logging in and navigating admin panel
   - Editing pages (text, images, links)
   - Publishing changes vs. saving drafts
   - Reverting to previous versions if mistake made

2. **Menu Management:**
   - How to add new menu items
   - Updating prices and descriptions
   - Uploading and optimizing images
   - Keeping Squarespace and ChowNow menus in sync

3. **ChowNow Dashboard:**
   - Managing online orders
   - Pausing ordering during busy times
   - Adjusting availability for sold-out items
   - Viewing order history and reports

4. **Klaviyo Email Basics:**
   - Viewing subscriber list growth
   - Approving automated emails (if changes needed)
   - Sending one-time email blasts (special promotions)

5. **Google Analytics:**
   - Accessing dashboard
   - Understanding key metrics (visitors, conversions, traffic sources)
   - Weekly reporting routine

6. **Social Media & Review Management:**
   - Accessing Later for Instagram scheduling
   - Responding to reviews professionally
   - Monitoring Google Business Profile

**Training Materials:**
- Recorded training video (for future staff onboarding)
- Written operations manual (screenshots and step-by-step guides)
- Quick reference cheat sheet (laminated, kept at front desk)

### Ongoing Support

- Monthly check-in call with Marketing Coordinator to address questions
- Squarespace's 24/7 customer support (chat, email) for technical issues
- Slack channel or shared email for internal marketing communication

---

## Testing & Quality Assurance Protocol

### Pre-Launch Testing Checklist

**Cross-Browser Testing:**
- ✅ Chrome (Windows, Mac, Android)
- ✅ Safari (Mac, iOS)
- ✅ Firefox (Windows, Mac)
- ✅ Edge (Windows)
- ✅ Samsung Internet (Android - popular in US)

**Device Testing:**
- ✅ iPhone 12/13/14 (iOS Safari)
- ✅ Samsung Galaxy S21/S22 (Chrome)
- ✅ iPad (Safari)
- ✅ MacBook Pro (Chrome, Safari)
- ✅ Windows PC (Chrome, Edge)

**Functional Testing:**
- ✅ All navigation links work correctly
- ✅ Contact form submits successfully and sends email
- ✅ Email signup form connects to Klaviyo and triggers welcome email
- ✅ ChowNow online ordering flow completes test order
- ✅ All external links open in new tabs
- ✅ Phone number clickable on mobile (tel: link)
- ✅ Google Maps embed loads and displays correct location
- ✅ Instagram feed embed displays recent posts
- ✅ PDF menu downloads successfully

**Performance Testing:**
- ✅ Google PageSpeed Insights score 85+ on mobile, 90+ on desktop
- ✅ GTmetrix report shows load time under 3 seconds
- ✅ WebPageTest confirms LCP, FID, CLS within targets
- ✅ All images compressed to under 200 KB each

**Accessibility Testing:**
- ✅ WAVE tool scan shows no critical errors
- ✅ Keyboard navigation test (Tab through all interactive elements)
- ✅ Screen reader test (NVDA or VoiceOver)
- ✅ Color contrast test (WebAIM Contrast Checker)

**SEO Testing:**
- ✅ Google Search Console property verified and no crawl errors
- ✅ Sitemap.xml submitted and indexed
- ✅ All pages have unique, optimized meta titles and descriptions
- ✅ Schema markup validates in Google Rich Results Test
- ✅ Mobile-friendly test passes in Google Search Console

**Content Review:**
- ✅ All text proofread for spelling, grammar, punctuation
- ✅ All prices and menu items accurate
- ✅ Hours, address, phone number correct on all pages
- ✅ Chef Mindy's bio and restaurant story approved by ownership
- ✅ All images have descriptive alt text

### Post-Launch Monitoring (First 30 Days)

**Daily:**
- Check for 404 errors in Google Search Console
- Monitor online orders for technical issues
- Verify email signup form working (test signup)

**Weekly:**
- Review Google Analytics for traffic trends and anomalies
- Check website load times (regression testing)
- Test contact form submission
- Monitor for broken links (via Screaming Frog or manual check)

**Monthly:**
- Comprehensive accessibility audit
- Performance testing (PageSpeed, GTmetrix)
- Competitive analysis (compare to other Vegas vegan restaurants)
- Security scan for vulnerabilities (Squarespace handles, but verify no third-party script issues)

---

## Maintenance & Update Schedule

### Regular Maintenance Tasks

**Weekly:**
- Update hours if special holiday hours (Google Business Profile + website)
- Review and respond to customer reviews
- Check for website errors or broken links

**Monthly:**
- Update menu as needed (new dishes, seasonal items, price changes)
- Refresh homepage hero image (rotate featured dish)
- Add new photos to Gallery page
- Review and update blog content (if blog implemented)

**Quarterly:**
- Comprehensive content audit (outdated information, broken links, old photos)
- Refresh email newsletter template design
- Update Privacy Policy if data practices change
- Review and optimize Google Analytics goals
- Backup all content (export pages, download images, export email list)

**Annually:**
- Renew Squarespace domain registration (auto-renewal recommended)
- Review all third-party integrations (ChowNow, Klaviyo pricing tiers as list grows)
- Comprehensive accessibility audit and remediation
- Update Terms of Service and Privacy Policy
- Photography refresh (reshoot menu items with new seasonal presentation)

### Platform & Plugin Updates

**Squarespace:**
- Automatic platform updates (no action required)
- Review Squarespace changelog quarterly for new features to leverage

**ChowNow:**
- Test ordering flow after any ChowNow platform updates
- Stay informed of new features (SMS ordering, loyalty program integration)

**Klaviyo:**
- Review new email templates and automation features quarterly
- Upgrade pricing tier as subscriber list grows (plan for next tier at 900 subscribers)

**Google Analytics:**
- Stay current with GA4 feature releases
- Migrate from Universal Analytics to GA4 fully (if any legacy tracking exists)

---

## Cost Summary

### One-Time Setup Costs

| Item | Cost |
|------|------|
| Squarespace domain registration (1 year) | $20 |
| Squarespace template customization (DIY or designer) | $0 - $500 |
| Professional food photography (one-time shoot) | $1,500 - $2,500 |
| Menu PDF design | $200 - $500 |
| Canva Pro subscription (first year) | $120 |
| **Total One-Time** | **$1,840 - $3,640** |

### Recurring Monthly Costs

| Item | Monthly Cost |
|------|--------------|
| Squarespace (Commerce Basic plan) | $27 |
| ChowNow subscription | $149 |
| Klaviyo (up to 500 subscribers) | $20 |
| Later (social scheduling) | $25 |
| Google Workspace (email) | $12 |
| Canva Pro | $13 |
| **Total Monthly Tools** | **$246** |

**Annual Recurring Cost:** $2,952/year for tools and platforms

---

## Success Metrics & KPIs

### Website Performance Metrics

| Metric | Target | Measurement Frequency |
|--------|--------|----------------------|
| Monthly website visitors | 10,000 | Monthly |
| Average session duration | 2+ minutes | Monthly |
| Bounce rate | Under 50% | Monthly |
| Pages per session | 3+ | Monthly |
| Website-to-order conversion rate | 3% | Monthly |

### Technical Performance Metrics

| Metric | Target | Measurement Frequency |
|--------|--------|----------------------|
| Google PageSpeed (Mobile) | 85+ | Weekly |
| Average page load time | Under 3 seconds | Weekly |
| Uptime | 99.9%+ | Continuous (monitored by Squarespace) |
| Accessibility (WAVE errors) | 0 critical errors | Monthly |

### Integration Performance Metrics

| Metric | Target | Measurement Frequency |
|--------|--------|----------------------|
| Email signup conversion rate | 15%+ (landing page) | Weekly |
| Online order completion rate | 80%+ (started to completed) | Weekly |
| Email deliverability rate | 98%+ | Monthly |
| Email open rate | 25%+ | Per campaign |

---

## Appendix A: Squarespace Code Injection Examples

### Google Analytics 4 (Header)

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### Klaviyo Email Capture (Footer or specific page)

```html
<div class="klaviyo-form-XXXXXX"></div>
<script async type="text/javascript" src="https://static.klaviyo.com/onsite/js/klaviyo.js?company_id=XXXXXX"></script>
```

### Schema.org LocalBusiness Markup (Header)

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Restaurant",
  "name": "Basil Vegan Thai & Sushi",
  "image": "https://www.basilveganthai.com/images/logo.jpg",
  "@id": "https://www.basilveganthai.com",
  "url": "https://www.basilveganthai.com",
  "telephone": "+1-702-XXX-XXXX",
  "priceRange": "$$",
  "servesCuisine": ["Thai", "Sushi", "Vegan"],
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "500 E Windmill Ln, Ste 145",
    "addressLocality": "Las Vegas",
    "addressRegion": "NV",
    "postalCode": "89123",
    "addressCountry": "US"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 36.0331,
    "longitude": -115.1372
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"],
      "opens": "11:30",
      "closes": "21:30"
    },
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": "Sunday",
      "opens": "15:00",
      "closes": "21:30"
    }
  ],
  "sameAs": [
    "https://www.instagram.com/basilveganthai/",
    "https://www.facebook.com/BasilVeganThai/"
  ]
}
</script>
```

---

## Appendix B: Brand Voice & Messaging Guidelines

### Brand Voice Characteristics

1. **Warm & Welcoming:** Make everyone feel included, vegan or not
2. **Knowledgeable:** Demonstrate Chef Mindy's expertise without being pretentious
3. **Authentic:** Real stories, real ingredients, real passion for food
4. **Celebratory:** Emphasize the joy and deliciousness of plant-based eating
5. **Approachable:** Avoid jargon, explain ingredients simply

### Sample Messaging

**Homepage Headline Options:**
- "Authentic Vegan Thai & Sushi in Las Vegas"
- "Chef-Driven Plant-Based Cuisine, Crafted with Whole Foods"
- "Las Vegas's Hidden Gem for Vegan Thai & Sushi"

**About Page Opening:**
> "At Basil Vegan Thai & Sushi, we believe plant-based cuisine should celebrate fresh, whole ingredients—not rely on processed imitations. Chef Mindy Lim brings authentic Thai flavors to life using tofu, yuba, seitan, and vibrant vegetables, creating dishes that delight vegans and food lovers alike."

**Social Media Captions (Examples):**
- "🌿 Our Green Curry is a masterpiece—robust flavors, crisp veggies, and hot, crunchy fritters. Come taste the difference whole-food ingredients make. #VeganThai #BasilVeganLV"
- "Meet the artist behind your meal: Chef Mindy Lim has perfected the art of plant-based sushi that even seafood lovers can't resist. 🍣✨ #VeganSushi #LasVegasEats"

**Email Subject Lines (Examples):**
- "Welcome to Basil! Here's 10% Off 🌿"
- "New on the Menu: Chef Mindy's Legendary Pad Thai"
- "Why We Don't Use Mock Meats (And What We Use Instead)"

---

## Appendix C: Emergency Contact Information

### Technical Support Contacts

| Service | Support Contact | Priority |
|---------|-----------------|----------|
| Squarespace | 24/7 live chat at squarespace.com/support | High |
| ChowNow | support@chownow.com, (888) 707-8069 | Critical (affects orders) |
| Klaviyo | support@klaviyo.com, in-app chat | Medium |
| Google Analytics | Community forums (no direct support for free accounts) | Low |
| Domain Registrar | Varies by provider | High (if DNS issues) |

### Internal Escalation

- **Website Down:** Contact Squarespace support immediately, post status update on Instagram
- **Online Ordering Issues:** Contact ChowNow support, post notice on website/social media, accept phone orders manually
- **Email System Failure:** Contact Klaviyo support, use backup email (Gmail) to communicate with customers
- **Security Breach:** Immediately change all passwords, contact Squarespace security team, notify customers if data compromised

---

## Next Steps for Implementation

### Immediate Actions (Week 1)

1. **Purchase Domain & Squarespace Plan:**
   - Register basilveganthai.com (if not already owned)
   - Subscribe to Squarespace Commerce Basic plan
   - Select Bedford or Brine template

2. **Content Gathering:**
   - Collect all menu items with descriptions and prices
   - Gather Chef Mindy's bio and restaurant story
   - Compile high-quality existing food photography

3. **Account Setups:**
   - Create Klaviyo account
   - Create ChowNow account (or confirm existing setup)
   - Create Later account
   - Set up Google Analytics 4 property

### Phase 1: Website Build (Weeks 2-4)

- Customize Squarespace template with branding
- Build all core pages (Home, Menu, About, Contact, Order Online)
- Integrate ChowNow for online ordering
- Integrate Klaviyo for email signup
- Implement Google Analytics tracking

### Phase 2: Professional Photography (Week 4-5)

- Source and hire food photographer
- Schedule and execute photography session
- Receive edited photos and upload to website

### Phase 3: Testing & Launch (Week 5-6)

- Comprehensive testing (browsers, devices, functionality, performance, accessibility)
- Fix any issues identified
- Staff training on content management
- Soft launch (invite friends/family to test)
- Official public launch

### Transition to Development (Content Creation)

With the technical blueprint established, the next phase is content creation:

- **Scrum Master (SM) Agent:** Break down 6 marketing epics into individual stories with specific tasks
- **Developer (Dev) Agent:** Execute stories by creating actual content (Instagram captions, email copy, website text)
- **QA Agent:** Review and refine content for brand consistency, grammar, and effectiveness

This technical blueprint provides the foundation for all subsequent digital marketing activities for Basil Vegan Thai & Sushi.
