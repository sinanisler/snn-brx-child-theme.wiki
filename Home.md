# SNN BRX - Bricks Builder Advanced Child Theme Wiki

## Documentation for Features and Settings

### **Auto Update Bricks Theme**
Enabling this feature ensures that the Bricks theme (main theme only) is automatically updated whenever a new version is available. This feature is configurable via the settings field "Auto Update Bricks Theme (Main Theme Only)" in the **SNN Settings** section.

---

### **Block Editor Settings**
Manage Gutenberg editor settings:
- **Disable Core Blocks**: Allows you to disable specific blocks in the editor. A checklist of blocks is available where you can select which ones to disable.

---

### **Color Sync Between Bricks and Block Editor**
Synchronize color palettes between the Bricks builder and the Gutenberg block editor. This ensures consistency across editing environments.

---

### **Custom Field Settings**
Define and manage custom fields for various post types:
- Add custom fields with group name, field name, field type (e.g., text, number, media), and associated post type.
- Optionally enable **Repeater Fields** for multiple entries.
- Save and manage fields directly from the settings interface.

---

### **Disable File Editing**
Restricts file editing capabilities in the WordPress admin panel for enhanced security.

---

### **Disable WP JSON If Not Logged In**
Restrict access to the WordPress REST API for unauthenticated users, returning a `401 Unauthorized` response for restricted requests.

---

### **Disable XML-RPC**
Disables the XML-RPC feature in WordPress, improving site security by preventing external applications from accessing it.

---

### **Documentation Settings Page**
This section provides an overview of the features and their settings for easy reference and management.

---

### **Enqueue GSAP Library**
Adds the **GSAP (GreenSock Animation Platform)** library and associated scripts to the site for advanced animations:
- Includes `gsap.min.js`, `ScrollTrigger.min.js`, and custom scripts for data-based animations.

---

### **File Size Column in Media Library**
Displays the file size of media items directly in the Media Library, providing a quick overview of uploaded content sizes.

---

### **Login Error Message Customization**
Allows customization of the error message displayed when users input incorrect login credentials.

---

### **Login Logo and URL Change**
Customize the logo and URL on the WordPress login page:
- **Logo URL**: Set a custom logo.
- **Logo Link URL**: Specify the URL where the logo links.

---

### **Login Math Captcha**
Adds a math-based captcha to the login form to enhance security. Invalid or empty answers result in an error message.

---

### **Mail Double Opt-In Verification**
Handles email verification for form submissions:
- Verifies email addresses and updates the database.
- Displays success or error messages based on the verification status.

---

### **Move Bricks Menu**
Moves the Bricks menu item to the end of the WordPress admin menu for better organization. Configurable via **SNN Settings**.

---

### **Post Types Settings**
Define and manage custom post types:
- Specify post type name, slug, and visibility (private/public).
- Add or remove post types dynamically.
- Supports REST API integration and various WordPress features.

---

### **Remove RSS Feeds**
Removes RSS feed links from the site to minimize unnecessary resource exposure.

---

### **Remove WP Version**
Hides the WordPress version from the site's source code, improving security against automated attacks.

---

### **Security Settings Page**
Configure various security-related options, such as:
- Math Captcha for login forms.
- REST API and XML-RPC restrictions.

---

### **SMTP Settings**
Simple SMTP settings for reliable email delivery:
- Configure SMTP host, port, username, and password.
- Enable encryption options (TLS/SSL).
- Supports custom "From" addresses.

---

### **Taxonomy Settings**
Manage custom taxonomies:
- Define name, slug, hierarchical structure, and associated post types.
- Dynamically add or remove taxonomies.

---

### **Theme JSON Styles**
Provides an interface to edit the `theme.json` file for block themes:
- Manage layout sizes, spacing units, typography, color palettes, and more.
- Direct JSON editing is also supported with a live preview.

---

### **WP Admin Footer Inline CSS**
Allows you to inject custom CSS styles into the WordPress admin footer for additional customization.

---

### **WP Revision Limit**
Set a maximum limit for post revisions:
- Helps optimize database performance by limiting stored revisions.

---

