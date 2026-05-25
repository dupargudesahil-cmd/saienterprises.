<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sai Enterprises & Online Services</title>
    <!-- Google Fonts & FontAwesome Icons -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --primary: #0056b3;
            --secondary: #ff7300;
            --dark: #212529;
            --light: #f8f9fa;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        body {
            background-color: var(--light);
            color: var(--dark);
            line-height: 1.6;
        }

        /* Header & Navigation */
        header {
            background: #ffffff;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .navbar {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 20px;
        }

        .logo {
            font-size: 24px;
            font-weight: 700;
            color: var(--primary);
        }

        .logo span {
            color: var(--secondary);
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 20px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 600;
            transition: 0.3s;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, rgba(0,86,179,0.95), rgba(0,40,90,0.95)), url('https://images.unsplash.com/photo-1451187580459-43490279c0fa?q=80&w=1200') no-repeat center center/cover;
            color: white;
            padding: 100px 20px;
            text-align: center;
        }

        .hero h1 {
            font-size: 42px;
            margin-bottom: 15px;
        }

        .hero p {
            font-size: 18px;
            margin-bottom: 30px;
            opacity: 0.9;
        }

        .btn-main {
            background: var(--secondary);
            color: white;
            padding: 12px 30px;
            text-decoration: none;
            font-weight: 600;
            border-radius: 5px;
            transition: 0.3s;
            display: inline-block;
        }

        .btn-main:hover {
            background: #e06500;
            transform: translateY(-2px);
        }

        /* Services Grid */
        .services-section {
            max-width: 1200px;
            margin: 60px auto;
            padding: 0 20px;
        }

        .section-title {
            text-align: center;
            margin-bottom: 40px;
            font-size: 32px;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 60px;
            height: 4px;
            background: var(--secondary);
            margin: 10px auto 0;
            border-radius: 2px;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
        }

        .service-card {
            background: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            text-align: center;
            transition: 0.3s;
            border-top: 4px solid var(--primary);
        }

        .service-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.1);
        }

        .service-card i {
            font-size: 40px;
            color: var(--secondary);
            margin-bottom: 15px;
        }

        .service-card h3 {
            margin-bottom: 10px;
            font-size: 20px;
        }

        /* Contact Section */
        .contact-container {
            max-width: 1200px;
            margin: 60px auto;
            padding: 0 20px;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 40px;
        }

        .contact-info {
            background: white;
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .info-item {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-bottom: 25px;
        }

        .info-item i {
            font-size: 24px;
            color: var(--primary);
            width: 30px;
            text-align: center;
        }

        .info-item a {
            color: inherit;
            text-decoration: none;
            transition: 0.2s;
        }

        .info-item a:hover {
            color: var(--primary);
        }

        .contact-form {
            background: white;
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: 600;
        }

        .form-group input, .form-group select, .form-group textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-size: 16px;
        }

        .submit-btn {
            background: var(--primary);
            color: white;
            border: none;
            padding: 12px 20px;
            font-size: 16px;
            font-weight: 600;
            border-radius: 4px;
            cursor: pointer;
            width: 100%;
            transition: 0.3s;
        }

        .submit-btn:hover {
            background: #004494;
        }

        /* Footer */
        footer {
            background: var(--dark);
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 60px;
        }

        /* Floating WhatsApp Button */
        .whatsapp-float {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background-color: #25d366;
            color: white;
            border-radius: 50%;
            width: 60px;
            height: 60px;
            text-align: center;
            font-size: 30px;
            box-shadow: 2px 2px 10px rgba(0,0,0,0.2);
            z-index: 100;
            display: flex;
            align-items: center;
            justify-content: center;
            text-decoration: none;
            transition: transform 0.3s;
        }

        .whatsapp-float:hover {
            transform: scale(1.1);
        }

        @media (max-width: 768px) {
            .navbar { flex-direction: column; gap: 15px; }
            .hero h1 { font-size: 30px; }
        }
    </style>
</head>
<body>

    <!-- Header Navigation -->
    <header>
        <nav class="navbar">
            <div class="logo">Sai <span>Enterprises</span></div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Home Section -->
    <section class="hero" id="home">
        <h1>Sai Enterprises & Online Services</h1>
        <p>Fast, Reliable, and Professional Government Documentation & Digital Kiosk Solutions</p>
        <a href="#contact" class="btn-main">Get Direct Assistance</a>
    </section>

    <!-- Services Section -->
    <section class="services-section" id="services">
        <h2 class="section-title">Our Essential Services</h2>
        <div class="services-grid">
            
            <div class="service-card">
                <i class="fa-solid fa-id-card"></i>
                <h3>Govt Registration</h3>
                <p>Hassle-free application for PAN Cards, Aadhaar adjustments, and vital state certification processes.</p>
            </div>

            <div class="service-card">
                <i class="fa-solid fa-file-invoice"></i>
                <h3>Official Documentation</h3>
                <p>Professional layouts for business reports, loan project synopses, and tailored job resumes.</p>
            </div>

            <div class="service-card">
                <i class="fa-solid fa-file-shield"></i>
                <h3>Tenders & Procurement</h3>
                <p>End-to-end guidance for portal updates, tracking government bidding systems, and custom layouts.</p>
            </div>

            <div class="service-card">
                <i class="fa-solid fa-wallet"></i>
                <h3>Banking & Utilities</h3>
                <p>Secure online bill settlements, micro-banking assistance, and immediate digital recharges.</p>
            </div>

        </div>
    </section>

    <!-- Contact & Application Section -->
    <h2 class="section-title" id="contact">Get In Touch</h2>
    <section class="contact-container">
        
        <!-- Address Details Column -->
        <div class="contact-info">
            <h3>Contact Information</h3>
            <p style="margin-bottom: 30px; color:#666;">Drop a line or send an email. We are ready to help process your files quickly.</p>
            
            <div class="info-item">
                <i class="fa-solid fa-phone"></i>
                <div>
                    <strong>Call / WhatsApp</strong>
                    <p><a href="tel:+919423141879">+91 9423141879</a></p>
                </div>
            </div>

            <div class="info-item">
                <i class="fa-solid fa-envelope"></i>
                <div>
                    <strong>Email Address</strong>
                    <p><a href="mailto:dupargudesahil@gmail.com">dupargudesahil@gmail.com</a></p>
                </div>
            </div>

            <div class="info-item">
                <i class="fa-solid fa-location-dot"></i>
                <div>
                    <strong>Location</strong>
                    <p>Solapur, Maharashtra, India</p>
                </div>
            </div>

            <div class="info-item">
                <i class="fa-solid fa-clock"></i>
                <div>
                    <strong>Business Hours</strong>
                    <p>Monday - Saturday: 9:00 AM - 8:00 PM</p>
                </div>
            </div>
        </div>

        <!-- Lead Inquiry Form -->
        <div class="contact-form">
            <h3>Submit an Online Inquiry</h3>
            <form action="#" method="POST" style="margin-top:20px;">
                <div class="form-group">
                    <label>Full Name</label>
                    <input type="text" placeholder="Enter your full name" required>
                </div>
                <div class="form-group">
                    <label>Mobile Number</label>
                    <input type="tel" placeholder="Enter 10-digit number" required>
                </div>
                <div class="form-group">
                    <label>Required Service</label>
                    <select required>
                        <option value="" disabled selected>Select service type...</option>
                        <option value="pan">PAN / Identity Registration</option>
                        <option value="docs">Project Reports & Resume Drafting</option>
                        <option value="tenders">Tenders & Contract Applications</option>
                        <option value="utility">Bill Payments & Banking Systems</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>Additional Notes</label>
                    <textarea rows="3" placeholder="Describe your requirement..."></textarea>
                </div>
                <button type="submit" class="submit-btn">Send Service Request</button>
            </form>
        </div>

    </section>

    <!-- Footer Area -->
    <footer>
        <p>&copy; 2026 Sai Enterprises and Online Services. All Rights Reserved.</p>
    </footer>

    <!-- Floating Quick Support WhatsApp Button -->
    <a href="https://wa.me/919423141879" class="whatsapp-float" target="_blank" title="Chat with us on WhatsApp">
        <i class="fa-brands fa-whatsapp"></i>
    </a>

</body>
</html>
