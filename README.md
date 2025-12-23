<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jimmy Assignment Help Centre | Professional Academic Support</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #2c3e50;
            --secondary: #3498db;
            --accent: #e74c3c;
            --light: #ecf0f1;
            --dark: #2c3e50;
            --success: #27ae60;
            --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            --radius: 8px;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            line-height: 1.6;
            color: #333;
            background-color: #f9f9f9;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }

        /* Header Styles */
        header {
            background: linear-gradient(135deg, var(--primary) 0%, #1a2530 100%);
            color: white;
            padding: 1.5rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: var(--shadow);
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .logo-icon {
            background: var(--secondary);
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
        }

        .logo-text h1 {
            font-size: 1.8rem;
            margin-bottom: 5px;
        }

        .logo-text p {
            font-size: 0.9rem;
            opacity: 0.9;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            transition: color 0.3s;
            padding: 5px 10px;
            border-radius: 4px;
        }

        nav a:hover, nav a.active {
            color: var(--secondary);
            background: rgba(255, 255, 255, 0.1);
        }

        .mobile-menu {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(44, 62, 80, 0.9), rgba(44, 62, 80, 0.9)), url('https://images.unsplash.com/photo-1434030216411-0b793f4b4173?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 5rem 0;
            text-align: center;
        }

        .hero h2 {
            font-size: 2.8rem;
            margin-bottom: 1.5rem;
            line-height: 1.2;
        }

        .hero p {
            font-size: 1.3rem;
            max-width: 800px;
            margin: 0 auto 2rem;
            opacity: 0.9;
        }

        .cta-button {
            display: inline-block;
            background: var(--accent);
            color: white;
            padding: 15px 35px;
            font-size: 1.2rem;
            font-weight: 600;
            border-radius: 50px;
            text-decoration: none;
            transition: all 0.3s;
            border: 2px solid var(--accent);
            margin: 10px;
        }

        .cta-button:hover {
            background: transparent;
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
        }

        .cta-button.secondary {
            background: transparent;
            border-color: white;
        }

        .cta-button.secondary:hover {
            background: white;
            color: var(--primary);
        }

        /* Services Section */
        .section-title {
            text-align: center;
            margin: 4rem 0 2rem;
            color: var(--primary);
        }

        .section-title h2 {
            font-size: 2.5rem;
            position: relative;
            display: inline-block;
            padding-bottom: 15px;
        }

        .section-title h2:after {
            content: '';
            position: absolute;
            width: 70px;
            height: 4px;
            background: var(--secondary);
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
            margin-bottom: 4rem;
        }

        .service-card {
            background: white;
            border-radius: var(--radius);
            padding: 2rem;
            box-shadow: var(--shadow);
            transition: transform 0.3s;
            border-top: 4px solid var(--secondary);
        }

        .service-card:hover {
            transform: translateY(-10px);
        }

        .service-card h3 {
            color: var(--primary);
            margin-bottom: 1rem;
            font-size: 1.5rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .service-card h3 i {
            color: var(--secondary);
        }

        .service-card ul {
            list-style: none;
            margin-top: 1rem;
        }

        .service-card li {
            padding: 8px 0;
            border-bottom: 1px solid #eee;
            display: flex;
            align-items: center;
        }

        .service-card li:before {
            content: '✓';
            color: var(--success);
            font-weight: bold;
            margin-right: 10px;
        }

        /* Features Section */
        .features {
            background: var(--light);
            padding: 4rem 0;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .feature {
            text-align: center;
            padding: 2rem;
            background: white;
            border-radius: var(--radius);
            box-shadow: var(--shadow);
        }

        .feature-icon {
            background: var(--secondary);
            width: 70px;
            height: 70px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1.5rem;
            font-size: 1.8rem;
            color: white;
        }

        .feature h3 {
            color: var(--primary);
            margin-bottom: 1rem;
        }

        /* Reviews Section */
        .reviews-section {
            padding: 4rem 0;
            background: white;
        }

        .reviews-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .review-card {
            background: #f9f9f9;
            border-radius: var(--radius);
            padding: 2rem;
            box-shadow: var(--shadow);
            border-left: 4px solid var(--secondary);
            position: relative;
        }

        .review-header {
            display: flex;
            align-items: center;
            margin-bottom: 1.5rem;
        }

        .review-avatar {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: var(--primary);
            color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            font-weight: bold;
            margin-right: 1rem;
        }

        .review-info h4 {
            color: var(--primary);
            margin-bottom: 5px;
        }

        .review-info p {
            color: #777;
            font-size: 0.9rem;
        }

        .review-stars {
            color: #f1c40f;
            margin-bottom: 1rem;
        }

        .review-text {
            font-style: italic;
            line-height: 1.7;
        }

        .review-date {
            position: absolute;
            top: 2rem;
            right: 2rem;
            color: #999;
            font-size: 0.9rem;
        }

        /* Contact Section */
        .contact-section {
            background: var(--primary);
            color: white;
            padding: 4rem 0;
            text-align: center;
        }

        .contact-section .section-title h2 {
            color: white;
        }

        .contact-section .section-title h2:after {
            background: var(--accent);
        }

        .contact-options {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 2rem;
            margin-top: 3rem;
        }

        .contact-option {
            background: rgba(255, 255, 255, 0.1);
            padding: 2rem;
            border-radius: var(--radius);
            min-width: 250px;
            transition: transform 0.3s;
        }

        .contact-option:hover {
            transform: translateY(-5px);
            background: rgba(255, 255, 255, 0.15);
        }

        .contact-option i {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: var(--secondary);
        }

        .contact-option h3 {
            margin-bottom: 1rem;
        }

        .whatsapp-button {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: #25D366;
            color: white;
            padding: 12px 25px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            margin-top: 1rem;
            transition: all 0.3s;
        }

        .whatsapp-button:hover {
            background: #128C7E;
            transform: scale(1.05);
        }

        /* Footer */
        footer {
            background: #1a2530;
            color: white;
            padding: 3rem 0 1.5rem;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .footer-section h3 {
            margin-bottom: 1.5rem;
            font-size: 1.3rem;
            color: var(--secondary);
        }

        .footer-section ul {
            list-style: none;
        }

        .footer-section ul li {
            margin-bottom: 10px;
        }

        .footer-section ul li a {
            color: #ddd;
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-section ul li a:hover {
            color: var(--secondary);
        }

        .copyright {
            text-align: center;
            padding-top: 1.5rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #aaa;
            font-size: 0.9rem;
        }

        /* Responsive Design */
        @media (max-width: 992px) {
            nav ul {
                gap: 1rem;
            }
        }

        @media (max-width: 768px) {
            .mobile-menu {
                display: block;
            }
            
            nav ul {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background: var(--primary);
                flex-direction: column;
                padding: 1rem 0;
                box-shadow: 0 5px 10px rgba(0,0,0,0.2);
            }
            
            nav ul.active {
                display: flex;
            }
            
            nav ul li {
                text-align: center;
                padding: 10px 0;
            }
            
            .hero h2 {
                font-size: 2.2rem;
            }
            
            .hero p {
                font-size: 1.1rem;
            }
        }

        @media (max-width: 480px) {
            .hero h2 {
                font-size: 1.8rem;
            }
            
            .section-title h2 {
                font-size: 2rem;
            }
            
            .cta-button {
                display: block;
                margin: 10px auto;
                width: 90%;
                max-width: 300px;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <div class="logo-icon">
                        <i class="fas fa-graduation-cap"></i>
                    </div>
                    <div class="logo-text">
                        <h1>Jimmy Assignment Help Centre</h1>
                        <p>Professional Academic Assistance</p>
                    </div>
                </div>
                
                <div class="mobile-menu" id="mobileMenu">
                    <i class="fas fa-bars"></i>
                </div>
                
                <nav>
                    <ul id="navMenu">
                        <li><a href="#home" class="active">Home</a></li>
                        <li><a href="#services">Services</a></li>
                        <li><a href="#features">Why Choose Us</a></li>
                        <li><a href="#reviews">Reviews</a></li>
                        <li><a href="#contact">Contact</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <h2>QUALITY ASSIGNMENT HELP SERVICES</h2>
            <p>Expert academic assistance for students across all disciplines. From assignments to complete online classes, we provide reliable, high-quality support to help you achieve academic excellence.</p>
            <a href="#contact" class="cta-button">Get Help Now</a>
            <a href="#services" class="cta-button secondary">View Our Services</a>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services">
        <div class="container">
            <div class="section-title">
                <h2>Our Comprehensive Services</h2>
            </div>
            
            <div class="services-grid">
                <div class="service-card">
                    <h3><i class="fas fa-file-alt"></i> Academic Writing</h3>
                    <p>Professional writing services for all academic levels.</p>
                    <ul>
                        <li>Assignments</li>
                        <li>Research Papers</li>
                        <li>Essays</li>
                        <li>Reports & Presentations</li>
                        <li>Discussion Posts</li>
                        <li>Lab Reports</li>
                    </ul>
                </div>
                
                <div class="service-card">
                    <h3><i class="fas fa-laptop-code"></i> Technical Subjects</h3>
                    <p>Expert assistance with programming and technical courses.</p>
                    <ul>
                        <li>R Coding, Java, Python</li>
                        <li>C++, Stata, SPSS</li>
                        <li>Matlab & Data Analysis</li>
                        <li>All Math Topics</li>
                        <li>Algebra, Calculus, Statistics</li>
                        <li>Projects & Code Debugging</li>
                    </ul>
                </div>
                
                <div class="service-card">
                    <h3><i class="fas fa-flask"></i> Sciences & Humanities</h3>
                    <p>Comprehensive support across all disciplines.</p>
                    <ul>
                        <li>Biology, Chemistry & Physics</li>
                        <li>History & Government</li>
                        <li>Economics, Finance & Accounting</li>
                        <li>Philosophy, Psychology & Sociology</li>
                        <li>Online Classes (All Subjects)</li>
                        <li>Quizzes, Tests & Final Exams</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="features" id="features">
        <div class="container">
            <div class="section-title">
                <h2>Why Choose Jimmy Assignment Help</h2>
            </div>
            
            <div class="features-grid">
                <div class="feature">
                    <div class="feature-icon">
                        <i class="fas fa-check-circle"></i>
                    </div>
                    <h3>100% Original Work</h3>
                    <p>We guarantee plagiarism-free assignments with proper citations and references.</p>
                </div>
                
                <div class="feature">
                    <div class="feature-icon">
                        <i class="fas fa-clock"></i>
                    </div>
                    <h3>Urgent Requests Accepted</h3>
                    <p>Facing a tight deadline? We deliver quality work even on short notice.</p>
                </div>
                
                <div class="feature">
                    <div class="feature-icon">
                        <i class="fas fa-sync-alt"></i>
                    </div>
                    <h3>Unlimited Revisions</h3>
                    <p>We provide free updates and corrections until you're completely satisfied.</p>
                </div>
                
                <div class="feature">
                    <div class="feature-icon">
                        <i class="fas fa-dollar-sign"></i>
                    </div>
                    <h3>Affordable Pricing</h3>
                    <p>High-quality services at student-friendly prices with flexible payment options.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Reviews Section -->
    <section class="reviews-section" id="reviews">
        <div class="container">
            <div class="section-title">
                <h2>What Our Clients Say</h2>
                <p>Real feedback from students we've helped achieve academic success</p>
            </div>
            
            <div class="reviews-container">
                <!-- Review 1 -->
                <div class="review-card">
                    <div class="review-header">
                        <div class="review-avatar">SR</div>
                        <div class="review-info">
                            <h4>Sarah Mitchell</h4>
                            <p>MBA Student, Finance Major</p>
                        </div>
                    </div>
                    <div class="review-date">April 15, 2024</div>
                    <div class="review-stars">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                    </div>
                    <p class="review-text">"Jimmy helped me with a complex financial modeling assignment that was due in 48 hours. Not only did he deliver on time, but the work was impeccable. My professor commented on the thorough analysis. I've used his services for three courses now and will continue to do so!"</p>
                </div>
                
                <!-- Review 2 -->
                <div class="review-card">
                    <div class="review-header">
                        <div class="review-avatar">TJ</div>
                        <div class="review-info">
                            <h4>Thomas Johnson</h4>
                            <p>Computer Science Senior</p>
                        </div>
                    </div>
                    <div class="review-date">March 28, 2024</div>
                    <div class="review-stars">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                    </div>
                    <p class="review-text">"The Python data analysis project Jimmy completed for me was beyond expectations. Clean, well-documented code with excellent visualizations. He even recorded a 15-minute video explaining how the code works. This level of detail helped me understand the concepts for my exam."</p>
                </div>
                
                <!-- Review 3 -->
                <div class="review-card">
                    <div class="review-header">
                        <div class="review-avatar">MA</div>
                        <div class="review-info">
                            <h4>Maria Alvarez</h4>
                            <p>Psychology Graduate Student</p>
                        </div>
                    </div>
                    <div class="review-date">April 5, 2024</div>
                    <div class="review-stars">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                    </div>
                    <p class="review-text">"I was struggling with my 20-page research paper on cognitive behavioral therapy. Jimmy not only helped with the writing but also assisted with SPSS analysis for my results section. The paper received an A, and my advisor suggested I consider publishing it. Absolutely recommend!"</p>
                </div>
                
                <!-- Review 4 -->
                <div class="review-card">
                    <div class="review-header">
                        <div class="review-avatar">RK</div>
                        <div class="review-info">
                            <h4>Robert Kim</h4>
                            <p>Engineering Student</p>
                        </div>
                    </div>
                    <div class="review-date">February 18, 2024</div>
                    <div class="review-stars">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                    </div>
                    <p class="review-text">"I needed help with a complex thermodynamics assignment and MATLAB simulations. Jimmy delivered perfect work ahead of schedule. His understanding of engineering concepts is impressive. I've referred four friends to him, and all have been equally satisfied with his services."</p>
                </div>
                
                <!-- Review 5 -->
                <div class="review-card">
                    <div class="review-header">
                        <div class="review-avatar">EC</div>
                        <div class="review-info">
                            <h4>Emily Chen</h4>
                            <p>Online MBA Program</p>
                        </div>
                    </div>
                    <div class="review-date">January 30, 2024</div>
                    <div class="review-stars">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                    </div>
                    <p class="review-text">"As a working professional doing an online MBA, I needed help balancing my courses. Jimmy handled two of my online classes entirely - discussion posts, assignments, even group projects. My GPA has never been better, and I've learned so much from his well-researched submissions."</p>
                </div>
                
                <!-- Review 6 -->
                <div class="review-card">
                    <div class="review-header">
                        <div class="review-avatar">DW</div>
                        <div class="review-info">
                            <h4>David Williams</h4>
                            <p>Statistics Major</p>
                        </div>
                    </div>
                    <div class="review-date">April 10, 2024</div>
                    <div class="review-stars">
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                        <i class="fas fa-star"></i>
                    </div>
                    <p class="review-text">"The R coding and statistical analysis Jimmy provided for my thesis was phenomenal. He explained complex concepts in a way I could understand and even helped me prepare for my defense. His prompt responses and willingness to make revisions made the entire process stress-free."</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact-section" id="contact">
        <div class="container">
            <div class="section-title">
                <h2>Get Instant Help</h2>
                <p>Contact us directly via WhatsApp for quick responses and quotes</p>
            </div>
            
            <div class="contact-options">
                <div class="contact-option">
                    <i class="fab fa-whatsapp"></i>
                    <h3>Direct WhatsApp</h3>
                    <p>Message directly for instant assistance</p>
                    <a href="https://wa.me/qr/4PKBWS2XMM4VF1" class="whatsapp-button" target="_blank">
                        <i class="fab fa-whatsapp"></i> Message on WhatsApp
                    </a>
                </div>
                
                <div class="contact-option">
                    <i class="fas fa-users"></i>
                    <h3>Join Group</h3>
                    <p>Connect with other students in our WhatsApp group</p>
                    <a href="https://chat.whatsapp.com/K4pGzREL0Io5XN9v5McvbQ" class="whatsapp-button" target="_blank" style="background: #075E54;">
                        <i class="fab fa-whatsapp"></i> Join WhatsApp Group
                    </a>
                </div>
                
                <div class="contact-option">
                    <i class="fas fa-envelope"></i>
                    <h3>Our Guarantee</h3>
                    <p>✅ 100% Plagiarism-Free<br>
                       ✅ Unlimited Revisions<br>
                       ✅ Urgent Delivery<br>
                       ✅ Quality & Affordability</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>Jimmy Assignment Help Centre</h3>
                    <p>Providing professional academic assistance to students worldwide since 2018. We're committed to helping you achieve academic excellence with integrity and quality.</p>
                </div>
                
                <div class="footer-section">
                    <h3>Quick Links</h3>
                    <ul>
                        <li><a href="#home">Home</a></li>
                        <li><a href="#services">Services</a></li>
                        <li><a href="#features">Why Choose Us</a></li>
                        <li><a href="#reviews">Client Reviews</a></li>
                        <li><a href="#contact">Contact</a></li>
                    </ul>
                </div>
                
                <div class="footer-section">
                    <h3>Our Services</h3>
                    <ul>
                        <li><a href="#services">Assignments & Essays</a></li>
                        <li><a href="#services">Programming Help</a></li>
                        <li><a href="#services">Online Classes</a></li>
                        <li><a href="#services">Research Papers</a></li>
                        <li><a href="#services">STEM Subjects</a></li>
                    </ul>
                </div>
                
                <div class="footer-section">
                    <h3>Connect With Us</h3>
                    <ul>
                        <li><a href="https://wa.me/qr/4PKBWS2XMM4VF1" target="_blank"><i class="fab fa-whatsapp"></i> Direct WhatsApp</a></li>
                        <li><a href="https://chat.whatsapp.com/K4pGzREL0Io5XN9v5McvbQ" target="_blank"><i class="fab fa-whatsapp"></i> WhatsApp Group</a></li>
                        <li><i class="fas fa-phone"></i> Available 24/7 via WhatsApp</li>
                        <li><i class="fas fa-clock"></i> Urgent Requests Welcome</li>
                    </ul>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2024 Jimmy Assignment Help Centre. All rights reserved. | Academic assistance for reference and learning purposes.</p>
                <p style="margin-top: 10px; font-size: 0.8rem;">Disclaimer: We provide model solutions and tutoring assistance to help students learn. Students should use our work as a reference and submit original work in accordance with their institution's academic integrity policy.</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        document.getElementById('mobileMenu').addEventListener('click', function() {
            document.getElementById('navMenu').classList.toggle('active');
        });
        
        // Smooth scrolling for navigation links
        document.querySelectorAll('nav a').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                const targetSection = document.querySelector(targetId);
                
                // Close mobile menu if open
                document.getElementById('navMenu').classList.remove('active');
                
                // Scroll to section
                window.scrollTo({
                    top: targetSection.offsetTop - 80,
                    behavior: 'smooth'
                });
            });
        });
        
        // Update active nav link on scroll
        window.addEventListener('scroll', function() {
            const sections = document.querySelectorAll('section[id]');
            const navLinks = document.querySelectorAll('nav a');
            
            let current = '';
            
            sections.forEach(section => {
                const sectionTop = section.offsetTop;
                const sectionHeight = section.clientHeight;
                
                if (scrollY >= (sectionTop - 100)) {
                    current = section.getAttribute('id');
                }
            });
            
            navLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href') === `#${current}`) {
                    link.classList.add('active');
                }
            });
        });
        
        // Add current year to copyright
        document.addEventListener('DOMContentLoaded', function() {
            const yearSpan = document.querySelector('.copyright');
            if (yearSpan) {
                const currentYear = new Date().getFullYear();
                yearSpan.innerHTML = yearSpan.innerHTML.replace('2024', currentYear);
            }
        });
    </script>
</body>
</html>
