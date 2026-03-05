# Arnauval-fam4
Aesthetic apparel website
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Arnauval.fam</title>
    <style>
        /* --- CSS STYLES --- */
        @import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;600&family=Montserrat:wght@300;400&display=swap');

        :root {
            --bg-color: #F9F8F6; /* Soft Cream */
            --text-color: #2C2C2C; /* Soft Black */
            --accent-color: #8C7B75; /* Muted Taupe */
            --gold: #D4AF37;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            font-family: 'Montserrat', sans-serif;
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Typography */
        h1, h2, h3 {
            font-family: 'Cormorant Garamond', serif;
            font-weight: 300;
        }

        /* Navigation */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 2rem 5%;
            position: fixed;
            width: 100%;
            top: 0;
            background-color: rgba(249, 248, 246, 0.9);
            backdrop-filter: blur(5px);
            z-index: 1000;
        }

        .logo {
            font-size: 1.5rem;
            letter-spacing: 2px;
            text-transform: uppercase;
            font-weight: 600;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-color);
            margin-left: 2rem;
            font-size: 0.8rem;
            letter-spacing: 1px;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--accent-color);
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 5rem;
            margin-bottom: 1rem;
            letter-spacing: -2px;
        }

        .hero p {
            font-size: 1.1rem;
            color: var(--accent-color);
            max-width: 400px;
            margin-bottom: 2rem;
        }

        .scroll-down {
            position: absolute;
            bottom: 40px;
            font-size: 0.8rem;
            letter-spacing: 2px;
            animation: bounce 2s infinite;
        }

        /* Content Sections */
        .section {
            padding: 6rem 10%;
            min-height: 80vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .section-title {
            font-size: 3rem;
            margin-bottom: 3rem;
            text-align: center;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .card {
            background: white;
            padding: 2rem;
            border: 1px solid #eee;
            transition: transform 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
            border-color: var(--accent-color);
        }

        .card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 3rem;
            border-top: 1px solid #eee;
            font-size: 0.8rem;
            color: var(--accent-color);
        }

        /* Animations */
        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% {transform: translateY(0);}
            40% {transform: translateY(-10px);}
            60% {transform: translateY(-5px);}
        }

        /* Mobile Adjustments */
        @media (max-width: 768px) {
            .hero h1 { font-size: 3rem; }
            .nav-links { display: none; } /* Simplified for demo */
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav>
        <div class="logo">Arnauval.fam</div>
        <div class="nav-links">
            <a href="#about">About</a>
            <a href="#gallery">Gallery</a>
            <a href="#contact">Contact</a>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <h1>Arnauval</h1>
        <p>Est. 2024. A digital sanctuary for the family.</p>
        <div class="scroll-down">SCROLL</div>
    </section>

    <!-- About Section -->
    <section id="about" class="section">
        <h2 class="section-title">The Family</h2>
        <div class="grid">
            <div class="card">
                <h3>Heritage</h3>
                <p>Rooted in tradition, growing towards the future. We believe in the power of connection and shared memories.</p>
            </div>
            <div class="card">
                <h3>Values</h3>
                <p>Integrity, creativity, and kindness. These are the pillars that hold our family together.</p>
            </div>
            <div class="card">
                <h3>Future</h3>
                <p>Building a legacy that lasts beyond us. A space for our stories to be told.</p>
            </div>
        </div>
    </section>

    <!-- Gallery / Links Section -->
    <section id="gallery" class="section" style="background-color: #F2F0EB;">
        <h2 class="section-title">Moments</h2>
        <div class="grid">
            <div class="card" style="height: 300px; background: #ddd; display: flex; align-items: center; justify-content: center; color: #888;">
                [Photo Placeholder]
            </div>
            <div class="card" style="height: 300px; background: #ddd; display: flex; align-items: center; justify-content: center; color: #888;">
                [Photo Placeholder]
            </div>
            <div class="card" style="height: 300px; background: #ddd; display: flex; align-items: center; justify-content: center; color: #888;">
                [Photo Placeholder]
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2024 Arnauval.fam. All rights reserved.</p>
        <p>Designed with aesthetic intent.</p>
    </footer>

</body>
</html>
