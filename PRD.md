Product Requirements Document (PRD)
Product: TopRecommends Landing Page
Type: Static Landing Page (Netlify-ready)
Tech Stack: HTML + TailwindCSS + Anime.js
Approach: Mobile-first, responsive, interactive
1. Product Overview

TopRecommends is a community-driven platform where users and businesses can recommend trusted services, professionals, and businesses.

Primary Goal

Enable users to submit recommendations easily and encourage discovery through a clean, trust-driven UI.

Core Action
Submit a recommendation (Business or Person)
2. Target Users
Businesses → Recommend partners, gain visibility
Individuals → Share trusted services
Professionals → Build credibility

All are treated equally in UI emphasis.

3. Design Tokens (Extracted / Approximated)
Colors

Based on modern SaaS gradient + trust tone:

{
  "primary": "#4F46E5",
  "primary_light": "#6366F1",
  "secondary": "#06B6D4",
  "accent": "#22C55E",
  "background": "#F9FAFB",
  "surface": "#FFFFFF",
  "text_primary": "#111827",
  "text_secondary": "#6B7280",
  "border": "#E5E7EB"
}
Gradients
background: linear-gradient(135deg, #4F46E5 0%, #06B6D4 100%);
Typography
{
  "font_family": "Inter, sans-serif",
  "heading_weight": "600-700",
  "body_weight": "400-500"
}
Spacing Scale

Tailwind default (4, 8, 12, 16, 24, 32, 48, 64)

Radius
{
  "card_radius": "1rem",
  "button_radius": "0.75rem"
}
Shadows
soft: 0 10px 25px rgba(0,0,0,0.05);
hover: 0 15px 35px rgba(0,0,0,0.08);
4. Page Structure
Sections
Hero
How It Works
Features
Use Cases
Recommendation Form (IMPORTANT ADDITION)
CTA
Footer
5. Component Breakdown
5.1 Hero Section
Layout
Full width
Centered content
Gradient background
Mobile-first vertical stack
Content
Headline:
"Recommend the Best. Discover the Best."
Subtext:
"A platform where people and businesses recommend trusted services and professionals."
CTA Buttons
Primary: Recommend a Business
Secondary: Recommend a Person
Behavior
Scroll to form section on click
Smooth scroll
Animations (Anime.js)
Headline fade + slide up
Buttons staggered fade
Background gradient subtle animated shift
5.2 How It Works
Layout
3 stacked cards (mobile)
Grid (desktop)
Steps
Submit a recommendation
Add details and category
Others discover and trust your recommendation
UI
Rounded cards
Icons (simple line icons)
Animations
Scroll reveal (fade + translateY)
Stagger animation
5.3 Features Section
Features
Easy recommendations
Verified listings
Community-driven trust
Fast discovery
Layout
Grid (2 columns mobile, 4 desktop)
UI
Card-based
Hover lift effect
Animation
Hover scale (1.03)
Shadow increase
Icon pop animation
5.4 Use Cases
Categories
Businesses → gain visibility
Users → find trusted services
Professionals → build credibility
Layout
Stacked cards → 3-column desktop
Style
Slight color tint per card
Icon + title + short description
5.5 Recommendation Form (Core Feature)
Layout
Centered card
Max width: 600px
Fields
Recommendation Type (Dropdown)
Business
Person
Name (Business/Person Name)
Category
Description
Location (optional)
Contact Info (optional)
CTA
Submit Recommendation
Behavior
No login required
Simulated submission (UI only)
Success state:
Toast or inline message: "Recommendation submitted!"
Validation (UI only)
Required: Name, Category, Description
Animation
Form entrance (fade + scale)
Input focus glow
Submit button loading animation
5.6 CTA Section
Content
"Start recommending today"
Button: Recommend Now
Layout
Centered
Slight gradient background
Behavior
Scroll to form
5.7 Footer
Links
About
Contact
Privacy
Layout
Minimal
Centered (mobile)
Horizontal (desktop)
6. Interaction Design
Global Animations (Anime.js)
Scroll Reveal:
opacity: [0,1]
translateY: [40,0]
duration: 800
easing: 'easeOutExpo'
Stagger:
delay: anime.stagger(150)
Button Hover:
scale: 1 → 1.05
duration: 200ms
7. Responsive Rules
Mobile First
Single column
Padding: px-4
Text centered
Tablet
2-column grids
Desktop
3–4 column layouts
Max width container: 1200px
Centered content
8. Tailwind Configuration (Guideline)

Extend theme:

theme: {
  extend: {
    colors: {
      primary: '#4F46E5',
      secondary: '#06B6D4',
      accent: '#22C55E'
    },
    borderRadius: {
      xl: '1rem'
    },
    boxShadow: {
      soft: '0 10px 25px rgba(0,0,0,0.05)'
    }
  }
}
9. Accessibility (Basic)
Buttons must be clickable (min height 44px)
Proper contrast (dark text on light background)
Labels for form fields
Keyboard navigable
10. Performance Constraints
Static only (no backend)
Optimize:
Minimal JS
CDN Tailwind
Anime.js via CDN
11. Deployment
Platform: Netlify
Output: Single index.html
No build step required
12. Future Enhancements (Optional but Strategic)

Given your DevOps/product mindset, you’ll likely scale this:

API integration (submit recommendations)
Admin moderation panel
Ranking algorithm
Trust scoring system
Business profiles
Search & filtering
13. Deliverables for Coding Agent

The coding agent should produce:

index.html
Tailwind via CDN
Anime.js integration
Fully responsive layout
Smooth scroll navigation
Interactive animations
Functional (UI-only) form