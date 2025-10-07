================================================================================
                    MOD ENGINE 2 WEBSITE - README
================================================================================

Welcome to the Mod Engine 2 Website!

This is a professional, modern, responsive multi-page website built with HTML, 
CSS, and JavaScript. The website showcases Mod Engine 2, a powerful modding 
framework for Elden Ring and FromSoftware games.

================================================================================
                            FILE STRUCTURE
================================================================================

The website consists of the following files:

1. index.html       - Home page with hero section and main content
2. about.html       - About page with mission, vision, and values
3. contact.html     - Contact page with Google Form integration
4. download.html    - Download page with installation guide
5. style.css        - All styling and responsive design
6. script.js        - Interactive features and animations
7. README.txt       - This file (setup and customization guide)

================================================================================
                        HOW TO RUN THE WEBSITE
================================================================================

LOCAL SETUP:

1. Extract all files to a folder on your computer
   Example: C:\ModEngine2Website\

2. Open index.html in any modern web browser:
   - Double-click index.html, OR
   - Right-click → Open with → Your browser (Chrome, Firefox, Edge, etc.)

3. Navigate between pages using the navigation menu

LIVE SERVER (Recommended for Development):

If you're using VS Code or another code editor:

1. Install "Live Server" extension (VS Code)
2. Right-click on index.html
3. Select "Open with Live Server"
4. The website will open at http://localhost:5500 (or similar)

HOSTING ON WEB SERVER:

To make the website live on the internet:

1. Choose a hosting provider (Netlify, Vercel, GitHub Pages, etc.)
2. Upload all files to your hosting service
3. Set index.html as the main/home page
4. Your website will be live at your domain!

================================================================================
                        CUSTOMIZATION GUIDE
================================================================================

1. CHANGING COLORS:
   ------------------
   Open style.css and find the :root section at the top (around line 13):
   
   Current colors:
   --primary-color: #C46C11;    (Orange/Brown - Main accent color)
   --secondary-color: #FFFFFF;  (White - Background)
   --text-color: #000000;       (Black - Main text)
   
   To change:
   Simply replace the hex color codes with your preferred colors.
   Example: --primary-color: #FF5733; (Changes to red-orange)

2. CHANGING KEYWORDS AND LINKS:
   ------------------------------
   Open index.html and find these sections:
   
   Keyword 1: "Mod Engine 2"
   Location: Line ~98-102 (in "What is Mod Engine 2?" section)
   Current: <a href="https://modengine2.com/">Mod Engine 2</a>
   
   Keyword 2: "Mod Engine 2 for cracked Elden Ring"
   Location: Line ~125-130 (in "Using Mod Engine 2 with Cracked Elden Ring" section)
   Current: <a href="https://modengine2.com/use-mod-engine-2-for-cracked-elden-ring/">
   
   Keyword 3: "how to use seamless co-op with Mod Engine 2"
   Location: Line ~150-155 (in "Seamless Co-op Integration" section)
   Current: <a href="https://modengine2.com/how-to-use-seamless-co-op-with-mod-engine-2/">
   
   To change: Simply replace the URL in href="" with your new URL

3. CHANGING GOOGLE FORM LINK:
   ----------------------------
   Open contact.html and find the contact form button (around line 60-64):
   
   Current:
   <a href="https://docs.google.com/forms/d/e/1FAIpQLSfjKqkA45KHm_ka1j-Q-QKeVkT5Aoa21n5ssYN-kCxRCgkbPA/viewform?usp=header"
   
   To change: Replace the entire URL with your new Google Form URL

4. CHANGING GITHUB LINK:
   -----------------------
   The GitHub link appears in multiple places:
   
   Navigation Menu: All HTML files (around line 28-32)
   Current: <a href="https://github.com/open-ssh/ModEngine2"
   
   Footer: All HTML files (around line 213-215)
   Current: <a href="https://github.com/open-ssh/ModEngine2"
   
   To change: Replace the URL in all locations with your repository URL

5. CHANGING DOWNLOAD LINK:
   -------------------------
   Open download.html and find the main download button (around line 70-75):
   
   Current:
   <a href="https://modengine2.com/download/"
   
   To change: Replace the URL with your new download link

6. CHANGING OFFICIAL SITE BUTTON:
   --------------------------------
   Open index.html and find the hero section (around line 43-48):
   
   Current:
   <a href="https://modengine2.com/" ... class="btn btn-primary">
   
   To change: Replace the URL with your official site URL

7. CHANGING TEXT CONTENT:
   -----------------------
   All text content can be edited directly in the HTML files:
   
   - Headings: Look for <h1>, <h2>, <h3>, etc. tags
   - Paragraphs: Look for <p> tags
   - Navigation: Find <nav> section
   - Footer: Find <footer> section
   
   Simply edit the text between the opening and closing tags.

8. CHANGING FONTS:
   ----------------
   Current fonts: Inter (body text), Poppins (headings)
   
   To change:
   a) Open each HTML file
   b) Find the Google Fonts link (around line 8-9):
      <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">
   
   c) Visit https://fonts.google.com/ and select your fonts
   d) Replace the link with your new Google Fonts embed code
   
   e) Open style.css and change:
      body { font-family: 'Inter', ... }  (line ~23)
      h1, h2, h3... { font-family: 'Poppins', ... }  (line ~35)

9. CHANGING FOOTER TEXT:
   ----------------------
   Open any HTML file and scroll to the footer section (around line 245-250):
   
   Current:
   <p>&copy; 2024 Mod Engine 2. All rights reserved.</p>
   <p>Designed & Developed with ❤️ for the modding community</p>
   
   To change:
   - Replace "2024" with current year
   - Replace "for the modding community" with your text
   - Example: "Designed & Developed by [Your Name]"

10. ADDING YOUR BRANDING:
    ---------------------
    To add your name/brand to footer:
    
    Replace:
    <p>Designed & Developed with ❤️ for the modding community</p>
    
    With:
    <p>Designed & Developed by [Your Name/Company]</p>

================================================================================
                        ADVANCED CUSTOMIZATION
================================================================================

CHANGING LAYOUT:
- Edit the HTML structure in respective files
- Modify grid layouts in style.css (look for grid-template-columns)

ADDING NEW PAGES:
1. Create a new HTML file (e.g., newpage.html)
2. Copy the structure from any existing page
3. Add the new page link to navigation in all HTML files
4. Update footer links if needed

MODIFYING ANIMATIONS:
- Edit script.js for interaction behaviors
- Modify CSS transitions in style.css (look for transition properties)

CHANGING MOBILE BREAKPOINTS:
- Edit media queries in style.css (starting around line 1350)
- Current breakpoints: 1024px, 768px, 480px

================================================================================
                        BROWSER COMPATIBILITY
================================================================================

This website works on all modern browsers:
✓ Google Chrome (recommended)
✓ Mozilla Firefox
✓ Microsoft Edge
✓ Safari
✓ Opera

Mobile browsers:
✓ Chrome Mobile
✓ Safari iOS
✓ Samsung Internet
✓ Firefox Mobile

================================================================================
                        RESPONSIVE DESIGN
================================================================================

The website is fully responsive and works on:
- Desktop (1920px and above)
- Laptop (1366px - 1920px)
- Tablet (768px - 1024px)
- Mobile (320px - 767px)

Test your changes on different screen sizes by resizing your browser window
or using browser developer tools (F12 → Toggle Device Toolbar).

================================================================================
                        TROUBLESHOOTING
================================================================================

PROBLEM: Navigation menu not working on mobile
SOLUTION: Make sure script.js is properly linked in HTML files

PROBLEM: Fonts not loading
SOLUTION: Check internet connection (Google Fonts requires internet)

PROBLEM: Colors not changing
SOLUTION: Clear browser cache (Ctrl+Shift+R) after editing style.css

PROBLEM: Links not working
SOLUTION: Ensure all href attributes have complete URLs (including https://)

PROBLEM: Website looks broken
SOLUTION: Ensure all files (HTML, CSS, JS) are in the same folder

================================================================================
                        PERFORMANCE TIPS
================================================================================

1. OPTIMIZE IMAGES:
   - Compress images before adding them
   - Use modern formats (WebP) for better performance
   - Recommended max size: 500KB per image

2. MINIFY FILES (for production):
   - Use online tools to minify CSS and JS
   - This reduces file size and improves load times

3. USE CDN:
   - Consider using a CDN for faster global delivery
   - Services like Cloudflare offer free CDN

4. ENABLE CACHING:
   - Configure your web server to cache static files
   - Reduces server load and improves speed

================================================================================
                        SEO OPTIMIZATION
================================================================================

The website includes basic SEO features:
- Meta descriptions on all pages
- Semantic HTML structure
- Proper heading hierarchy (H1, H2, H3)
- Alt text ready for images
- Mobile-friendly design
- Fast loading times

To improve SEO further:
1. Add unique meta descriptions for each page
2. Add alt text to images when you add them
3. Create sitemap.xml
4. Add robots.txt
5. Submit to Google Search Console

================================================================================
                        SUPPORT & RESOURCES
================================================================================

HTML/CSS/JavaScript Learning Resources:
- MDN Web Docs: https://developer.mozilla.org/
- W3Schools: https://www.w3schools.com/
- CSS-Tricks: https://css-tricks.com/

Color Palette Tools:
- Coolors: https://coolors.co/
- Adobe Color: https://color.adobe.com/

Free Hosting Services:
- Netlify: https://www.netlify.com/ (Recommended)
- Vercel: https://vercel.com/
- GitHub Pages: https://pages.github.com/
- Cloudflare Pages: https://pages.cloudflare.com/

================================================================================
                        VERSION INFORMATION
================================================================================

Website Version: 1.0
Created: 2024
Technologies Used: HTML5, CSS3, JavaScript (ES6+)
Browser Support: Modern browsers (last 2 versions)
License: Free to use and customize

================================================================================
                        CONTACT & CREDITS
================================================================================

Official Mod Engine 2 Website: https://modengine2.com/
GitHub Repository: https://github.com/open-ssh/ModEngine2

This website was designed and developed with modern web standards and best 
practices to provide a professional, clean, and user-friendly experience.

================================================================================
                        CHECKLIST BEFORE GOING LIVE
================================================================================

[ ] Test all navigation links
[ ] Test external links (GitHub, Google Form, Download)
[ ] Verify all keyword links are working
[ ] Test on mobile devices
[ ] Test on different browsers
[ ] Check all colors display correctly
[ ] Verify Google Form opens in new tab
[ ] Test download button functionality
[ ] Check footer links
[ ] Validate HTML (https://validator.w3.org/)
[ ] Validate CSS (https://jigsaw.w3.org/css-validator/)
[ ] Optimize images (if added)
[ ] Add favicon (optional)
[ ] Test page load speed
[ ] Check responsive design on all devices
[ ] Update copyright year if needed

================================================================================
                        THANK YOU!
================================================================================

Thank you for using this Mod Engine 2 website template! We hope it serves your 
needs well. Feel free to customize it to match your brand and requirements.

For questions about Mod Engine 2, visit: https://modengine2.com/
For questions about web development, refer to the resources listed above.

Happy modding! 🚀

================================================================================
                        END OF README
================================================================================
