BERNARD JOHN J. FUTOLAN — PERSONAL PORTFOLIO
================================================

PROJECT CONTENTS
----------------
Personal-Portfolio/
  index.html
  style.css
  script.js
  README.txt
  images/
    01_profile_formal_portrait.png
  icons/
    adaptability.svg
    code.svg
    email.svg
    facebook.svg
    graduation-cap.svg
    medal.svg
    problem-solving.svg
    python.svg
    school.svg
    teamwork.svg
    time-management.svg

HOW TO OPEN THE WEBSITE
-----------------------
1. Extract the Personal-Portfolio.zip file.
2. Open the Personal-Portfolio folder.
3. Double-click index.html.
4. It opens in your default browser. No server, framework, or installation is required.
   The site works offline. Google Fonts are optional; fallback fonts are included.

HOW TO SWAP YOUR PROFILE PHOTO
------------------------------
1. Open the images folder.
2. Replace 01_profile_formal_portrait.png with your new portrait, keeping the same filename.
   OR change the image path in index.html at the line containing:
   src="images/01_profile_formal_portrait.png"
3. The portrait is displayed with object-fit: cover and object-position: center 22%.
   If needed, adjust object-position in style.css under .hero-photo. For example:
   object-position: center 18%;

HOW TO ADD PHOTOS TO THE ABOUT / ACHIEVEMENTS FRAMES
----------------------------------------------------
The About and Achievements frames intentionally use original CSS/SVG-like artwork by default.
No school photos, logos, certificates, or events are invented.
1. Put your own image in the images folder, for example about-photo.jpg.
2. In index.html, find the commented img line inside the About frame:
   <!-- <img class="swap-photo" src="images/about-photo.jpg" alt="Bernard during a personal moment"> -->
3. Remove the <!-- and --> comment markers from that line.
4. Change the filename and alt text to describe your actual image.
5. Repeat the same process for the Achievements frame using achievement-photo.jpg.
6. The image uses the .swap-photo class to fill the frame with object-fit: cover.

HOW TO UPDATE YOUR FACEBOOK LINK
--------------------------------
In index.html, search for the Facebook contact item. Replace href="#" with your real
Facebook profile URL, for example:
<a href="https://www.facebook.com/your-profile" target="_blank" rel="noopener noreferrer">
Keep the visible link text "Bernard John" or change it to your preferred public name.
The exact Facebook href is clearly marked by a comment directly below that contact item.

HOW TO EDIT THE WEBSITE TEXT
----------------------------
Open index.html in a text editor (Notepad, VS Code, etc.). Search for the heading or
paragraph you want to update and edit only the words between its HTML tags.
Section links use IDs such as #about, #education, #skills, #hobbies, #achievements,
and #contact. If you rename an ID, also update the matching navigation href.

CLASSROOM DEMO: HOW THE MAIN CODE WORKS
---------------------------------------
HTML:
- Semantic elements organize the page: header, nav, main, section, article, and footer.
- The single h1 is the main name heading. Section headings use h2; card headings use h3/h4.
- The navigation href values point to section IDs, such as href="#about" and id="about".
- Images have alt text. Decorative SVG icons use empty alt text because they are not content.
- The hero portrait is an img element. The two optional photo lines are commented and ready
  to enable when you have real photos.

CSS:
- :root contains CSS variables for colors, fonts, spacing-related values, and shadows.
  Change a variable once to update the whole site.
- Flexbox aligns items in rows (navbar, buttons, footer). CSS Grid builds columns and
  repeatable card layouts (hero, info cards, skills, hobbies).
- Media queries at 1050px, 767px, and 420px adapt layouts for tablet and mobile screens.
- Hover selectors such as .skill-card:hover and .hobby-card:hover add simple feedback.
- html { scroll-behavior: smooth; } makes anchor navigation scroll smoothly.
- prefers-reduced-motion reduces animation for visitors who request less motion.
- The dark theme overrides the same CSS variables under body.dark-theme.

JAVASCRIPT:
- Mobile menu: adds/removes the .open class and updates aria-expanded.
- Typing effect: cycles through four text phrases by changing the text content.
- Scroll reveal: IntersectionObserver adds .is-visible when an element enters view.
- Active nav: compares scroll position with section positions and highlights the matching link.
- Scroll progress: calculates how far down the page the visitor has scrolled.
- Dark mode: toggles .dark-theme on the body.
- Back-to-top: appears after scrolling and returns the visitor to the top.
- Timeline: calculates visible progress and updates the height of its accent line.

FIVE LIVE DEMO CHANGES (exact selectors / lines to find)
-------------------------------------------------------
1. Change the accent color:
   In style.css, inside :root, edit:
   --accent: #B56B4B;
   Try #287A78 or #C05A45. This changes highlights and details across the site.

2. Change the main heading size:
   In style.css, find the h1 rule:
   font-size: clamp(44px,5.1vw,72px);
   Try clamp(40px,4.5vw,64px); then refresh.

3. Swap the profile picture:
   Replace images/01_profile_formal_portrait.png with another image using the same filename,
   or change the src path on the hero img element in index.html.

4. Rename a section title:
   In index.html, find:
   <h2>A Little About <em>Me</em></h2>
   Change the visible words, for example to "A Little More About Me".
   The navigation still works because the section ID remains "about".

5. Change card spacing:
   In style.css, find:
   .skills-grid { display:grid; gap:14px; }
   Change gap: 14px to gap: 22px; to add more space between skill cards.

RESPONSIVE CHECK
----------------
The layout includes responsive breakpoints at 1050px, 767px, and 420px, covering common
desktop, tablet, and phone widths (including approximately 1280px, 768px, and 375px).
For a manual check, resize your browser or use Developer Tools' responsive mode.

NOTES
-----
- The website contains only your supplied portrait plus original CSS artwork and original SVG
  icons. No stock images, AI faces, invented school logos, or invented awards are included.
- The code is intentionally separated into HTML, CSS, and a small JavaScript file so each
  part can be explained during your HTML and CSS project presentation.
