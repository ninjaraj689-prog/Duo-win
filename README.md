<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>BetPro - Sports & Casino Platform</title>

    <link rel="stylesheet" href="style.css">

    <!-- Google Font -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
</head>

<body>

    <!-- Header -->
    <header>
        <nav class="navbar">
            <div class="logo">BetPro</div>

            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>

            <a href="#" class="btn">Join Now</a>
        </nav>
    </header>

    <!-- Hero -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Experience the Future of Online Gaming</h1>

            <p>
                Enjoy sports, casino-style entertainment, and exciting offers
                on a secure and modern platform.
            </p>

            <div class="hero-buttons">
                <a href="#" class="btn">Get Started</a>
                <a href="#services" class="btn secondary">Explore</a>
            </div>
        </div>
    </section>

    <!-- About -->
    <section id="about" class="about">
        <div class="container">
            <h2>About Us</h2>

            <p>
                BetPro provides a modern entertainment platform with
                user-friendly design, fast performance, and secure access.
                We focus on delivering a smooth experience across all devices.
            </p>
        </div>
    </section>

    <!-- Services -->
    <section id="services" class="services">

        <h2>Our Services</h2>

        <div class="service-container">

            <div class="card">
                <i class="fas fa-futbol"></i>
                <h3>Sports</h3>
                <p>Follow live sports events and exciting competitions.</p>
            </div>

            <div class="card">
                <i class="fas fa-dice"></i>
                <h3>Casino Games</h3>
                <p>Enjoy a variety of entertaining casino-style games.</p>
            </div>

            <div class="card">
                <i class="fas fa-mobile-screen"></i>
                <h3>Mobile Friendly</h3>
                <p>Access the platform anytime from your phone or tablet.</p>
            </div>

        </div>

    </section>

    <!-- Contact -->
    <section id="contact" class="contact">

        <h2>Contact Us</h2>

        <form id="contactForm">

            <input
                type="text"
                placeholder="Your Name"
                required
            >

            <input
                type="email"
                placeholder="Your Email"
                required
            >

            <textarea
                rows="5"
                placeholder="Your Message"
                required
            ></textarea>

            <button type="submit" class="btn">
                Send Message
            </button>

        </form>

    </section>

    <!-- Footer -->
    <footer>

        <div class="social">

            <a href="#"><i class="fab fa-facebook"></i></a>

            <a href="#"><i class="fab fa-instagram"></i></a>

            <a href="#"><i class="fab fa-twitter"></i></a>

            <a href="#"><i class="fab fa-telegram"></i></a>

        </div>

        <p>
            © 2026 BetPro. All Rights Reserved.
        </p>

    </footer>

    <!-- Back To Top -->
    <button id="topBtn">
        <i class="fas fa-arrow-up"></i>
    </button>

    <script src="script.js"></script>

</body>
</html>
