Welcome to the samgamingtech wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sam Gaming Tech | Pro Hardware</title>
    <style>
        /* --- DESIGN & COLORS --- */
        :root {
            --dark-bg: #050505;
            --card-bg: #121212;
            --accent: #00ff9d; /* Neon Green / Matrix Style */
            --text-white: #ffffff;
        }

        body {
            margin: 0;
            font-family: 'Segoe UI', Arial, sans-serif;
            background-color: var(--dark-bg);
            color: var(--text-white);
            overflow-x: hidden;
        }

        /* --- THE BRANDED LOGO --- */
        .navbar {
            display: flex;
            justify-content: center;
            padding: 30px;
            background: rgba(0,0,0,0.8);
            border-bottom: 1px solid #333;
        }

        .brand-name {
            font-size: 2.5rem;
            font-weight: 900;
            text-transform: uppercase;
            letter-spacing: 5px;
            color: var(--text-white);
            text-shadow: 0 0 10px var(--accent), 0 0 20px var(--accent);
        }

        .brand-name span {
            color: var(--accent);
        }

        /* --- HERO SECTION --- */
        .hero {
            height: 60vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            background: linear-gradient(rgba(0,0,0,0.6), var(--dark-bg)), 
                        url('https://images.unsplash.com/photo-1511512578047-dfb367046420?q=80&w=2070');
            background-size: cover;
            background-position: center;
        }

        .hero h2 {
            font-size: 3rem;
            margin-bottom: 10px;
        }

        .hero p {
            color: #ccc;
            font-size: 1.2rem;
            max-width: 600px;
        }

        /* --- CONTACT BOX --- */
        .contact-box {
            margin: 50px auto;
            max-width: 600px;
            background: var(--card-bg);
            padding: 40px;
            border-radius: 15px;
            text-align: center;
            border: 1px solid #222;
        }

        .email-link {
            display: block;
            margin-top: 20px;
            font-size: 1.5rem;
            color: var(--accent);
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }

        .email-link:hover {
            letter-spacing: 1px;
            text-shadow: 0 0 15px var(--accent);
        }

        footer {
            text-align: center;
            padding: 40px;
            font-size: 0.9rem;
            color: #555;
        }
    </style>
</head>
<body>

    <nav class="navbar">
        <div class="brand-name">SAM <span>GAMING TECH</span></div>
    </nav>

    <header class="hero">
        <h2>Level Up Your Knowledge</h2>
        <p>The latest in PC components, gaming peripherals, and tech reviews.</p>
    </header>

    <main>
        <section class="contact-box">
            <h3>Contact for Business & Reviews</h3>
            <p>Ready to collaborate or want your product featured on Sam Gaming Tech?</p>
            <a href="mailto:samuelmanu005@gmail.com" class="email-link">
                samuelmanu005@gmail.com
            </a>
        </section>
    </main>

    <footer>
        <p>&copy; 2025 Sam Gaming Tech. All Rights Reserved.</p>
    </footer>

</body>
</html>