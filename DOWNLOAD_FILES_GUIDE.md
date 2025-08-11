# 📥 How to Download All Portfolio Files to Your Computer

You need to get all the portfolio files from this workspace to your computer first, then upload them to GitHub.

## 🎯 **Quick Method: Download Individual Files**

Since you're working in a web-based environment, here's how to get each file:

### **Step 1: Download Each File**

**Right-click on each file name below and select "Save As" or "Download":**

1. **index.html** - Main portfolio page
2. **experience.html** - Experience timeline page  
3. **projects.html** - Projects showcase page
4. **contact.html** - Contact form page
5. **styles.css** - All the styling and animations
6. **script.js** - JavaScript for particle effects
7. **README.md** - Project documentation
8. **package.json** - Project information
9. **LICENSE** - MIT License file
10. **.gitignore** - Git ignore rules
11. **DEPLOYMENT.md** - Deployment guide
12. **PROJECT_SUMMARY.md** - Complete project overview
13. **GITHUB_WEB_UPLOAD_GUIDE.md** - GitHub upload tutorial

### **Step 2: Create a Folder**

1. **Create a new folder** on your computer
2. **Name it:** `april-portfolio` or `portfolio-website`
3. **Save all downloaded files** into this folder

## 💡 **Alternative Method: Copy-Paste Content**

If downloading doesn't work, you can copy the content manually:

### **For Each File:**

1. **Click on the file** in the file explorer
2. **Select all content** (Ctrl+A or Cmd+A)
3. **Copy** (Ctrl+C or Cmd+C)
4. **Open Notepad/TextEdit** on your computer
5. **Paste** the content (Ctrl+V or Cmd+V)
6. **Save with the correct filename:**
   - For HTML files: Save as "filename.html"
   - For CSS files: Save as "styles.css"
   - For JS files: Save as "script.js"
   - For MD files: Save as "filename.md"
   - For JSON files: Save as "package.json"

## 📋 **File Content to Copy**

Here's what to copy for each file:

### **1. index.html**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>April Shyne Palacios - IT Specialist & Problem Solver</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Exo+2:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Particle Background -->
    <div id="particles-js"></div>
    
    <!-- Navigation -->
    <nav class="navbar">
        <div class="nav-container">
            <div class="nav-logo">
                <a href="index.html" class="logo-text">April Shyne Palacios</a>
            </div>
            <div class="nav-menu" id="nav-menu">
                <a href="index.html" class="nav-link active">About</a>
                <a href="experience.html" class="nav-link">Experience</a>
                <a href="projects.html" class="nav-link">Projects</a>
                <a href="contact.html" class="nav-link">Contact</a>
            </div>
            <div class="hamburger" id="hamburger">
                <span class="bar"></span>
                <span class="bar"></span>
                <span class="bar"></span>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-container">
            <div class="hero-content">
                <h1 class="hero-title">
                    IT Specialist & <span class="highlight">Problem Solver</span>
                </h1>
                <p class="hero-description">
                    Versatile IT Support professional with 5+ years of experience in technical problem 
                    resolution and customer assistance. Adept at software and hardware troubleshooting, 
                    network installation, and maintaining optimal system performance and security.
                </p>
                <div class="hero-buttons">
                    <a href="contact.html" class="btn btn-primary glow-effect">Get In Touch</a>
                    <a href="#" class="btn btn-secondary">View Resume</a>
                    <a href="#" class="btn btn-secondary">View LinkedIn</a>
                </div>
                <div class="contact-info">
                    <div class="contact-item">
                        <span class="contact-icon">📧</span>
                        <span>vhonho28@gmail.com</span>
                    </div>
                    <div class="contact-item">
                        <span class="contact-icon">📱</span>
                        <span>09933325362</span>
                    </div>
                    <div class="contact-item">
                        <span class="contact-icon">📍</span>
                        <span>Blk 10 lot 38 Summercrest Subd., Tanza, Cavite</span>
                    </div>
                </div>
            </div>
            <div class="hero-image">
                <div class="image-container">
                    <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=400&h=400" alt="April Shyne Palacios - IT Specialist" class="profile-image">
                    <div class="image-glow"></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Technical Expertise Section -->
    <section class="expertise">
        <div class="container">
            <h2 class="section-title">Technical Expertise</h2>
            <p class="section-subtitle">Comprehensive skills across IT domains</p>
            
            <div class="expertise-grid">
                <div class="expertise-card">
                    <div class="card-icon">💻</div>
                    <h3>Technical Support</h3>
                    <ul>
                        <li>IT Support & Troubleshooting</li>
                        <li>Hardware & Software Proficiency</li>
                        <li>Technical Problem Resolution</li>
                        <li>System Performance & Security</li>
                    </ul>
                </div>
                
                <div class="expertise-card">
                    <div class="card-icon">🌐</div>
                    <h3>Network & Infrastructure</h3>
                    <ul>
                        <li>Network Management & Installation</li>
                        <li>CCNA Certification Training</li>
                        <li>Infrastructure Management</li>
                        <li>Disaster Recovery Planning</li>
                    </ul>
                </div>
                
                <div class="expertise-card">
                    <div class="card-icon">👥</div>
                    <h3>Leadership & Management</h3>
                    <ul>
                        <li>Team Leadership & Project Management</li>
                        <li>Vendor Management</li>
                        <li>Budget & Resource Management</li>
                        <li>Policy Development</li>
                    </ul>
                </div>
                
                <div class="expertise-card">
                    <div class="card-icon">📊</div>
                    <h3>Content & Data</h3>
                    <ul>
                        <li>Data & Content Management</li>
                        <li>Social Media Management</li>
                        <li>Content Quality Assurance</li>
                        <li>Digital Marketing</li>
                    </ul>
                </div>
                
                <div class="expertise-card">
                    <div class="card-icon">⚙️</div>
                    <h3>Administrative Excellence</h3>
                    <ul>
                        <li>Microsoft Office & Administrative Skills</li>
                        <li>Customer Assistance</li>
                        <li>Organizational Management</li>
                        <li>Process Optimization</li>
                    </ul>
                </div>
                
                <div class="expertise-card">
                    <div class="card-icon">🔬</div>
                    <h3>Research & Innovation</h3>
                    <ul>
                        <li>Machine Learning Lab Research</li>
                        <li>Technology Research</li>
                        <li>Innovation Implementation</li>
                        <li>Technical Documentation</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Education Section -->
    <section class="education">
        <div class="container">
            <h2 class="section-title">Education & Certifications</h2>
            <p class="section-subtitle">Continuous learning and professional development</p>
            
            <div class="education-grid">
                <div class="education-card">
                    <div class="education-image">
                        <img src="https://images.unsplash.com/photo-1544197150-b99a580bb7a8?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=600&h=400" alt="Computer Networking Certification">
                    </div>
                    <div class="education-content">
                        <h3>CCNA Certification Training</h3>
                        <h4>CNCTC, Inc.</h4>
                        <p class="duration">Duration: January 2023</p>
                        <p class="gpa">GPA: 3.95/4.0</p>
                        <p class="specialization">Specialization: Computer Networking</p>
                        <div class="research-experience">
                            <h5>Research Experience:</h5>
                            <p>Machine Learning Lab Research Assistant - Gained hands-on experience in cutting-edge technology research and implementation.</p>
                        </div>
                    </div>
                </div>
                
                <div class="education-card">
                    <div class="education-image">
                        <img src="https://images.unsplash.com/photo-1581092921461-eab62e97a780?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=600&h=400" alt="Computer Technology Vocational Training">
                    </div>
                    <div class="education-content">
                        <h3>Computer Technician Certification</h3>
                        <h4>Cavite City Tech School</h4>
                        <p class="duration">Duration: June 2008 - November 2008</p>
                        <p class="location">Location: Cavite, Cavite</p>
                        <p class="field">Field: Computer Technology</p>
                        <div class="core-competencies">
                            <h5>Core Competencies:</h5>
                            <ul>
                                <li>Hardware maintenance and repair</li>
                                <li>Software troubleshooting and installation</li>
                                <li>Technical support and customer service</li>
                                <li>System diagnosis and optimization</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <p>&copy; 2024 April Shyne Palacios. Professional IT Specialist Portfolio.</p>
        </div>
    </footer>

    <script src="https://cdn.jsdelivr.net/particles.js/2.0.0/particles.min.js"></script>
    <script src="script.js"></script>
</body>
</html>
```

## 🚨 **IMPORTANT: File Extensions**

When saving files, make sure to use the correct extensions:
- **.html** for web pages (index.html, experience.html, etc.)
- **.css** for styling (styles.css)
- **.js** for JavaScript (script.js)
- **.md** for documentation (README.md, etc.)
- **.json** for data (package.json)

## 📁 **Final Folder Structure**

Your folder should contain these 13 files:
```
april-portfolio/
├── index.html
├── experience.html
├── projects.html
├── contact.html
├── styles.css
├── script.js
├── README.md
├── package.json
├── LICENSE
├── .gitignore
├── DEPLOYMENT.md
├── PROJECT_SUMMARY.md
└── GITHUB_WEB_UPLOAD_GUIDE.md
```

## ✅ **Next Steps**

After downloading all files:
1. **Verify all 13 files** are in your folder
2. **Follow the GITHUB_WEB_UPLOAD_GUIDE.md** to upload to GitHub
3. **Your portfolio will be live** in 20 minutes!

---

**Need the content for other files? Let me know which specific file content you need and I'll provide it!**
