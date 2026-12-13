README - Personal Portfolio Website
Project: Personal portfolio website for presenting professional information, technical skills, education, certifications, projects, and contact links.
Main file: index.html
Technology: HTML5 and Bootstrap 5.3.8, loaded using the Bootstrap CDN.
 Page Structure
The website is a single-page portfolio. The navigation menu uses links to move to sections within the same page.
Home: name, professional title, short introduction, and navigation buttons.
About Me: profile image and short professional introduction.
Technical Skills: four expandable skill categories.
Projects: three project cards with expandable details and project images.
Professional Experience: expandable work experience section.
Education and Certifications: two-column layout with education and certification cards.
Contact: email link and LinkedIn link.
 Bootstrap Components Used
The following Bootstrap 5 components are present in the HTML code:
Navbar: responsive navigation menu. The navbar-toggler button opens and collapses the menu on smaller screens.
Accordion: groups the Technical Skills categories and the Professional Experience content into expandable panels.
Collapse: expands and hides the additional information for each project when the View Details button is selected.
Cards: displays the project summaries, education entries, and certifications in separate content panels.
Buttons: styles the View Projects, Contact Me, View Details, Send Email, and LinkedIn controls.
Grid System: uses containers, rows, and columns to position content and adapt the layout to different screen widths.
Images: displays the profile photo and project images. The img-fluid class makes project images responsive.
 Bootstrap Utility Classes Used
Background and text: bg-dark, text-white, text-info, bg-secondary, and btn-light.

Spacing: p-5, px-4, px-5, py-4, py-3, mt-3, mb-3, and gap classes.

Layout: container, container-fluid, row, col-12, col-sm-6, col-md-6, col-lg-3, d-flex, align-items-center, and justify-content-center.

Typography: fs-4, fs-6, fw-bold, and small.

Borders and images: border, border-secondary, rounded-3, rounded-circle, and img-fluid.




 Interactive Behaviour
Bootstrap JavaScript is loaded through the Bootstrap bundle. The data-bs-toggle and data-bs-target attributes connect buttons to the relevant collapsible elements.
The navigation menu expands and collapses on smaller screens.
Technical Skills and Professional Experience use Bootstrap Accordion behaviour.
Each project uses a View Details button to show or hide its additional content.
The Send Email link uses the HTML mailto scheme. It opens the email application configured on the visitor's device; it does not send an email by itself.
The LinkedIn link opens the specified LinkedIn profile in a new browser tab.
 Project Cards
Motion Detection Camera with Alert: includes two project images and a short project description.
QR Code Generator: includes the QR Tools image and a description of the generator, scanner, and data management interface.
VMware and Active Directory Environment: includes the PRO WM image and a description of the virtual enterprise environment and its configuration.
Files Required
Kee index.html and the image files in the same project folder so that the relative image paths in the HTML can be resolved.
akif-waseem.jpg
photo_500px.jpg
Raspberry Pi Camera Gimbal Assembly.png
Student Photo Capture Interface1.png
QR Tools.png
PRO WM.png
 References
Bootstrap 5 documentation and examples used as the reference for the components and utility classes:
•	Navbar: https://www.w3schools.com/bootstrap5/bootstrap_navbar.php
•	Accordion: https://www.w3schools.com/bootstrap5/bootstrap_accordion.php
•	Collapse: https://www.w3schools.com/bootstrap5/bootstrap_collapse.php
•	Cards: https://www.w3schools.com/bootstrap5/bootstrap_cards.php
•	Buttons: https://www.w3schools.com/bootstrap5/bootstrap_buttons.php
•	Grid System: https://www.w3schools.com/bootstrap5/bootstrap_grid_system.php
•	Images: https://www.w3schools.com/bootstrap5/bootstrap_images.php
