# Nana-demo-sales-page
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Become a DevOps Engineer in 6 Months</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f9f9f9;
        }

        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 0 20px;
        }

        .hero {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-align: center;
            padding: 60px 0;
        }

        .preheader {
            font-size: 14px;
            font-weight: 500;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 20px;
            opacity: 0.9;
        }

        .header h1 {
            font-size: 42px;
            font-weight: bold;
            margin-bottom: 20px;
            line-height: 1.2;
        }

        .subheader {
            font-size: 22px;
            margin-bottom: 30px;
            opacity: 0.95;
        }

        .video-placeholder {
            position: relative;
            background: #000;
            border-radius: 10px;
            width: 400px;
            height: 225px;
            margin: 30px auto;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: transform 0.3s ease;
        }

        .video-placeholder:hover {
            transform: scale(1.05);
        }

        .play-button {
            width: 70px;
            height: 70px;
            background: rgba(255, 255, 255, 0.9);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            color: #333;
        }

        .cta-button {
            background: #ff4757;
            color: white;
            font-size: 20px;
            font-weight: bold;
            padding: 18px 40px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-top: 30px;
            transition: all 0.3s ease;
        }

        .cta-button:hover {
            background: #ff3742;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(255, 71, 87, 0.4);
        }

        .section {
            background: white;
            margin: 40px 0;
            padding: 50px 0;
        }

        .section-header {
            font-size: 32px;
            font-weight: bold;
            text-align: center;
            margin-bottom: 30px;
            color: #2c3e50;
        }

        .content p {
            font-size: 18px;
            margin-bottom: 20px;
            line-height: 1.7;
        }

        .highlight {
            background: #fff3cd;
            padding: 20px;
            border-left: 4px solid #ffc107;
            margin: 25px 0;
        }

        .testimonial {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 8px;
            margin: 25px 0;
            font-style: italic;
        }

        .testimonial-author {
            font-weight: bold;
            margin-top: 10px;
            font-style: normal;
        }

        .bullet-list {
            list-style: none;
            margin: 25px 0;
        }

        .bullet-list li {
            padding: 15px 0;
            border-bottom: 1px solid #eee;
            font-size: 18px;
        }

        .bullet-list li:before {
            content: "✓";
            color: #28a745;
            font-weight: bold;
            margin-right: 10px;
        }

        .pricing-box {
            background: #f8f9fa;
            border: 2px solid #28a745;
            border-radius: 10px;
            padding: 30px;
            text-align: center;
            margin: 30px 0;
        }

        .price {
            font-size: 48px;
            font-weight: bold;
            color: #28a745;
        }

        .price-note {
            font-size: 16px;
            margin-top: 10px;
            color: #666;
        }

        .guarantee {
            background: #d4edda;
            border: 1px solid #c3e6cb;
            padding: 20px;
            border-radius: 8px;
            text-align: center;
            margin: 25px 0;
        }

        .urgency-box {
            background: #f8d7da;
            border: 1px solid #f5c6cb;
            padding: 20px;
            border-radius: 8px;
            margin: 25px 0;
        }

        .faq-item {
            margin: 30px 0;
            padding: 20px;
            background: #f8f9fa;
            border-radius: 8px;
        }

        .faq-question {
            font-weight: bold;
            font-size: 20px;
            margin-bottom: 10px;
            color: #2c3e50;
        }

        .faq-answer {
            font-size: 18px;
            line-height: 1.6;
        }

        .emphasis {
            background: #fff3cd;
            padding: 2px 6px;
            border-radius: 3px;
            font-weight: bold;
        }

        @media (max-width: 768px) {
            .header h1 {
                font-size: 32px;
            }
            
            .video-placeholder {
                width: 300px;
                height: 169px;
            }
            
            .container {
                padding: 0 15px;
            }
        }
    </style>
</head>
<body>

    <!-- HERO SECTION -->
    <div class="hero">
        <div class="container">
            <div class="preheader">
                For DevOps Engineers • Software Developers • Cloud Engineers • Systems Admins
            </div>
            
            <div class="header">
                <h1>Land a $130K DevOps Role in 6 Months<br>Without Wasting Years on Fragmented Courses</h1>
            </div>
            
            <div class="subheader">
                Build production-grade skills through 24+ real-world projects... even if you've never touched Kubernetes or AWS before
            </div>
            
            <div class="video-placeholder">
                <div class="play-button">▶</div>
            </div>
            
            <button class="cta-button">Start Your DevOps Journey Today</button>
        </div>
    </div>

    <!-- PROBLEM IDENTIFICATION -->
    <div class="section">
        <div class="container">
            <h2 class="section-header">You're Stuck in DevOps Purgatory... And It's Killing Your Career</h2>
            
            <div class="content">
                <p>You watch your peers land those coveted $130K+ DevOps roles...</p>
                
                <p>While you're still copying and pasting Jenkins configs from Stack Overflow.</p>
                
                <p>You've tried the YouTube tutorials. Bought the Udemy courses. Maybe even attempted those brutal 12-week bootcamps that cost more than a luxury car.</p>
                
                <p>But here's what nobody tells you...</p>
                
                <p><strong>Every single one of those approaches is designed to fail.</strong></p>
                
                <div class="highlight">
                    <p>YouTube gives you random fragments. Udemy teaches outdated tools in sandbox environments. And those $15,000 bootcamps? They're cramming 6 months of learning into 12 weeks, leaving you with surface-level knowledge that crumbles the moment you face a real production environment.</p>
                </div>
                
                <p>Meanwhile, the clock keeps ticking...</p>
                
                <p>AI is reshaping the industry. Companies are demanding more complex skill combinations. And every day you delay is another day closer to being left behind in a role that barely pays the bills.</p>
                
                <p>But what if there was a different way?</p>
                
                <p>What if you could build <em>real</em> DevOps expertise... the kind that makes hiring managers fight over you... without the overwhelm, the confusion, or the astronomical price tags?</p>
            </div>
        </div>
    </div>

    <!-- ORIGIN STORY -->
    <div class="section">
        <div class="container">
            <h2 class="section-header">How I Went From Watching Engineers Struggle... To Creating the DevOps Roadmap Everyone's Been Begging For</h2>
            
            <div class="content">
                <p>My name is Nana, and I've spent years watching brilliant engineers hit the same invisible wall.</p>
                
                <p>They'd come to me frustrated. Burned out. Sometimes close to giving up on DevOps entirely.</p>
                
                <p>"I've taken 47 courses," one software developer told me. "But when I try to build a CI/CD pipeline from scratch, I freeze up. I don't know how the pieces fit together."</p>
                
                <p>Another systems admin said: "I can follow tutorials, but the moment something breaks in production, I'm lost. I feel like a fraud."</p>
                
                <p>That's when it hit me...</p>
                
                <p>The entire DevOps education industry is built backwards.</p>
                
                <div class="highlight">
                    <p>Instead of teaching you to think like a DevOps engineer... they teach you to memorize commands like a robot.</p>
                </div>
                
                <p>Traditional courses focus on individual tools. They'll spend 40 hours on Docker, then jump to Kubernetes, then AWS... but they never show you how these tools work together in the real world.</p>
                
                <p>It's like teaching someone to be a chef by showing them how to use a knife, then a pan, then a stove... but never explaining how to actually cook a meal.</p>
                
                <p>So I created something different...</p>
                
                <p>A complete DevOps learning system built around <strong>end-to-end processes</strong> instead of isolated tools.</p>
                
                <p>Where every project builds on the last. Where you don't just learn Terraform... you learn how to use Terraform to provision AWS infrastructure that connects seamlessly to your Jenkins pipeline, your Kubernetes cluster, and your monitoring stack.</p>
                
                <p>Where theory meets practice in production-grade environments.</p>
            </div>
        </div>
    </div>

    <!-- SOLUTION REVELATION -->
    <div class="section">
        <div class="container">
            <h2 class="section-header">The Progressive Learning System That Builds DevOps Masters... Not Tool Collectors</h2>
            
            <div class="content">
                <p>Here's what makes this different from every other DevOps program...</p>
                
                <p>Instead of random courses that leave you confused, you follow a <strong>carefully orchestrated 6-month journey</strong> where each skill builds on the previous one.</p>
                
                <p>Week 1, you master Linux fundamentals. Not because it's "good to know," but because you'll need those exact commands in Week 8 when you're troubleshooting Kubernetes pods.</p>
                
                <p>Week 4, you build your first Jenkins pipeline. But we don't stop there... by Week 12, that same pipeline is automatically deploying to EKS, sending alerts to Slack, and scaling based on real traffic.</p>
                
                <div class="highlight">
                    <p>Every single project connects to create one massive, production-ready DevOps ecosystem. By the end, you don't just have 24 projects... you have 24 interconnected pieces of a system that would impress any senior engineer.</p>
                </div>
                
                <p>But here's the real genius...</p>
                
                <p>We use <strong>progressive complexity</strong>. Your first Jenkins build might deploy a simple web app. Your tenth build orchestrates microservices across multiple environments with rollback capabilities.</p>
                
                <p>Same tools. Deeper understanding. Real-world complexity.</p>
                
                <ul class="bullet-list">
                    <li><strong>Module-by-Module Mastery:</strong> 16 carefully sequenced modules that build your expertise layer by layer, so you never feel lost or overwhelmed</li>
                    <li><strong>Production-Grade Projects:</strong> Every exercise uses real AWS environments, not sanitized sandboxes, so you experience the complexity and problem-solving of actual DevOps work</li>
                    <li><strong>Deep Concept Understanding:</strong> Learn the "why" behind every tool and process, so you can adapt to any company's tech stack instead of being locked into specific configurations</li>
                    <li><strong>Portfolio-Ready Deliverables:</strong> Walk away with 24+ projects you can showcase to employers, each demonstrating a different aspect of DevOps expertise</li>
                    <li><strong>Flexible Pacing for Working Professionals:</strong> Self-paced with 15 hours/week recommended, so you can maintain your current job while building your future</li>
                </ul>
                
                <div class="testimonial">
                    "I went from copy-pasting code to designing entire CI/CD architectures. The way Nana structures the learning... it just clicks. Now I'm leading DevOps initiatives at my company and they're talking about promoting me to senior level." - Sarah Chen, DevOps Engineer
                </div>
            </div>
        </div>
    </div>

    <!-- PRODUCT INTRODUCTION -->
    <div class="section">
        <div class="container">
            <h2 class="section-header">Introducing TechWorld with Nana DevOps Bootcamp: Your Complete DevOps Career Accelerator</h2>
            
            <div class="content">
                <p>This isn't just another course...</p>
                
                <p>It's the most comprehensive, practical DevOps training program ever created for working professionals who refuse to settle for surface-level knowledge.</p>
                
                <p>Every feature was designed to solve a specific problem you've faced:</p>
                
                <div class="highlight">
                    <p><strong>Tired of fragmented learning?</strong> Our 16-module roadmap takes you from Linux basics to advanced monitoring in perfect sequence.</p>
                    
                    <p><strong>Frustrated by theoretical courses?</strong> Every lesson includes hands-on projects in real AWS environments.</p>
                    
                    <p><strong>Overwhelmed by the pace of bootcamps?</strong> Learn at your own speed with lifetime access to materials and community.</p>
                    
                    <p><strong>Worried about getting stuck?</strong> 24/7 live support from experienced engineers across multiple time zones.</p>
                </div>
                
                <p>While other programs teach you to use tools, we teach you to <em>think</em> like a DevOps engineer.</p>
                
                <p>While they give you certificates, we give you <strong>verifiable skills</strong> that show up in your GitHub portfolio and interview performance.</p>
                
                <p>While they abandon you after graduation, we welcome you into a lifelong community of practitioners who continue to support each other's growth.</p>
                
                <ul class="bullet-list">
                    <li><strong>16 Production-Focused Modules:</strong> From Linux mastery to Kubernetes orchestration, each module prepares you for real DevOps challenges, not just exam questions</li>
                    <li><strong>24+ Portfolio Projects:</strong> Build CI/CD pipelines that impress interviewers, automate infrastructure that scales, and monitor systems that never go down</li>
                    <li><strong>Certified DevOps Practitioner Badge:</strong> Earn a verifiable credential that hiring managers recognize and respect, backed by demonstrated practical skills</li>
                    <li><strong>Lifetime Community Access:</strong> Join a network of ambitious professionals who share job opportunities, solve problems together, and celebrate career wins</li>
                    <li><strong>24/7 Expert Support:</strong> Never get stuck on technical issues again with round-the-clock access to experienced DevOps practitioners</li>
                </ul>
            </div>
        </div>
    </div>

    <!-- OFFER STRUCTURE -->
    <div class="section">
        <div class="container">
            <h2 class="section-header">Everything You Need to Become a DevOps Engineer... For Less Than One Month's Salary Increase</h2>
            
            <div class="content">
                <p>Here's everything included in your TechWorld with Nana DevOps Bootcamp:</p>
                
                <ul class="bullet-list">
                    <li><strong>Complete 16-Module Curriculum:</strong> Linux, Git, Build Tools, Jenkins, Docker, Kubernetes, AWS, Terraform, Python, Ansible, Monitoring - everything you need to excel in any DevOps role</li>
                    <li><strong>24+ Real-World Projects:</strong> Build production-grade CI/CD pipelines, automate EC2 provisioning, deploy to EKS, and create comprehensive monitoring solutions</li>
                    <li><strong>Certified DevOps Practitioner Badge:</strong> Verifiable credential through Credly that proves your skills to employers and appears on your LinkedIn profile</li>
                    <li><strong>Complete Study Guide & Handouts:</strong> Downloadable resources for every module so you can review key concepts anytime, anywhere</li>
                    <li><strong>24/7 Live Support System:</strong> Direct access to experienced DevOps engineers across multiple time zones - no more getting stuck on technical issues</li>
                    <li><strong>Exclusive Discord Community:</strong> Network with ambitious professionals, share opportunities, get career advice, and build lasting connections</li>
                    <li><strong>Weekly Mentorship Emails:</strong> Personal guidance on job searching, resume optimization, LinkedIn strategy, and career advancement</li>
                    <li><strong>2-Year Platform Access:</strong> Revisit any content, refresh your knowledge, and stay current with updates - perfect for on-the-job reference</li>
                    <li><strong>Alumni Network Access:</strong> Join successful graduates who've landed roles at top companies and continue supporting each other's growth</li>
                </ul>
                
                <div class="pricing-box">
                    <div class="price">$1,795</div>
                    <div class="price-note">One-time investment • Save $100 vs installments</div>
                    <p style="margin-top: 15px;"><strong>Or 5 payments of $379</strong> (total $1,895)</p>
                </div>
                
                <div class="guarantee">
                    <h3 style="margin-bottom: 15px;">🛡️ 30-Day Money-Back Guarantee</h3>
                    <p>Try the entire program risk-free. If you're not completely satisfied with the quality, depth, and practical value within 30 days, get every penny back. No questions asked.</p>
                </div>
                
                <div class="urgency-box">
                    <p><strong>⚡ Limited Enrollment Window:</strong> We cap each cohort at 500 students to maintain quality support and community engagement. Once this window closes, the next opportunity won't be available for 3 months.</p>
                </div>
                
                <div style="text-align: center; margin: 40px 0;">
                    <button class="cta-button">Secure Your Spot Now - $1,795</button>
                </div>
            </div>
        </div>
    </div>

    <!-- FAQ SECTION -->
    <div class="section">
        <div class="container">
            <h2 class="section-header">Your Questions Answered... So You Can Start Building Your DevOps Career Today</h2>
            
            <div class="faq-item">
                <div class="faq-question">Q: "Is this worth it compared to free YouTube tutorials?"</div>
                <div class="faq-answer">Free tutorials teach you random fragments. This bootcamp gives you a complete, structured roadmap that builds your expertise systematically. While YouTube might teach you Docker commands, we show you how to integrate Docker into complete CI/CD pipelines that deploy to production Kubernetes clusters. The difference? You'll be job-ready in 6 months instead of still confused after 2 years of scattered learning.</div>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "What if I don't have time to commit 15 hours per week?"</div>
                <div class="faq-answer">You have 2 years of access, so you can go slower if needed. Many students finish in 4-8 months working just 8-10 hours weekly. The self-paced format means you learn around your life, not the other way around. Plus, every hour you invest saves you years of trial-and-error learning and potentially adds $30K+ to your salary.</div>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "How do I know this will actually help me get hired?"</div>
                <div class="faq-answer">Your portfolio of 24+ production-grade projects speaks louder than any certificate. When you can show employers a complete CI/CD pipeline you built from scratch, demonstrate automated infrastructure provisioning, and explain monitoring systems you've implemented, you're not just another candidate - you're the candidate they've been searching for. Our graduates consistently land roles because they have provable skills, not just theoretical knowledge.</div>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "What if the AWS costs get out of control?"</div>
                <div class="faq-answer">We provide specific guidance on managing AWS expenses, including exactly when to stop servers to minimize costs. Most students spend less than $50 total on AWS during the entire bootcamp. Compare that to other programs that use sanitized sandbox environments - you get real-world experience at a fraction of the cost of inferior training.</div>
            </div>
            
            <div class="faq-item">
                <div class="faq-question">Q: "How is this different from $15,000 bootcamps?"</div>
                <div class="faq-answer">Those expensive programs rush you through content in 12 weeks, focus on interview preparation instead of deep skills, and often use income share agreements that cost you far more long-term. We give you 6 months to truly master each concept, focus on production-grade skills that make you valuable from day one, and cost 90% less. You get better training, deeper understanding, and keep more of your salary increase.</div>
            </div>
            
            <div style="text-align: center; margin: 50px 0;">
                <button class="cta-button">Join TechWorld DevOps Bootcamp Today</button>
                <p style="margin-top: 20px; font-size: 18px; color: #666;">Your $130K DevOps career is 6 months away...</p>
            </div>
        </div>
    </div>

</body>
</html>
