<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ApexFlow - Modern Digital Platform for Smart Financial Growth</title>
    <meta name="description" content="ApexFlow is a premium fintech platform built for fast growth, secure technology, and smart online opportunities. Start your financial journey today.">
    <meta name="keywords" content="fintech, digital platform, investment, secure, dashboard, growth">
    <link rel="stylesheet" href="styles.css">
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
</head>
<body>
    <!-- Loading Screen -->
    <div class="loading-screen" id="loadingScreen">
        <div class="loader">
            <div class="neon-pulse"></div>
            <p>ApexFlow</p>
        </div>
    </div>

    <!-- Floating Particles Background -->
    <div class="particles-bg" id="particlesContainer"></div>

    <!-- Navigation Bar -->
    <nav class="navbar">
        <div class="navbar-container">
            <div class="logo">
                <span class="logo-icon">⚡</span>
                <span class="logo-text">ApexFlow</span>
            </div>
            
            <div class="nav-menu" id="navMenu">
                <a href="#home" class="nav-link active">Home</a>
                <a href="#about" class="nav-link">About</a>
                <a href="#plans" class="nav-link">Plans</a>
                <a href="#features" class="nav-link">Features</a>
                <a href="#team" class="nav-link">Team</a>
                <a href="#faq" class="nav-link">FAQ</a>
                <a href="#contact" class="nav-link">Contact</a>
            </div>

            <div class="nav-buttons">
                <button class="btn-login">Login</button>
                <button class="btn-register">Register</button>
                <div class="hamburger" id="hamburger">
                    <span></span>
                    <span></span>
                    <span></span>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <div class="hero-text">
                <h1 class="hero-title">Smart Digital Opportunities <span class="gradient-text">For Everyone</span></h1>
                <p class="hero-subtitle">ApexFlow is a modern digital platform built for fast growth, secure technology, and smart online opportunities.</p>
                
                <div class="hero-buttons">
                    <button class="btn-primary">
                        <span>Get Started</span>
                        <i class="fas fa-arrow-right"></i>
                    </button>
                    <button class="btn-secondary">
                        <span>Learn More</span>
                    </button>
                </div>

                <div class="hero-stats">
                    <div class="stat">
                        <h3><span class="counter" data-target="50000">0</span>+</h3>
                        <p>Active Users</p>
                    </div>
                    <div class="stat">
                        <h3><span class="counter" data-target="500">0</span>M+</h3>
                        <p>Transactions</p>
                    </div>
                    <div class="stat">
                        <h3><span class="counter" data-target="98">0</span>%</h3>
                        <p>Security Rate</p>
                    </div>
                </div>
            </div>

            <div class="hero-dashboard">
                <div class="dashboard-mockup">
                    <div class="dashboard-header">
                        <div class="dash-dot"></div>
                        <div class="dash-dot"></div>
                        <div class="dash-dot"></div>
                    </div>
                    <div class="dashboard-content">
                        <div class="dash-card balance">
                            <p>Total Balance</p>
                            <h2>$45,230</h2>
                            <div class="balance-chart">
                                <svg viewBox="0 0 100 30" class="spark-line">
                                    <polyline points="0,25 15,15 30,20 45,10 60,18 75,8 90,15 100,12" fill="none" stroke="#00ff88" stroke-width="2"/>
                                </svg>
                            </div>
                        </div>
                        <div class="dash-card earnings">
                            <p>Earnings</p>
                            <h3>+$2,845</h3>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div class="scroll-indicator">
            <div class="mouse"></div>
            <span>Scroll to explore</span>
        </div>
    </section>

    <!-- Features Section -->
    <section id="features" class="features">
        <div class="section-header">
            <h2>Premium Features</h2>
            <p>Everything you need for financial success</p>
        </div>

        <div class="features-grid">
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-shield-alt"></i>
                </div>
                <h3>Secure & Reliable</h3>
                <p>Bank-level encryption and advanced security protocols protect your assets 24/7</p>
                <div class="feature-glow"></div>
            </div>

            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-bolt"></i>
                </div>
                <h3>Instant Withdraw</h3>
                <p>Lightning-fast withdrawal process with minimal fees and zero delays</p>
                <div class="feature-glow"></div>
            </div>

            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-mobile-alt"></i>
                </div>
                <h3>Mobile Friendly</h3>
                <p>Seamless experience across all devices with our intuitive mobile application</p>
                <div class="feature-glow"></div>
            </div>

            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-chart-line"></i>
                </div>
                <h3>Smart Dashboard</h3>
                <p>Real-time analytics and insights to make informed financial decisions</p>
                <div class="feature-glow"></div>
            </div>

            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-headset"></i>
                </div>
                <h3>24/7 Support</h3>
                <p>Professional support team available round the clock to assist you</p>
                <div class="feature-glow"></div>
            </div>

            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-tachometer-alt"></i>
                </div>
                <h3>Fast Transactions</h3>
                <p>Process transactions in milliseconds with our high-speed infrastructure</p>
                <div class="feature-glow"></div>
            </div>
        </div>
    </section>

    <!-- Dashboard Section -->
    <section id="dashboard" class="dashboard-section">
        <div class="section-header">
            <h2>Advanced Dashboard</h2>
            <p>Professional tools for serious investors</p>
        </div>

        <div class="dashboard-wrapper">
            <div class="main-dashboard">
                <div class="dashboard-top">
                    <div class="balance-card">
                        <div class="card-header">
                            <p class="card-label">Total Balance</p>
                            <i class="fas fa-eye-slash"></i>
                        </div>
                        <h1 class="balance-amount">$45,230.50</h1>
                        <div class="balance-change positive">
                            <i class="fas fa-arrow-up"></i>
                            <span>+12.5% this month</span>
                        </div>
                    </div>

                    <div class="action-buttons">
                        <button class="action-btn deposit">
                            <i class="fas fa-arrow-down"></i>
                            <span>Deposit</span>
                        </button>
                        <button class="action-btn withdraw">
                            <i class="fas fa-arrow-up"></i>
                            <span>Withdraw</span>
                        </button>
                        <button class="action-btn transfer">
                            <i class="fas fa-exchange-alt"></i>
                            <span>Transfer</span>
                        </button>
                    </div>
                </div>

                <div class="dashboard-middle">
                    <div class="earnings-chart">
                        <div class="chart-header">
                            <h3>Earnings Overview</h3>
                            <div class="chart-filters">
                                <button class="filter-btn active">Week</button>
                                <button class="filter-btn">Month</button>
                                <button class="filter-btn">Year</button>
                            </div>
                        </div>
                        <svg class="earnings-graph" viewBox="0 0 500 200">
                            <defs>
                                <linearGradient id="chartGradient" x1="0%" y1="0%" x2="0%" y2="100%">
                                    <stop offset="0%" style="stop-color:#00ff88;stop-opacity:0.3" />
                                    <stop offset="100%" style="stop-color:#00ff88;stop-opacity:0" />
                                </linearGradient>
                            </defs>
                            <polyline points="10,150 60,120 110,100 160,80 210,90 260,60 310,70 360,50 410,40 460,55" 
                                      fill="url(#chartGradient)" stroke="#00ff88" stroke-width="3"/>
                            <circle cx="10" cy="150" r="4" fill="#00ff88"/>
                            <circle cx="60" cy="120" r="4" fill="#00ff88"/>
                            <circle cx="110" cy="100" r="4" fill="#00ff88"/>
                            <circle cx="160" cy="80" r="4" fill="#00ff88"/>
                            <circle cx="210" cy="90" r="4" fill="#00ff88"/>
                            <circle cx="260" cy="60" r="4" fill="#00ff88"/>
                            <circle cx="310" cy="70" r="4" fill="#00ff88"/>
                            <circle cx="360" cy="50" r="4" fill="#00ff88"/>
                            <circle cx="410" cy="40" r="4" fill="#00ff88"/>
                            <circle cx="460" cy="55" r="4" fill="#00ff88"/>
                        </svg>
                    </div>

                    <div class="wallet-cards">
                        <div class="wallet-card">
                            <div class="wallet-header">
                                <div class="wallet-icon ethereum"></div>
                                <div class="wallet-info">
                                    <p class="wallet-label">Ethereum</p>
                                    <p class="wallet-amount">2.45 ETH</p>
                                </div>
                            </div>
                            <p class="wallet-value">$4,890</p>
                        </div>

                        <div class="wallet-card">
                            <div class="wallet-header">
                                <div class="wallet-icon bitcoin"></div>
                                <div class="wallet-info">
                                    <p class="wallet-label">Bitcoin</p>
                                    <p class="wallet-amount">0.85 BTC</p>
                                </div>
                            </div>
                            <p class="wallet-value">$35,700</p>
                        </div>

                        <div class="wallet-card">
                            <div class="wallet-header">
                                <div class="wallet-icon usdt"></div>
                                <div class="wallet-info">
                                    <p class="wallet-label">USDT</p>
                                    <p class="wallet-amount">4,640 USDT</p>
                                </div>
                            </div>
                            <p class="wallet-value">$4,640</p>
                        </div>
                    </div>
                </div>

                <div class="dashboard-bottom">
                    <div class="recent-transactions">
                        <div class="transactions-header">
                            <h3>Recent Transactions</h3>
                            <a href="#" class="view-all">View All</a>
                        </div>
                        <div class="transaction-list">
                            <div class="transaction-item">
                                <div class="transaction-icon deposit-icon">
                                    <i class="fas fa-arrow-down"></i>
                                </div>
                                <div class="transaction-details">
                                    <p class="transaction-title">Deposit</p>
                                    <p class="transaction-time">2 hours ago</p>
                                </div>
                                <p class="transaction-amount positive">+$1,500</p>
                            </div>

                            <div class="transaction-item">
                                <div class="transaction-icon">
                                    <i class="fas fa-exchange-alt"></i>
                                </div>
                                <div class="transaction-details">
                                    <p class="transaction-title">Investment Return</p>
                                    <p class="transaction-time">5 hours ago</p>
                                </div>
                                <p class="transaction-amount positive">+$245</p>
                            </div>

                            <div class="transaction-item">
                                <div class="transaction-icon">
                                    <i class="fas fa-arrow-up"></i>
                                </div>
                                <div class="transaction-details">
                                    <p class="transaction-title">Withdrawal</p>
                                    <p class="transaction-time">1 day ago</p>
                                </div>
                                <p class="transaction-amount negative">-$500</p>
                            </div>

                            <div class="transaction-item">
                                <div class="transaction-icon">
                                    <i class="fas fa-gift"></i>
                                </div>
                                <div class="transaction-details">
                                    <p class="transaction-title">Referral Bonus</p>
                                    <p class="transaction-time">3 days ago</p>
                                </div>
                                <p class="transaction-amount positive">+$350</p>
                            </div>
                        </div>
                    </div>

                    <div class="team-stats">
                        <div class="stats-header">
                            <h3>Team Statistics</h3>
                        </div>
                        <div class="stats-grid">
                            <div class="stat-card">
                                <div class="stat-icon">
                                    <i class="fas fa-users"></i>
                                </div>
                                <div class="stat-info">
                                    <p class="stat-label">Team Members</p>
                                    <p class="stat-value">245</p>
                                </div>
                            </div>

                            <div class="stat-card">
                                <div class="stat-icon">
                                    <i class="fas fa-coins"></i>
                                </div>
                                <div class="stat-info">
                                    <p class="stat-label">Total Earnings</p>
                                    <p class="stat-value">$12,450</p>
                                </div>
                            </div>

                            <div class="stat-card">
                                <div class="stat-icon">
                                    <i class="fas fa-network-wired"></i>
                                </div>
                                <div class="stat-info">
                                    <p class="stat-label">Network Value</p>
                                    <p class="stat-value">$2.8M</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Investment Plans Section -->
    <section id="plans" class="plans">
        <div class="section-header">
            <h2>Investment Plans</h2>
            <p>Choose the perfect plan for your financial goals</p>
        </div>

        <div class="plans-grid">
            <div class="plan-card">
                <div class="plan-badge">Basic</div>
                <div class="plan-price">
                    <span class="currency">ETB</span>
                    <span class="amount">900</span>
                </div>
                <div class="plan-details">
                    <div class="detail-row">
                        <span>Daily Income</span>
                        <span class="value">ETB 45</span>
                    </div>
                    <div class="detail-row">
                        <span>Total Return</span>
                        <span class="value">ETB 1,350</span>
                    </div>
                    <div class="detail-row">
                        <span>Duration</span>
                        <span class="value">30 Days</span>
                    </div>
                    <div class="detail-row">
                        <span>ROI</span>
                        <span class="value">50%</span>
                    </div>
                </div>
                <button class="btn-invest">Invest Now</button>
                <div class="plan-glow"></div>
            </div>

            <div class="plan-card featured">
                <div class="plan-badge premium">Premium</div>
                <div class="plan-price">
                    <span class="currency">ETB</span>
                    <span class="amount">1,500</span>
                </div>
                <div class="plan-details">
                    <div class="detail-row">
                        <span>Daily Income</span>
                        <span class="value">ETB 90</span>
                    </div>
                    <div class="detail-row">
                        <span>Total Return</span>
                        <span class="value">ETB 2,700</span>
                    </div>
                    <div class="detail-row">
                        <span>Duration</span>
                        <span class="value">30 Days</span>
                    </div>
                    <div class="detail-row">
                        <span>ROI</span>
                        <span class="value">80%</span>
                    </div>
                </div>
                <button class="btn-invest featured-btn">Invest Now</button>
                <div class="plan-glow"></div>
            </div>

            <div class="plan-card">
                <div class="plan-badge">Pro</div>
                <div class="plan-price">
                    <span class="currency">ETB</span>
                    <span class="amount">2,800</span>
                </div>
                <div class="plan-details">
                    <div class="detail-row">
                        <span>Daily Income</span>
                        <span class="value">ETB 168</span>
                    </div>
                    <div class="detail-row">
                        <span>Total Return</span>
                        <span class="value">ETB 5,040</span>
                    </div>
                    <div class="detail-row">
                        <span>Duration</span>
                        <span class="value">30 Days</span>
                    </div>
                    <div class="detail-row">
                        <span>ROI</span>
                        <span class="value">80%</span>
                    </div>
                </div>
                <button class="btn-invest">Invest Now</button>
                <div class="plan-glow"></div>
            </div>

            <div class="plan-card">
                <div class="plan-badge">Elite</div>
                <div class="plan-price">
                    <span class="currency">ETB</span>
                    <span class="amount">5,600</span>
                </div>
                <div class="plan-details">
                    <div class="detail-row">
                        <span>Daily Income</span>
                        <span class="value">ETB 448</span>
                    </div>
                    <div class="detail-row">
                        <span>Total Return</span>
                        <span class="value">ETB 13,440</span>
                    </div>
                    <div class="detail-row">
                        <span>Duration</span>
                        <span class="value">30 Days</span>
                    </div>
                    <div class="detail-row">
                        <span>ROI</span>
                        <span class="value">140%</span>
                    </div>
                </div>
                <button class="btn-invest">Invest Now</button>
                <div class="plan-glow"></div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="about">
        <div class="about-container">
            <div class="about-text">
                <div class="section-header">
                    <h2>We Are Building Your Financial Future</h2>
                    <p>Empowering individuals with cutting-edge fintech solutions</p>
                </div>

                <div class="about-content">
                    <p>ApexFlow is committed to revolutionizing the digital finance industry. With years of expertise in blockchain technology, investment management, and secure transactions, we've built a platform that puts your financial growth first.</p>

                    <div class="about-features">
                        <div class="about-feature">
                            <div class="feature-badge">
                                <i class="fas fa-lock"></i>
                            </div>
                            <div class="feature-text">
                                <h4>Military-Grade Security</h4>
                                <p>Your assets are protected with the latest encryption technology</p>
                            </div>
                        </div>

                        <div class="about-feature">
                            <div class="feature-badge">
                                <i class="fas fa-chart-pie"></i>
                            </div>
                            <div class="feature-text">
                                <h4>Smart Investment Strategies</h4>
                                <p>AI-powered algorithms optimize your investment returns</p>
                            </div>
                        </div>

                        <div class="about-feature">
                            <div class="feature-badge">
                                <i class="fas fa-globe"></i>
                            </div>
                            <div class="feature-text">
                                <h4>Global Reach</h4>
                                <p>Access opportunities from investors worldwide</p>
                            </div>
                        </div>

                        <div class="about-feature">
                            <div class="feature-badge">
                                <i class="fas fa-certificate"></i>
                            </div>
                            <div class="feature-text">
                                <h4>Fully Regulated</h4>
                                <p>Compliance with international financial standards</p>
                            </div>
                        </div>
                    </div>

                    <div class="about-stats">
                        <div class="about-stat">
                            <h3><span class="counter" data-target="15">0</span>+</h3>
                            <p>Years Experience</p>
                        </div>
                        <div class="about-stat">
                            <h3><span class="counter" data-target="100">0</span>K+</h3>
                            <p>Happy Customers</p>
                        </div>
                        <div class="about-stat">
                            <h3>$<span class="counter" data-target="5">0</span>B+</h3>
                            <p>Assets Under Management</p>
                        </div>
                    </div>
                </div>
            </div>

            <div class="about-visual">
                <div class="security-shield">
                    <svg viewBox="0 0 200 200" class="shield-svg">
                        <path d="M100,20 L160,50 L160,110 C160,160 100,185 100,185 C100,185 40,160 40,110 L40,50 Z" 
                              fill="none" stroke="#00ff88" stroke-width="2"/>
                        <circle cx="100" cy="100" r="20" fill="#00ff88" opacity="0.3"/>
                        <circle cx="100" cy="100" r="30" fill="none" stroke="#00ff88" stroke-width="1" opacity="0.5"/>
                    </svg>
                    <div class="shield-glow"></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Mobile App Section -->
    <section id="mobile" class="mobile-app">
        <div class="section-header">
            <h2>ApexFlow Mobile App</h2>
            <p>Take your investments everywhere</p>
        </div>

        <div class="mobile-showcase">
            <div class="phone-mockup left">
                <div class="phone-screen">
                    <div class="phone-content">
                        <div class="app-header">
                            <h1>ApexFlow</h1>
                            <p>Dashboard</p>
                        </div>
                        <div class="app-balance">
                            <p>Balance</p>
                            <h2>$45,230</h2>
                        </div>
                        <div class="app-buttons">
                            <button class="app-btn">Deposit</button>
                            <button class="app-btn">Withdraw</button>
                        </div>
                        <div class="app-chart">
                            <svg viewBox="0 0 100 50">
                                <polyline points="10,35 25,25 40,30 55,15 70,25 85,10 100,20" 
                                          fill="none" stroke="#00ff88" stroke-width="1.5"/>
                            </svg>
                        </div>
                    </div>
                </div>
            </div>

            <div class="app-features-list">
                <div class="app-feature">
                    <div class="app-feature-icon">
                        <i class="fas fa-chart-line"></i>
                    </div>
                    <div class="app-feature-text">
                        <h3>Real-Time Analytics</h3>
                        <p>Monitor your portfolio instantly</p>
                    </div>
                </div>

                <div class="app-feature">
                    <div class="app-feature-icon">
                        <i class="fas fa-bell"></i>
                    </div>
                    <div class="app-feature-text">
                        <h3>Smart Notifications</h3>
                        <p>Never miss important updates</p>
                    </div>
                </div>

                <div class="app-feature">
                    <div class="app-feature-icon">
                        <i class="fas fa-fingerprint"></i>
                    </div>
                    <div class="app-feature-text">
                        <h3>Biometric Security</h3>
                        <p>Fast and secure authentication</p>
                    </div>
                </div>

                <div class="app-feature">
                    <div class="app-feature-icon">
                        <i class="fas fa-wallet"></i>
                    </div>
                    <div class="app-feature-text">
                        <h3>Multi-Wallet Support</h3>
                        <p>Manage all your assets in one place</p>
                    </div>
                </div>
            </div>

            <div class="phone-mockup right">
                <div class="phone-screen">
                    <div class="phone-content">
                        <div class="app-header">
                            <h1>Wallet</h1>
                            <p>Manage Assets</p>
                        </div>
                        <div class="wallet-list">
                            <div class="wallet-item">
                                <span>Bitcoin</span>
                                <strong>0.85 BTC</strong>
                            </div>
                            <div class="wallet-item">
                                <span>Ethereum</span>
                                <strong>2.45 ETH</strong>
                            </div>
                            <div class="wallet-item">
                                <span>USDT</span>
                                <strong>4,640 USDT</strong>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Team Section -->
    <section id="team" class="team">
        <div class="section-header">
            <h2>Leadership Team</h2>
            <p>Meet the experts behind ApexFlow</p>
        </div>

        <div class="team-grid">
            <div class="team-card">
                <div class="team-image">
                    <div class="avatar" style="background: linear-gradient(135deg, #00ff88, #0088ff);"></div>
                </div>
                <h3>John Maxwell</h3>
                <p class="role">CEO & Founder</p>
                <p class="bio">15+ years in fintech and blockchain innovation</p>
                <div class="team-socials">
                    <a href="#"><i class="fab fa-twitter"></i></a>
                    <a href="#"><i class="fab fa-linkedin"></i></a>
                </div>
            </div>

            <div class="team-card">
                <div class="team-image">
                    <div class="avatar" style="background: linear-gradient(135deg, #ff0088, #00ff88);"></div>
                </div>
                <h3>Sarah Chen</h3>
                <p class="role">CTO</p>
                <p class="bio">Expert in blockchain security and architecture</p>
                <div class="team-socials">
                    <a href="#"><i class="fab fa-twitter"></i></a>
                    <a href="#"><i class="fab fa-linkedin"></i></a>
                </div>
            </div>

            <div class="team-card">
                <div class="team-image">
                    <div class="avatar" style="background: linear-gradient(135deg, #0088ff, #ff0088);"></div>
                </div>
                <h3>Michael Ross</h3>
                <p class="role">CFO</p>
                <p class="bio">Investment strategist with proven track record</p>
                <div class="team-socials">
                    <a href="#"><i class="fab fa-twitter"></i></a>
                    <a href="#"><i class="fab fa-linkedin"></i></a>
                </div>
            </div>

            <div class="team-card">
                <div class="team-image">
                    <div class="avatar" style="background: linear-gradient(135deg, #ff8800, #00ffff);"></div>
                </div>
                <h3>Emma Watson</h3>
                <p class="role">Head of Customer Success</p>
                <p class="bio">Dedicated to customer satisfaction and growth</p>
                <div class="team-socials">
                    <a href="#"><i class="fab fa-twitter"></i></a>
                    <a href="#"><i class="fab fa-linkedin"></i></a>
                </div>
            </div>
        </div>
    </section>

    <!-- FAQ Section -->
    <section id="faq" class="faq">
        <div class="section-header">
            <h2>Frequently Asked Questions</h2>
            <p>Find answers to common questions</p>
        </div>

        <div class="faq-container">
            <div class="faq-item">
                <div class="faq-question">
                    <h3>How secure is ApexFlow?</h3>
                    <i class="fas fa-chevron-down"></i>
                </div>
                <div class="faq-answer">
                    <p>ApexFlow uses military-grade encryption (AES-256) and multi-signature wallets to ensure maximum security. All funds are stored in cold storage and regularly audited by third-party security firms.</p>
                </div>
            </div>

            <div class="faq-item">
                <div class="faq-question">
                    <h3>What is the minimum investment 
