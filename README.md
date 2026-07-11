<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aisha's Sweet Bite — Homemade Cakes in Italy</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Inter:wght@300;400;500;600&family=Homemade+Apple&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --cream: #FDF6F0;
            --blush: #F3E5DC;
            --terracotta: #C17F59;
            --cocoa: #6B4423;
            --text: #3D2914;
            --text-light: #8B7355;
            --whatsapp: #25D366;
            --rose: #E8B4B8;
            --sage: #A8B5A0;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--cream);
            color: var(--text);
            line-height: 1.7;
        }

        h1, h2, h3 {
            font-family: 'Playfair Display', serif;
        }

        .handwritten {
            font-family: 'Homemade Apple', cursive;
            color: var(--terracotta);
        }

        /* ========== NAVIGATION ========== */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(253, 246, 240, 0.97);
            backdrop-filter: blur(20px);
            z-index: 1000;
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid var(--blush);
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 1.6rem;
            font-weight: 700;
            color: var(--cocoa);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .logo i {
            color: var(--terracotta);
        }

        .logo span {
            font-family: 'Homemade Apple', cursive;
            font-size: 0.85rem;
            color: var(--terracotta);
            font-weight: normal;
            margin-left: 0.3rem;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
            align-items: center;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text);
            font-weight: 500;
            font-size: 0.9rem;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--terracotta);
        }

        .whatsapp-btn-nav {
            background: var(--whatsapp);
            color: white;
            padding: 0.6rem 1.5rem;
            border-radius: 50px;
            display: flex;
            align-items: center;
            gap: 0.5rem;
            text-decoration: none;
            font-weight: 600;
            font-size: 0.9rem;
            transition: all 0.3s;
        }

        .whatsapp-btn-nav:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(37, 211, 102, 0.3);
        }

        .mobile-menu {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--cocoa);
        }

        /* ========== HERO ========== */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            padding: 100px 5% 4rem;
            position: relative;
            overflow: hidden;
            background: linear-gradient(135deg, var(--cream) 0%, #FFFAF5 100%);
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -10%;
            right: -5%;
            width: 600px;
            height: 600px;
            background: var(--blush);
            border-radius: 50%;
            opacity: 0.5;
            z-index: 0;
        }

        .hero-content {
            max-width: 550px;
            z-index: 1;
            position: relative;
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: white;
            padding: 0.6rem 1.2rem;
            border-radius: 50px;
            font-size: 0.85rem;
            color: var(--terracotta);
            margin-bottom: 1.5rem;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            border: 1px solid var(--blush);
        }

        .hero h1 {
            font-size: 3.5rem;
            line-height: 1.1;
            color: var(--cocoa);
            margin-bottom: 1rem;
        }

        .hero h1 .handwritten {
            font-size: 4rem;
            display: block;
            margin-top: 0.3rem;
        }

        .hero p {
            font-size: 1.1rem;
            color: var(--text-light);
            margin-bottom: 2rem;
            max-width: 480px;
        }

        .hero-features {
            display: flex;
            gap: 1.5rem;
            margin-bottom: 2.5rem;
            flex-wrap: wrap;
        }

        .hero-feature {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            font-size: 0.9rem;
            color: var(--text-light);
        }

        .hero-feature i {
            color: var(--terracotta);
        }

        .hero-buttons {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .btn {
            padding: 1rem 2.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
            font-size: 1rem;
            font-family: inherit;
        }

        .btn-primary {
            background: var(--cocoa);
            color: white;
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(107, 68, 35, 0.25);
        }

        .btn-whatsapp {
            background: var(--whatsapp);
            color: white;
        }

        .btn-whatsapp:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(37, 211, 102, 0.3);
        }

        .btn-outline {
            background: white;
            color: var(--cocoa);
            border: 2px solid var(--blush);
        }

        .btn-outline:hover {
            background: var(--blush);
        }

        .hero-image {
            position: absolute;
            right: 5%;
            top: 50%;
            transform: translateY(-50%);
            width: 480px;
            height: 480px;
            z-index: 1;
        }

        .hero-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            border-radius: 30px;
            box-shadow: 0 30px 60px rgba(107, 68, 35, 0.15);
        }

        /* ========== SECTIONS ========== */
        section {
            padding: 5rem 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 3rem;
        }

        .section-header .handwritten {
            font-size: 1.4rem;
        }

        .section-header h2 {
            font-size: 2.5rem;
            color: var(--cocoa);
            margin-top: 0.3rem;
        }

        /* ========== STORY ========== */
        .story {
            background: white;
            border-radius: 30px;
            text-align: center;
            max-width: 800px;
        }

        .story p {
            color: var(--text-light);
            font-size: 1.05rem;
            line-height: 1.8;
            max-width: 600px;
            margin: 0 auto;
        }

        .story-signature {
            margin-top: 2rem;
            font-family: 'Homemade Apple', cursive;
            font-size: 2rem;
            color: var(--terracotta);
        }

        /* ========== CAKES GRID ========== */
        .cakes-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .cake-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            border: 1px solid var(--blush);
            transition: all 0.4s;
        }

        .cake-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 50px rgba(107, 68, 35, 0.1);
        }

        .cake-image {
            height: 240px;
            overflow: hidden;
            position: relative;
        }

        .cake-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .cake-card:hover .cake-image img {
            transform: scale(1.05);
        }

        .cake-badge {
            position: absolute;
            top: 1rem;
            left: 1rem;
            background: white;
            padding: 0.4rem 0.9rem;
            border-radius: 50px;
            font-size: 0.75rem;
            font-weight: 600;
            color: var(--terracotta);
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .cake-info {
            padding: 1.5rem;
        }

        .cake-info h3 {
            font-size: 1.2rem;
            color: var(--cocoa);
            margin-bottom: 0.5rem;
        }

        .cake-info p {
            font-size: 0.9rem;
            color: var(--text-light);
            margin-bottom: 1rem;
            line-height: 1.6;
        }

        .cake-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .cake-price {
            font-size: 1.3rem;
            font-weight: 700;
            color: var(--cocoa);
        }

        .cake-price span {
            font-size: 0.8rem;
            font-weight: 400;
            color: var(--text-light);
        }

        .order-btn-small {
            padding: 0.6rem 1.2rem;
            border-radius: 50px;
            background: var(--whatsapp);
            color: white;
            border: none;
            cursor: pointer;
            font-size: 0.85rem;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 0.4rem;
            text-decoration: none;
            transition: all 0.3s;
        }

        .order-btn-small:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(37, 211, 102, 0.3);
        }

        /* ========== CUSTOM BUILDER ========== */
        .builder-section {
            background: white;
            border-radius: 30px;
            padding: 3rem;
        }

        .builder-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: start;
        }

        .preview-box {
            background: var(--cream);
            border-radius: 25px;
            padding: 3rem;
            text-align: center;
            position: sticky;
            top: 100px;
            border: 2px solid var(--blush);
        }

        .cake-preview {
            width: 220px;
            height: 220px;
            background: var(--blush);
            border-radius: 50%;
            margin: 0 auto 1.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 5rem;
            position: relative;
        }

        .cake-preview::after {
            content: '';
            position: absolute;
            bottom: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 160px;
            height: 20px;
            background: rgba(0,0,0,0.05);
            border-radius: 50%;
        }

        .preview-price {
            font-size: 2.2rem;
            font-weight: 700;
            color: var(--cocoa);
        }

        .preview-price span {
            font-size: 1rem;
            font-weight: 400;
            color: var(--text-light);
        }

        .option-group {
            margin-bottom: 2rem;
        }

        .option-group label {
            display: block;
            font-weight: 600;
            color: var(--text);
            margin-bottom: 0.8rem;
            font-size: 0.95rem;
        }

        .option-pills {
            display: flex;
            flex-wrap: wrap;
            gap: 0.6rem;
        }

        .pill {
            padding: 0.6rem 1.2rem;
            border-radius: 50px;
            border: 2px solid var(--blush);
            background: white;
            cursor: pointer;
            font-size: 0.9rem;
            color: var(--text);
            transition: all 0.3s;
            font-family: inherit;
        }

        .pill:hover, .pill.active {
            background: var(--cocoa);
            color: white;
            border-color: var(--cocoa);
        }

        .flavor-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 0.8rem;
        }

        .flavor-box {
            padding: 1rem;
            border-radius: 15px;
            border: 2px solid var(--blush);
            background: white;
            cursor: pointer;
            text-align: center;
            transition: all 0.3s;
        }

        .flavor-box:hover, .flavor-box.active {
            border-color: var(--terracotta);
            background: var(--cream);
        }

        .flavor-box .emoji {
            font-size: 2rem;
            display: block;
            margin-bottom: 0.3rem;
        }

        .flavor-box .name {
            font-size: 0.85rem;
            font-weight: 500;
        }

        .topping-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 0.7rem;
        }

        .topping-box {
            aspect-ratio: 1;
            border-radius: 15px;
            border: 2px solid var(--blush);
            background: white;
            cursor: pointer;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 0.3rem;
            transition: all 0.3s;
            font-size: 1.8rem;
        }

        .topping-box:hover, .topping-box.active {
            border-color: var(--terracotta);
            background: var(--cream);
        }

        .topping-box span {
            font-size: 0.7rem;
            color: var(--text-light);
            font-weight: 500;
        }

        textarea {
            width: 100%;
            padding: 1rem;
            border-radius: 15px;
            border: 2px solid var(--blush);
            font-family: 'Homemade Apple', cursive;
            font-size: 1.1rem;
            color: var(--cocoa);
            resize: vertical;
            min-height: 80px;
            outline: none;
        }

        textarea:focus {
            border-color: var(--terracotta);
        }

        /* ========== TESTIMONIALS ========== */
        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .testimonial-card {
            background: white;
            padding: 2rem;
            border-radius: 20px;
            border: 1px solid var(--blush);
        }

        .stars {
            color: #FFB800;
            margin-bottom: 1rem;
            font-size: 0.9rem;
        }

        .testimonial-text {
            font-style: italic;
            color: var(--text);
            margin-bottom: 1.5rem;
            line-height: 1.8;
        }

        .testimonial-author {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .author-avatar {
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background: var(--blush);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 600;
            color: var(--cocoa);
            font-size: 0.9rem;
        }

        .author-info h4 {
            font-size: 0.95rem;
            color: var(--cocoa);
        }

        .author-info p {
            font-size: 0.8rem;
            color: var(--text-light);
        }

        /* ========== PROCESS ========== */
        .process-section {
            background: white;
            border-radius: 30px;
        }

        .process-steps {
            display: flex;
            justify-content: center;
            gap: 3rem;
            flex-wrap: wrap;
        }

        .process-step {
            text-align: center;
            max-width: 220px;
        }

        .step-circle {
            width: 70px;
            height: 70px;
            border-radius: 50%;
            background: var(--cream);
            border: 3px solid var(--terracotta);
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 1rem;
            font-family: 'Playfair Display', serif;
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--terracotta);
        }

        .process-step h3 {
            font-size: 1.2rem;
            color: var(--cocoa);
            margin-bottom: 0.5rem;
        }

        .process-step p {
            font-size: 0.9rem;
            color: var(--text-light);
        }

        /* ========== FOOTER ========== */
        footer {
            background: var(--cocoa);
            color: var(--cream);
            padding: 4rem 5% 2rem;
        }

        .footer-content {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 3rem;
        }

        .footer-brand .logo {
            color: var(--cream);
            margin-bottom: 1rem;
        }

        .footer-brand p {
            color: rgba(253, 246, 240, 0.7);
            font-size: 0.95rem;
            line-height: 1.8;
        }

        .footer-links h4 {
            font-family: 'Playfair Display', serif;
            font-size: 1.1rem;
            margin-bottom: 1.5rem;
        }

        .footer-links ul {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 0.8rem;
        }

        .footer-links a {
            color: rgba(253, 246, 240, 0.7);
            text-decoration: none;
            font-size: 0.9rem;
            transition: color 0.3s;
        }

        .footer-links a:hover {
            color: var(--cream);
        }

        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 1.5rem;
        }

        .social-links a {
            width: 42px;
            height: 42px;
            border-radius: 50%;
            background: rgba(255,255,255,0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--cream);
            text-decoration: none;
            transition: all 0.3s;
        }

        .social-links a:hover {
            background: var(--terracotta);
            transform: translateY(-3px);
        }

        .footer-bottom {
            max-width: 1400px;
            margin: 3rem auto 0;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            text-align: center;
            color: rgba(253, 246, 240, 0.5);
            font-size: 0.85rem;
        }

        /* ========== FLOATING WHATSAPP ========== */
        .float-whatsapp {
         
