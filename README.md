<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Equine Telehealth Platform | 24/7 Veterinary Care for Elite Horse Operations</title>
    <meta name="description" content="B2B veterinary telemedicine platform providing 24/7 access to board-certified equine veterinarians. Reduce costs by 40%, eliminate call-out fees, integrated health records.">
    <style>
        :root {
            --primary: #0a1929;
            --secondary: #1e3a5f;
            --accent: #00bcd4;
            --success: #4caf50;
            --gold: #ffd700;
            --text: #2c3e50;
            --light: #f8fafc;
            --dark-bg: #0f172a;
            --gradient-1: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            --gradient-2: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            --gradient-3: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            --gradient-4: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
            line-height: 1.6;
            color: var(--text);
            overflow-x: hidden;
        }
        
        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(10, 25, 41, 0.98);
            backdrop-filter: blur(10px);
            z-index: 1000;
            box-shadow: 0 2px 30px rgba(0,0,0,0.2);
            transition: all 0.3s;
        }
        
        nav.scrolled {
            background: rgba(10, 25, 41, 1);
            box-shadow: 0 2px 20px rgba(0,0,0,0.3);
        }
        
        nav .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px 40px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-size: 24px;
            font-weight: 800;
            color: white;
            text-decoration: none;
            letter-spacing: -0.5px;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        .logo-icon {
            width: 40px;
            height: 40px;
            background: var(--gradient-3);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
        }
        
        .logo span {
            color: var(--accent);
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 35px;
            align-items: center;
        }
        
        nav a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s;
            font-size: 15px;
        }
        
        nav a:hover {
            color: var(--accent);
        }
        
        .cta-nav {
            background: var(--accent);
            padding: 12px 30px;
            border-radius: 30px;
            color: white !important;
            font-weight: 600;
            transition: all 0.3s;
            box-shadow: 0 4px 15px rgba(0, 188, 212, 0.3);
        }
        
        .cta-nav:hover {
            background: #00acc1;
            transform: translateY(-2px);
            box-shadow: 0 6px 25px rgba(0, 188, 212, 0.4);
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #0a1929 0%, #1e3a5f 50%, #2c5282 100%);
            color: white;
            padding: 200px 40px 120px;
            position: relative;
            overflow: hidden;
        }
        
        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: 
                radial-gradient(circle at 20% 50%, rgba(0, 188, 212, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(102, 126, 234, 0.1) 0%, transparent 50%);
        }
        
        .hero .container {
            max-width: 1400px;
            margin: 0 auto;
            position: relative;
            z-index: 1;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 80px;
            align-items: center;
        }
        
        .hero-content h1 {
            font-size: 62px;
            font-weight: 900;
            margin-bottom: 25px;
            line-height: 1.1;
            letter-spacing: -2px;
            animation: fadeInUp 1s ease-out;
        }
        
        .hero-content .subtitle {
            font-size: 28px;
            margin-bottom: 20px;
            opacity: 0.95;
            font-weight: 300;
            animation: fadeInUp 1s ease-out 0.2s both;
        }
        
        .hero-content .description {
            font-size: 20px;
            opacity: 0.85;
            margin-bottom: 40px;
            line-height: 1.8;
            animation: fadeInUp 1s ease-out 0.4s both;
        }
        
        .hero-buttons {
            display: flex;
            gap: 20px;
            margin-bottom: 60px;
            animation: fadeInUp 1s ease-out 0.6s both;
        }
        
        .btn-primary {
            background: var(--accent);
            color: white;
            padding: 18px 40px;
            border-radius: 35px;
            text-decoration: none;
            font-weight: 700;
            font-size: 18px;
            transition: all 0.3s;
            display: inline-block;
            box-shadow: 0 6px 25px rgba(0, 188, 212, 0.4);
        }
        
        .btn-primary:hover {
            background: #00acc1;
            transform: translateY(-3px);
            box-shadow: 0 10px 35px rgba(0, 188, 212, 0.5);
        }
        
        .btn-secondary {
            background: transparent;
            color: white;
            border: 2px solid white;
            padding: 18px 40px;
            border-radius: 35px;
            text-decoration: none;
            font-weight: 700;
            font-size: 18px;
            transition: all 0.3s;
            display: inline-block;
        }
        
        .btn-secondary:hover {
            background: white;
            color: var(--primary);
            transform: translateY(-3px);
        }
        
        .hero-stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
            animation: fadeInUp 1s ease-out 0.8s both;
        }
        
        .stat-item {
            text-align: center;
            padding: 20px;
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 15px;
            border: 1px solid rgba(255, 255, 255, 0.2);
            transition: all 0.3s;
        }
        
        .stat-item:hover {
            transform: translateY(-5px);
            background: rgba(255, 255, 255, 0.15);
        }
        
        .stat-number {
            font-size: 36px;
            font-weight: 900;
            color: var(--gold);
            margin-bottom: 8px;
        }
        
        .stat-label {
            font-size: 14px;
            opacity: 0.9;
        }
        
        .hero-visual {
            position: relative;
            animation: fadeInRight 1s ease-out 0.4s both;
        }
        
        .hero-image-placeholder {
            width: 100%;
            height: 500px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 25px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 120px;
            border: 2px solid rgba(255, 255, 255, 0.2);
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            position: relative;
            overflow: hidden;
        }
        
        .hero-image-placeholder::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255,255,255,0.1), transparent);
            animation: shimmer 3s infinite;
        }
        
        @keyframes shimmer {
            0% { transform: translateX(-100%) translateY(-100%) rotate(45deg); }
            100% { transform: translateX(100%) translateY(100%) rotate(45deg); }
        }
        
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        @keyframes fadeInRight {
            from {
                opacity: 0;
                transform: translateX(50px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }
        
        /* Section Styles */
        .section {
            padding: 120px 40px;
        }
        
        .section-light {
            background: var(--light);
        }
        
        .section-dark {
            background: var(--dark-bg);
            color: white;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
        }
        
        .section-header {
            text-align: center;
            margin-bottom: 80px;
        }
        
        .section-badge {
            display: inline-block;
            background: var(--accent);
            color: white;
            padding: 8px 20px;
            border-radius: 25px;
            font-size: 14px;
            font-weight: 700;
            margin-bottom: 20px;
            letter-spacing: 0.5px;
            text-transform: uppercase;
        }
        
        .section-header h2 {
            font-size: 52px;
            font-weight: 900;
            color: var(--primary);
            margin-bottom: 25px;
            letter-spacing: -1.5px;
        }
        
        .section-dark .section-header h2 {
            color: white;
        }
        
        .section-header p {
            font-size: 22px;
            color: #64748b;
            max-width: 800px;
            margin: 0 auto;
            line-height: 1.7;
        }
        
        .section-dark .section-header p {
            color: rgba(255, 255, 255, 0.8);
        }
        
        /* Problem/Solution */
        .problem-solution {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            margin-top: 60px;
        }
        
        .problem-box, .solution-box {
            padding: 50px;
            border-radius: 25px;
            position: relative;
            overflow: hidden;
        }
        
        .problem-box {
            background: linear-gradient(135deg, #f5576c 0%, #d32f2f 100%);
            color: white;
        }
        
        .solution-box {
            background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
            color: white;
        }
        
        .problem-box h3, .solution-box h3 {
            font-size: 32px;
            margin-bottom: 30px;
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .problem-box ul, .solution-box ul {
            list-style: none;
        }
        
        .problem-box li, .solution-box li {
            padding: 15px 0;
            padding-left: 35px;
            position: relative;
            font-size: 18px;
            line-height: 1.6;
        }
        
        .problem-box li::before {
            content: '✗';
            position: absolute;
            left: 0;
            font-size: 24px;
            font-weight: bold;
        }
        
        .solution-box li::before {
            content: '✓';
            position: absolute;
            left: 0;
            font-size: 24px;
            font-weight: bold;
        }
        
        /* Features Grid */
        .features-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 40px;
            margin-top: 60px;
        }
        
        .feature-card {
            background: white;
            padding: 45px;
            border-radius: 25px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.08);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            border: 2px solid transparent;
            position: relative;
            overflow: hidden;
        }
        
        .feature-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 5px;
            background: var(--gradient-3);
            transform: scaleX(0);
            transition: transform 0.4s;
        }
        
        .feature-card:hover {
            transform: translateY(-15px);
            box-shadow: 0 25px 60px rgba(0,0,0,0.15);
            border-color: var(--accent);
        }
        
        .feature-card:hover::before {
            transform: scaleX(1);
        }
        
        .feature-icon {
            width: 80px;
            height: 80px;
            background: var(--gradient-3);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 40px;
            margin-bottom: 25px;
            box-shadow: 0 8px 25px rgba(0, 188, 212, 0.3);
        }
        
        .feature-card h3 {
            font-size: 24px;
            margin-bottom: 15px;
            color: var(--primary);
        }
        
        .feature-card p {
            color: #64748b;
            line-height: 1.8;
            font-size: 16px;
        }
        
        /* Integration Section */
        .integration-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 30px;
            margin-top: 60px;
        }
        
        .integration-card {
            background: rgba(255, 255, 255, 0.05);
            border: 2px solid rgba(255, 255, 255, 0.1);
            padding: 40px;
            border-radius: 20px;
            text-align: center;
            transition: all 0.3s;
        }
        
        .integration-card:hover {
            background: rgba(255, 255, 255, 0.08);
            border-color: var(--accent);
            transform: translateY(-10px);
        }
        
        .integration-icon {
            font-size: 48px;
            margin-bottom: 20px;
        }
        
        .integration-card h4 {
            font-size: 20px;
            margin-bottom: 10px;
            color: white;
        }
        
        .integration-card p {
            font-size: 14px;
            opacity: 0.8;
        }
        
        /* Pricing Section */
        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 30px;
            margin-top: 60px;
        }
        
        .pricing-card {
            background: white;
            border-radius: 25px;
            padding: 45px 35px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.08);
            transition: all 0.4s;
            border: 3px solid transparent;
            position: relative;
        }
        
        .pricing-card.popular {
            border-color: var(--accent);
            transform: scale(1.05);
            box-shadow: 0 20px 60px rgba(0, 188, 212, 0.2);
        }
        
        .pricing-card.popular::before {
            content: 'MOST POPULAR';
            position: absolute;
            top: 20px;
            right: -35px;
            background: var(--accent);
            color: white;
            padding: 5px 40px;
            font-size: 11px;
            font-weight: 700;
            transform: rotate(45deg);
            letter-spacing: 0.5px;
        }
        
        .pricing-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 25px 60px rgba(0,0,0,0.15);
        }
        
        .pricing-tier {
            font-size: 14px;
            font-weight: 700;
            color: var(--accent);
            margin-bottom: 10px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }
        
        .pricing-price {
            font-size: 48px;
            font-weight: 900;
            color: var(--primary);
            margin-bottom: 5px;
        }
        
        .pricing-price span {
            font-size: 20px;
            font-weight: 500;
            color: #64748b;
        }
        
        .pricing-subtitle {
            font-size: 14px;
            color: #64748b;
            margin-bottom: 25px;
        }
        
        .pricing-features {
            list-style: none;
            margin: 25px 0;
        }
        
        .pricing-features li {
            padding: 12px 0;
            padding-left: 30px;
            position: relative;
            font-size: 15px;
            color: #64748b;
        }
        
        .pricing-features li::before {
            content: '✓';
            position: absolute;
            left: 0;
            color: var(--success);
            font-weight: bold;
            font-size: 18px;
        }
        
        .pricing-cta {
            width: 100%;
            padding: 15px;
            border-radius: 30px;
            border: 2px solid var(--accent);
            background: transparent;
            color: var(--accent);
            font-weight: 700;
            font-size: 16px;
            cursor: pointer;
            transition: all 0.3s;
            margin-top: 25px;
        }
        
        .pricing-cta:hover {
            background: var(--accent);
            color: white;
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(0, 188, 212, 0.3);
        }
        
        /* Stats Section */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 40px;
            margin-top: 60px;
        }
        
        .stat-card {
            text-align: center;
            padding: 40px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 20px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            transition: all 0.3s;
        }
        
        .stat-card:hover {
            background: rgba(255, 255, 255, 0.08);
            transform: translateY(-5px);
        }
        
        .stat-card-number {
            font-size: 56px;
            font-weight: 900;
            color: var(--gold);
            margin-bottom: 15px;
        }
        
        .stat-card-label {
            font-size: 18px;
            opacity: 0.9;
        }
        
        .stat-card-sublabel {
            font-size: 14px;
            opacity: 0.7;
            margin-top: 5px;
        }
        
        /* Technology Section */
        .tech-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 40px;
            margin-top: 60px;
        }
        
        .tech-card {
            background: white;
            padding: 45px;
            border-radius: 25px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.08);
            transition: all 0.3s;
        }
        
        .tech-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 60px rgba(0,0,0,0.12);
        }
        
        .tech-badge {
            display: inline-block;
            background: var(--gradient-3);
            color: white;
            padding: 8px 20px;
            border-radius: 20px;
            font-size: 13px;
            font-weight: 700;
            margin-bottom: 20px;
        }
        
        .tech-card h3 {
            font-size: 28px;
            margin-bottom: 20px;
            color: var(--primary);
        }
        
        .tech-card ul {
            list-style: none;
        }
        
        .tech-card li {
            padding: 10px 0;
            padding-left: 30px;
            position: relative;
            color: #64748b;
            font-size: 15px;
        }
        
        .tech-card li::before {
            content: '▸';
            position: absolute;
            left: 0;
            color: var(--accent);
            font-weight: bold;
        }
        
        /* CTA Section */
        .cta-section {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 100px 40px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        
        .cta-section::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
            animation: pulse 15s infinite;
        }
        
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }
        
        .cta-content {
            position: relative;
            z-index: 1;
        }
        
        .cta-section h2 {
            font-size: 56px;
            margin-bottom: 25px;
            font-weight: 900;
        }
        
        .cta-section p {
            font-size: 24px;
            opacity: 0.95;
            margin-bottom: 50px;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
        }
        
        .cta-buttons {
            display: flex;
            gap: 25px;
            justify-content: center;
            flex-wrap: wrap;
        }
        
        .btn-large {
            padding: 22px 50px;
            font-size: 20px;
            border-radius: 40px;
        }
        
        /* Footer */
        footer {
            background: #0f172a;
            color: white;
            padding: 80px 40px 40px;
        }
        
        .footer-content {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 60px;
            margin-bottom: 50px;
        }
        
        .footer-section h3 {
            color: var(--accent);
            margin-bottom: 25px;
            font-size: 20px;
        }
        
        .footer-section p {
            opacity: 0.8;
            line-height: 1.9;
            font-size: 15px;
        }
        
        .footer-section ul {
            list-style: none;
        }
        
        .footer-section li {
            margin-bottom: 15px;
        }
        
        .footer-section a {
            color: rgba(255, 255, 255, 0.8);
            text-decoration: none;
            transition: color 0.3s;
            font-size: 15px;
        }
        
        .footer-section a:hover {
            color: var(--accent);
        }
        
        .footer-bottom {
            text-align: center;
            padding-top: 40px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            opacity: 0.6;
        }
        
        .social-links {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }
        
        .social-links a {
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s;
        }
        
        .social-links a:hover {
            background: var(--accent);
            transform: translateY(-3px);
        }
        
        /* Responsive */
        @media (max-width: 1200px) {
            .hero .container {
                grid-template-columns: 1fr;
                gap: 60px;
            }
            
            .features-grid,
            .tech-grid {
                grid-template-columns: repeat(2, 1fr);
            }
            
            .pricing-grid,
            .integration-grid,
            .stats-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }
        
        @media (max-width: 768px) {
            .hero {
                padding: 150px 30px 80px;
            }
            
            .hero-content h1 {
                font-size: 42px;
            }
            
            .hero-content .subtitle {
                font-size: 22px;
            }
            
            nav ul {
                display: none;
            }
            
            .features-grid,
            .tech-grid,
            .pricing-grid,
            .integration-grid,
            .stats-grid,
            .problem-solution {
                grid-template-columns: 1fr;
            }
            
            .section-header h2 {
                font-size: 36px;
            }
            
            .footer-content {
                grid-template-columns: 1fr;
            }
        }
        
        /* Scroll animations */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s;
        }
        
        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav id="nav">
        <div class="container">
            <a href="#" class="logo">
                <div class="logo-icon">🏥</div>
                <span>Equine<strong>Care</strong></span>
            </a>
            <ul>
                <li><a href="#features">Features</a></li>
                <li><a href="#platform">Platform</a></li>
                <li><a href="#pricing">Pricing</a></li>
                <li><a href="#technology">Technology</a></li>
                <li><a href="#investors">Investors</a></li>
            </ul>
            <a href="#contact" class="cta-nav">Request Demo</a>
        </div>
    </nav>
    
    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <div class="hero-content">
                <h1>24/7 Veterinary Care Connected to Every Stall</h1>
                <p class="subtitle">Veterinary Telemedicine for Elite Horse Operations</p>
                <p class="description">
                    Reduce vet costs by 40%. Eliminate call-out fees. Instant access to board-certified equine veterinarians from any stall, anywhere, anytime.
                </p>
                
                <div class="hero-buttons">
                    <a href="#contact" class="btn-primary">Schedule Demo</a>
                    <a href="#pricing" class="btn-secondary">View Pricing</a>
                </div>
                
                <div class="hero-stats">
                    <div class="stat-item">
                        <div class="stat-number">40%</div>
                        <div class="stat-label">Cost Reduction</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">24/7</div>
                        <div class="stat-label">Vet Availability</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number">&lt;5min</div>
                        <div class="stat-label">Emergency Response</div>
                    </div>
                </div>
            </div>
            
            <div class="hero-visual">
                <div class="hero-image-placeholder">
                    🐴
                </div>
            </div>
        </div>
    </section>
    
    <!-- Problem/Solution -->
    <section class="section section-light">
        <div class="container">
            <div class="section-header">
                <div class="section-badge">THE CHALLENGE</div>
                <h2>Elite Facilities Deserve Better</h2>
                <p>Training facilities and breeding farms face mounting challenges with traditional veterinary care</p>
            </div>
            
            <div class="problem-solution fade-in">
                <div class="problem-box">
                    <h3>❌ The Problem</h3>
                    <ul>
                        <li>24-48 hour wait times for routine vet visits</li>
                        <li>$300-$800 emergency call-out fees</li>
                        <li>Inconsistent care across multiple veterinarians</li>
                        <li>Disconnected health records and genetic data</li>
                        <li>Poor communication with horse owners</li>
                        <li>60% of visits could be handled remotely</li>
                    </ul>
                </div>
                
                <div class="solution-box">
                    <h3>✓ Our Solution</h3>
                    <ul>
                        <li>Instant access to board-certified equine vets</li>
                        <li>$0 call-out fees with flat monthly subscription</li>
                        <li>Consistent care with integrated health records</li>
                        <li>Genetic + nutrition data in one platform</li>
                        <li>Client portal for transparent owner updates</li>
                        <li>40% cost reduction vs traditional vet care</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Features -->
    <section id="features" class="section">
        <div class="container">
            <div class="section-header">
                <div class="section-badge">CORE FEATURES</div>
                <h2>Everything Your Facility Needs</h2>
                <p>Comprehensive veterinary telemedicine platform designed specifically for elite horse operations</p>
            </div>
            
            <div class="features-grid fade-in">
                <div class="feature-card">
                    <div class="feature-icon">📹</div>
                    <h3>HD Video Consultations</h3>
                    <p>Connect with board-certified equine veterinarians via crystal-clear HD video. Screen sharing for x-rays, lab results, and diagnostic images. Mobile app + web access.</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">🚨</div>
                    <h3>24/7 Emergency Triage</h3>
                    <p>Immediate access to on-call veterinarians (&lt;5 min response). Emergency assessment, guidance, and local vet coordination when physical exams are needed.</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">📊</div>
                    <h3>Integrated Health Records</h3>
                    <p>Centralized health history for all horses. Vaccination tracking, medication logs, lab results, and genetic profiles - all in one platform.</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">🧬</div>
                    <h3>Genetic Data Integration</h3>
                    <p>View genetic test results within health records. Disease risk alerts, breeding insights, and nutrition optimization based on genetic markers.</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">🤖</div>
                    <h3>AI Health Monitoring</h3>
                    <p>Predictive health alerts and early warning systems. Pattern recognition across facilities for outbreak detection. Preventive care recommendations.</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">💊</div>
                    <h3>Prescription Management</h3>
                    <p>Digital prescriptions with pharmacy coordination. Medication reminders, drug interaction warnings, and refill automation.</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">👥</div>
                    <h3>Team Collaboration</h3>
                    <p>Role-based access for trainers, grooms, and owners. Task management, notes, and communication threads. Perfect for multi-person facilities.</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">📱</div>
                    <h3>Client Portal</h3>
                    <p>Horse owners access their horse's health records, recent consultations, upcoming appointments, and billing - all from their phone.</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">📈</div>
                    <h3>Analytics & Reporting</h3>
                    <p>Health trends and patterns. Cost analysis by horse. Treatment outcomes. Benchmark comparisons with similar facilities.</p>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Platform Integration -->
    <section id="platform" class="section section-dark">
        <div class="container">
            <div class="section-header">
                <div class="section-badge" style="background: var(--gold); color: var(--primary);">PLATFORM INTEGRATION</div>
                <h2>Part of Comprehensive Ecosystem</h2>
                <p>Integrated with genetic testing, nutrition, insurance, and performance analytics for unparalleled insights</p>
            </div>
            
            <div class="integration-grid fade-in">
                <div class="integration-card">
                    <div class="integration-icon">🧬</div>
                    <h4>EquiGenix</h4>
                    <p>Genetic testing and analysis. Disease risk scores. Performance traits. Breeding insights.</p>
                </div>
                
                <div class="integration-card">
                    <div class="integration-icon">🌾</div>
                    <h4>Horse Capital Nutrition</h4>
                    <p>Custom supplement subscriptions. Nutrition recommendations. Weight tracking.</p>
                </div>
                
                <div class="integration-card">
                    <div class="integration-icon">🛡️</div>
                    <h4>Sire & Shield</h4>
                    <p>Insurance brokerage. Claims automation. Pre-authorization workflows.</p>
                </div>
                
                <div class="integration-card">
                    <div class="integration-icon">📊</div>
                    <h4>Performance Analytics</h4>
                    <p>AI-powered insights. Insurance underwriting. Pre-purchase screening.</p>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Pricing -->
    <section id="pricing" class="section section-light">
        <div class="container">
            <div class="section-header">
                <div class="section-badge">PRICING</div>
                <h2>Simple, Transparent Pricing</h2>
                <p>Choose the plan that fits your operation. No hidden fees. Cancel anytime.</p>
            </div>
            
            <div class="pricing-grid fade-in">
                <div class="pricing-card">
                    <div class="pricing-tier">Basic</div>
                    <div class="pricing-price">$500<span>/month</span></div>
                    <div class="pricing-subtitle">Up to 10 horses</div>
                    <ul class="pricing-features">
                        <li>24/7 vet access</li>
                        <li>Video consultations</li>
                        <li>Health records</li>
                        <li>Mobile app</li>
                        <li>Email support</li>
                    </ul>
                    <button class="pricing-cta">Get Started</button>
                </div>
                
                <div class="pricing-card popular">
                    <div class="pricing-tier">Standard</div>
                    <div class="pricing-price">$1,000<span>/month</span></div>
                    <div class="pricing-subtitle">11-25 horses</div>
                    <ul class="pricing-features">
                        <li>Everything in Basic</li>
                        <li>Emergency triage</li>
                        <li>Team collaboration</li>
                        <li>Client portal</li>
                        <li>Priority support</li>
                        <li>Analytics dashboard</li>
                    </ul>
                    <button class="pricing-cta">Get Started</button>
                </div>
                
                <div class="pricing-card">
                    <div class="pricing-tier">Premium</div>
                    <div class="pricing-price">$1,500<span>/month</span></div>
                    <div class="pricing-subtitle">26-50 horses</div>
                    <ul class="pricing-features">
                        <li>Everything in Standard</li>
                        <li>Genetic integration</li>
                        <li>AI health monitoring</li>
                        <li>Advanced analytics</li>
                        <li>Dedicated CSM</li>
                        <li>Custom reporting</li>
                    </ul>
                    <button class="pricing-cta">Get Started</button>
                </div>
                
                <div class="pricing-card">
                    <div class="pricing-tier">Enterprise</div>
                    <div class="pricing-price">$2,000<span>/month</span></div>
                    <div class="pricing-subtitle">50+ horses</div>
                    <ul class="pricing-features">
                        <li>Everything in Premium</li>
                        <li>Multi-site management</li>
                        <li>API access</li>
                        <li>White-label option</li>
                        <li>Custom integrations</li>
                        <li>24/7 phone support</li>
                    </ul>
                    <button class="pricing-cta">Contact Sales</button>
                </div>
            </div>
            
            <div style="text-align: center; margin-top: 60px;">
                <p style="font-size: 18px; color: #64748b;">All plans include: Unlimited health records • Mobile app access • Video consultations • Prescription management</p>
                <p style="font-size: 16px; color: #64748b; margin-top: 20px;"><strong>Add-ons:</strong> Genetic Integration Tier (+$300/mo) • Premium Support Package (+$200/mo)</p>
            </div>
        </div>
    </section>
    
    <!-- Technology -->
    <section id="technology" class="section">
        <div class="container">
            <div class="section-header">
                <div class="section-badge">TECHNOLOGY</div>
                <h2>Built for Scale & Security</h2>
                <p>Enterprise-grade infrastructure with HIPAA-equivalent compliance and 99.9% uptime</p>
            </div>
            
            <div class="tech-grid fade-in">
                <div class="tech-card">
                    <div class="tech-badge">INFRASTRUCTURE</div>
                    <h3>Cloud Native</h3>
                    <ul>
                        <li>AWS HIPAA-compliant hosting</li>
                        <li>Multi-region redundancy</li>
                        <li>Auto-scaling capacity</li>
                        <li>99.9% uptime SLA</li>
                        <li>Sub-second API response</li>
                    </ul>
                </div>
                
                <div class="tech-card">
                    <div class="tech-badge">SECURITY</div>
                    <h3>Enterprise Security</h3>
                    <ul>
                        <li>SOC 2 Type II certified</li>
                        <li>AES-256 encryption at rest</li>
                        <li>TLS 1.3 in transit</li>
                        <li>Multi-factor authentication</li>
                        <li>Role-based access control</li>
                    </ul>
                </div>
                
                <div class="tech-card">
                    <div class="tech-badge">AI/ML</div>
                    <h3>Predictive Intelligence</h3>
                    <ul>
                        <li>Health risk prediction (75%+ accuracy)</li>
                        <li>Early warning systems</li>
                        <li>Outbreak detection</li>
                        <li>Treatment efficacy analysis</li>
                        <li>Continuous learning models</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Stats -->
    <section class="section section-dark">
        <div class="container">
            <div class="section-header">
                <div class="section-badge" style="background: var(--gold); color: var(--primary);">MARKET OPPORTUNITY</div>
                <h2>Massive, Underserved Market</h2>
                <p>$450M TAM with zero scaled competitors</p>
            </div>
            
            <div class="stats-grid fade-in">
                <div class="stat-card">
                    <div class="stat-card-number">$2B+</div>
                    <div class="stat-card-label">Equine Vet Market</div>
                    <div class="stat-card-sublabel">Annual US spend</div>
                </div>
                
                <div class="stat-card">
                    <div class="stat-card-number">25,500</div>
                    <div class="stat-card-label">Target Facilities</div>
                    <div class="stat-card-sublabel">Training + breeding + private</div>
                </div>
                
                <div class="stat-card">
                    <div class="stat-card-number">15,000</div>
                    <div class="stat-card-label">Vet Shortage</div>
                    <div class="stat-card-sublabel">Equine vets needed</div>
                </div>
                
                <div class="stat-card">
                    <div class="stat-card-number">60%</div>
                    <div class="stat-card-label">Remote-Capable</div>
                    <div class="stat-card-sublabel">Visits handled via telemedicine</div>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Investors -->
    <section id="investors" class="section section-light">
        <div class="container">
            <div class="section-header">
                <div class="section-badge">FOR INVESTORS</div>
                <h2>Compelling Investment Opportunity</h2>
                <p>Capital efficient path to $100M+ valuation</p>
            </div>
            
            <div class="stats-grid fade-in" style="grid-template-columns: repeat(3, 1fr);">
                <div class="stat-card" style="background: white; border: 2px solid var(--accent);">
                    <div class="stat-card-number" style="color: var(--accent);">$17.5M</div>
                    <div class="stat-card-label" style="color: var(--primary);">Year 5 Revenue</div>
                    <div class="stat-card-sublabel" style="color: #64748b;">145% CAGR</div>
                </div>
                
                <div class="stat-card" style="background: white; border: 2px solid var(--success);">
                    <div class="stat-card-number" style="color: var(--success);">48%</div>
                    <div class="stat-card-label" style="color: var(--primary);">EBITDA Margin</div>
                    <div class="stat-card-sublabel" style="color: #64748b;">$8.5M Year 5</div>
                </div>
                
                <div class="stat-card" style="background: white; border: 2px solid var(--gold);">
                    <div class="stat-card-number" style="color: var(--gold);">24:1</div>
                    <div class="stat-card-label" style="color: var(--primary);">LTV:CAC Ratio</div>
                    <div class="stat-card-sublabel" style="color: #64748b;">Exceptional unit economics</div>
                </div>
            </div>
            
            <div style="text-align: center; margin-top: 80px;">
                <h3 style="font-size: 36px; margin-bottom: 30px; color: var(--primary);">Investment Opportunity</h3>
                <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 40px; max-width: 1000px; margin: 0 auto;">
                    <div style="background: white; padding: 40px; border-radius: 20px; box-shadow: 0 10px 40px rgba(0,0,0,0.08);">
                        <h4 style="color: var(--accent); font-size: 20px; margin-bottom: 15px;">Raising</h4>
                        <p style="font-size: 42px; font-weight: 900; color: var(--primary);">$2M</p>
                        <p style="color: #64748b; margin-top: 10px;">Seed/Series A</p>
                    </div>
                    <div style="background: white; padding: 40px; border-radius: 20px; box-shadow: 0 10px 40px rgba(0,0,0,0.08);">
                        <h4 style="color: var(--success); font-size: 20px; margin-bottom: 15px;">Exit Target</h4>
                        <p style="font-size: 42px; font-weight: 900; color: var(--primary);">$100M+</p>
                        <p style="color: #64748b; margin-top: 10px;">Year 5-7</p>
                    </div>
                    <div style="background: white; padding: 40px; border-radius: 20px; box-shadow: 0 10px 40px rgba(0,0,0,0.08);">
                        <h4 style="color: var(--gold); font-size: 20px; margin-bottom: 15px;">ROI Potential</h4>
                        <p style="font-size: 42px; font-weight: 900; color: var(--primary);">22-70x</p>
                        <p style="color: #64748b; margin-top: 10px;">78-95% IRR</p>
                    </div>
                </div>
            </div>
        </div>
    </section>
    
    <!-- CTA -->
    <section id="contact" class="cta-section">
        <div class="cta-content">
            <h2>Ready to Transform Your Facility?</h2>
            <p>Join elite training facilities and breeding farms already using Equine Telehealth Platform</p>
            
            <div class="cta-buttons">
                <a href="mailto:contact@equinetelehealth.com" class="btn-primary btn-large">Schedule Demo</a>
                <a href="#pricing" class="btn-secondary btn-large">View Pricing</a>
            </div>
            
            <div style="margin-top: 60px;">
                <p style="font-size: 18px; opacity: 0.9;">Part of Equine Technology Platform • $1.5B-$2.6B Total Platform Value</p>
            </div>
        </div>
    </section>
    
    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-section">
                <h3>Equine Telehealth Platform</h3>
                <p>24/7 veterinary telemedicine for elite horse operations. Reduce costs, improve care, and give your horses the healthcare they deserve.</p>
                <div class="social-links">
                    <a href="#">📘</a>
                    <a href="#">🐦</a>
                    <a href="#">📷</a>
                    <a href="#">💼</a>
                </div>
            </div>
            
            <div class="footer-section">
                <h3>Platform</h3>
                <ul>
                    <li><a href="#features">Features</a></li>
                    <li><a href="#pricing">Pricing</a></li>
                    <li><a href="#technology">Technology</a></li>
                    <li><a href="#">Mobile App</a></li>
                    <li><a href="#">Integrations</a></li>
                </ul>
            </div>
            
            <div class="footer-section">
                <h3>Company</h3>
                <ul>
                    <li><a href="#">About Us</a></li>
                    <li><a href="#">Careers</a></li>
                    <li><a href="#">Press Kit</a></li>
                    <li><a href="#investors">Investors</a></li>
                    <li><a href="#">Contact</a></li>
                </ul>
            </div>
            
            <div class="footer-section">
                <h3>Resources</h3>
                <ul>
                    <li><a href="#">Blog</a></li>
                    <li><a href="#">Help Center</a></li>
                    <li><a href="#">Veterinarians</a></li>
                    <li><a href="#">Privacy Policy</a></li>
                    <li><a href="#">Terms of Service</a></li>
                </ul>
            </div>
        </div>
        
        <div class="footer-bottom">
            <p>&copy; 2025 Equine Telehealth Platform by Ocala Innovation Partners</p>
            <p style="margin-top: 10px; font-size: 13px;">Part of Equine Technology Platform | CONFIDENTIAL - For Qualified Investors</p>
        </div>
    </footer>
    
    <script>
        // Scroll effects
        window.addEventListener('scroll', () => {
            const nav = document.getElementById('nav');
            if (window.scrollY > 50) {
                nav.classList.add('scrolled');
            } else {
                nav.classList.remove('scrolled');
            }
            
            // Fade in animations
            const fadeElements = document.querySelectorAll('.fade-in');
            fadeElements.forEach(el => {
                const rect = el.getBoundingClientRect();
                if (rect.top < window.innerHeight * 0.8) {
                    el.classList.add('visible');
                }
            });
        });
        
        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });
        
        // Trigger initial fade-in check
        window.dispatchEvent(new Event('scroll'));
    </script>
</body>
</html>
