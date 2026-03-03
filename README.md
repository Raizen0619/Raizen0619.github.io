<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Raizen0619 | Портфолио</title>
    <!-- Font Awesome icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: #333;
            line-height: 1.6;
            min-height: 100vh;
            padding: 20px;
        }

        /* Glassmorphism card effect */
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .profile-card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 30px;
            padding: 40px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            animation: slideUp 0.8s ease-out;
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(50px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Header section */
        .header {
            display: flex;
            align-items: center;
            gap: 30px;
            flex-wrap: wrap;
            margin-bottom: 40px;
            padding-bottom: 30px;
            border-bottom: 2px solid #f0f0f0;
        }

        .avatar {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            background: linear-gradient(135deg, #667eea, #764ba2);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 60px;
            color: white;
            font-weight: bold;
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4); }
            50% { box-shadow: 0 20px 40px rgba(102, 126, 234, 0.6); }
            100% { box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4); }
        }

        .title h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .title p {
            font-size: 1.2rem;
            color: #666;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .badge {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            padding: 5px 15px;
            border-radius: 50px;
            font-size: 0.9rem;
            display: inline-block;
        }

        /* Stats section */
        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }

        .stat-item {
            background: white;
            padding: 25px;
            border-radius: 20px;
            text-align: center;
            box-shadow: 0 5px 20px rgba(0,0,0,0.05);
            transition: all 0.3s ease;
            border: 1px solid rgba(102, 126, 234, 0.1);
        }

        .stat-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.2);
            border-color: #667eea;
        }

        .stat-icon {
            font-size: 2.5rem;
            color: #667eea;
            margin-bottom: 15px;
        }

        .stat-number {
            font-size: 2rem;
            font-weight: bold;
            color: #333;
            margin-bottom: 5px;
        }

        .stat-label {
            color: #666;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        /* Skills section */
        .skills {
            margin-bottom: 40px;
        }

        .section-title {
            font-size: 1.8rem;
            margin-bottom: 30px;
            position: relative;
            display: inline-block;
        }

        .section-title:after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 0;
            width: 60px;
            height: 4px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            border-radius: 2px;
        }

        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
            gap: 15px;
        }

        .skill-tag {
            background: linear-gradient(135deg, #667eea10, #764ba210);
            color: #667eea;
            padding: 12px 20px;
            border-radius: 50px;
            text-align: center;
            font-weight: 600;
            transition: all 0.3s ease;
            border: 1px solid rgba(102, 126, 234, 0.2);
        }

        .skill-tag:hover {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            transform: scale(1.05);
            box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
        }

        /* Projects section */
        .projects {
            margin-bottom: 40px;
        }

        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }

        .project-card {
            background: white;
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.05);
            transition: all 0.3s ease;
            border: 1px solid rgba(102, 126, 234, 0.1);
        }

        .project-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(102, 126, 234, 0.15);
            border-color: #667eea;
        }

        .project-icon {
            font-size: 2rem;
            color: #667eea;
            margin-bottom: 15px;
        }

        .project-title {
            font-size: 1.3rem;
            margin-bottom: 10px;
            color: #333;
        }

        .project-desc {
            color: #666;
            margin-bottom: 15px;
            font-size: 0.95rem;
        }

        .project-tech {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            margin-bottom: 15px;
        }

        .tech-badge {
            background: #f0f0f0;
            padding: 4px 12px;
            border-radius: 50px;
            font-size: 0.8rem;
            color: #666;
        }

        .project-link {
            color: #667eea;
            text-decoration: none;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .project-link:hover {
            gap: 10px;
            color: #764ba2;
        }

        /* Contact section */
        .contact {
            text-align: center;
            padding: 40px 0 20px;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
            margin-bottom: 30px;
        }

        .social-link {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: linear-gradient(135deg, #667eea10, #764ba210);
            display: flex;
            align-items: center;
            justify-content: center;
            color: #667eea;
            font-size: 1.5rem;
            transition: all 0.3s ease;
            border: 1px solid rgba(102, 126, 234, 0.2);
        }

        .social-link:hover {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            transform: translateY(-5px) rotate(360deg);
            box-shadow: 0 10px 20px rgba(102, 126, 234, 0.3);
        }

        .github-activity {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            padding: 20px;
            border-radius: 15px;
            display: inline-block;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .profile-card {
                padding: 20px;
            }
            
            .header {
                justify-content: center;
                text-align: center;
            }
            
            .title h1 {
                font-size: 2rem;
            }
            
            .section-title:after {
                left: 50%;
                transform: translateX(-50%);
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="profile-card">
            <!-- Header -->
            <div class="header">
                <div class="avatar">
                    R
                </div>
                <div class="title">
                    <h1>Raizen0619</h1>
                    <p>
                        <i class="fas fa-code"></i> Full Stack Developer
                        <span class="badge">Open to work</span>
                    </p>
                    <p style="font-size: 1rem; margin-top: 10px;">
                        <i class="fas fa-map-marker-alt"></i> Mongolia
                    </p>
                </div>
            </div>

            <!-- Stats -->
            <div class="stats">
                <div class="stat-item">
                    <div class="stat-icon"><i class="fas fa-code-branch"></i></div>
                    <div class="stat-number">15+</div>
                    <div class="stat-label">Projects</div>
                </div>
                <div class="stat-item">
                    <div class="stat-icon"><i class="fas fa-star"></i></div>
                    <div class="stat-number">50+</div>
                    <div class="stat-label">GitHub Stars</div>
                </div>
                <div class="stat-item">
                    <div class="stat-icon"><i class="fas fa-users"></i></div>
                    <div class="stat-number">10+</div>
                    <div class="stat-label">Contributions</div>
                </div>
                <div class="stat-item">
                    <div class="stat-icon"><i class="fas fa-clock"></i></div>
                    <div class="stat-number">3+</div>
                    <div class="stat-label">Years</div>
                </div>
            </div>

            <!-- About -->
            <div class="skills">
                <h2 class="section-title">Миний тухай</h2>
                <p style="font-size: 1.1rem; color: #444; margin-bottom: 30px;">
                    Сайн уу, би Raizen0619. 3+ жилийн туршлагатай Full Stack хөгжүүлэгч. 
                    Вэб аппликейшн хөгжүүлэх, шинэ технологи судлах дуртай. 
                    Одоогоор ee1010098-ship-it төсөл дээр ажиллаж байна.
                </p>
            </div>

            <!-- Skills -->
            <div class="skills">
                <h2 class="section-title">Ур чадвар</h2>
                <div class="skills-grid">
                    <div class="skill-tag"><i class="fab fa-js"></i> JavaScript</div>
                    <div class="skill-tag"><i class="fab fa-python"></i> Python</div>
                    <div class="skill-tag"><i class="fab fa-react"></i> React</div>
                    <div class="skill-tag"><i class="fab fa-node"></i> Node.js</div>
                    <div class="skill-tag"><i class="fas fa-database"></i> MongoDB</div>
                    <div class="skill-tag"><i class="fas fa-database"></i> PostgreSQL</div>
                    <div class="skill-tag"><i class="fab fa-git-alt"></i> Git</div>
                    <div class="skill-tag"><i class="fab fa-docker"></i> Docker</div>
                    <div class="skill-tag"><i class="fas fa-cloud"></i> AWS</div>
                    <div class="skill-tag"><i class="fab fa-figma"></i> Figma</div>
                </div>
            </div>

            <!-- Projects -->
            <div class="projects">
                <h2 class="section-title">Онцлох төслүүд</h2>
                <div class="projects-grid">
                    <div class="project-card">
                        <div class="project-icon"><i class="fas fa-rocket"></i></div>
                        <h3 class="project-title">ee1010098-ship-it</h3>
                        <p class="project-desc">
                            GitHub-ийн бүх үйлдлийг Slack-т мэдээлдэг интеграцийн төсөл. 
                            Монголын анхны ийм төрлийн шийдэл.
                        </p>
                        <div class="project-tech">
                            <span class="tech-badge">Node.js</span>
                            <span class="tech-badge">Express</span>
                            <span class="tech-badge">Slack API</span>
                        </div>
                        <a href="#" class="project-link">
                            Дэлгэрэнгүй <i class="fas fa-arrow-right"></i>
                        </a>
                    </div>

                    <div class="project-card">
                        <div class="project-icon"><i class="fas fa-mobile-alt"></i></div>
                        <h3 class="project-title">management</h3>
                        <p class="project-desc">
                            Төслийн удирдлагын систем. Багийн ажлыг хялбарчлах, 
                            даалгавар хуваарилах платформ.
                        </p>
                        <div class="project-tech">
                            <span class="tech-badge">React</span>
                            <span class="tech-badge">MongoDB</span>
                            <span class="tech-badge">JWT</span>
                        </div>
                        <a href="#" class="project-link">
                            Дэлгэрэнгүй <i class="fas fa-arrow-right"></i>
                        </a>
                    </div>

                    <div class="project-card">
                        <div class="project-icon"><i class="fas fa-robot"></i></div>
                        <h3 class="project-title">GitHub Slack Bot</h3>
                        <p class="project-desc">
                            GitHub-ийн вебхук ашиглан Slack-т бодит цагийн 
                            мэдэгдэл ирүүлэх бот.
                        </p>
                        <div class="project-tech">
                            <span class="tech-badge">Python</span>
                            <span class="tech-badge">Flask</span>
                            <span class="tech-badge">Webhooks</span>
                        </div>
                        <a href="#" class="project-link">
                            Дэлгэрэнгүй <i class="fas fa-arrow-right"></i>
                        </a>
                    </div>
                </div>
            </div>

            <!-- Contact & Social -->
            <div class="contact">
                <h2 class="section-title">Холбогдох</h2>
                <div class="social-links">
                    <a href="https://github.com/Raizen0619" class="social-link" target="_blank">
                        <i class="fab fa-github"></i>
                    </a>
                    <a href="#" class="social-link" target="_blank">
                        <i class="fab fa-linkedin-in"></i>
                    </a>
                    <a href="#" class="social-link" target="_blank">
                        <i class="fab fa-twitter"></i>
                    </a>
                    <a href="#" class="social-link" target="_blank">
                        <i class="fab fa-discord"></i>
                    </a>
                    <a href="#" class="social-link" target="_blank">
                        <i class="fas fa-envelope"></i>
                    </a>
                </div>
                
                <div class="github-activity">
                    <i class="fab fa-github"></i> GitHub: Raizen0619 · 
                    <span id="current-year"></span>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Auto-update year
        document.getElementById('current-year').textContent = new Date().getFullYear();

        // Smooth scroll for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Add animation on scroll
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = 1;
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        });

        document.querySelectorAll('.project-card, .stat-item, .skill-tag').forEach(el => {
            el.style.opacity = 0;
            el.style.transform = 'translateY(20px)';
            el.style.transition = 'all 0.6s ease';
            observer.observe(el);
        });
    </script>
</body>
</html>
