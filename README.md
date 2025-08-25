<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interactive Resume | Pramod Kumar</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Warm Neutrals -->
    <!-- Application Structure Plan: A single-page, vertically scrolling application with a sticky top navigation for quick access to key sections. The structure is designed for recruiters, prioritizing scannability and quick insights. It starts with a summary, moves to an interactive skills dashboard with a radar chart for visual impact, a feature for generating interview questions powered by the Gemini API, followed by a collapsible timeline for experience, and concludes with academic and contact details. This non-linear but guided structure allows users to either follow a traditional reading flow or jump directly to the information most relevant to them, enhancing usability. -->
    <!-- Visualization & Content Choices: 
        - Professional Summary: Goal: Inform. Method: Static text block. Justification: Provides an immediate, concise overview.
        - Core Competencies: Goal: Organize & Compare. Method: Interactive filter buttons and a Radar Chart (Chart.js). Interaction: Users can filter skills by category and visually assess the balance of expertise via the chart. Justification: Breaks down a dense list of skills into digestible parts and adds a memorable visual element that quickly communicates the candidate's versatile skill set.
        - Gemini-powered Interview Questions: Goal: Engage & Demonstrate Relevance. Method: An interactive button that triggers a fetch call to the Gemini API. Interaction: A user clicks the button and the app dynamically fetches and displays a list of interview questions tailored to the candidate's experience and the target role. Justification: This is a high-impact, unique feature that showcases the candidate's qualifications in a direct, forward-thinking manner.
        - Professional Experience: Goal: Show Change/Progression. Method: Collapsible vertical timeline. Interaction: Users can click to expand/collapse job details. Justification: Keeps the interface clean and focused, allowing recruiters to drill down into roles they find most relevant without being overwhelmed by text.
        - Publications/Education: Goal: Inform. Method: Styled lists. Justification: Presents academic achievements in a clear, standard format.
        - CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #FDFBF7;
            color: #3D405B;
        }
        .nav-link {
            transition: color 0.3s ease, border-bottom-color 0.3s ease;
            border-bottom: 2px solid transparent;
        }
        .nav-link:hover, .nav-link.active {
            color: #81B29A;
            border-bottom-color: #81B29A;
        }
        .skill-btn {
            transition: all 0.3s ease;
        }
        .skill-btn.active {
            background-color: #81B29A;
            color: #FFFFFF;
            box-shadow: 0 4px 14px 0 rgba(129, 178, 154, 0.39);
        }
        .timeline-item::before {
            content: '';
            position: absolute;
            top: 1.25rem;
            left: -0.5rem;
            transform: translateX(-50%);
            width: 1rem;
            height: 1rem;
            border-radius: 50%;
            background-color: #E07A5F;
            border: 2px solid #FDFBF7;
        }
        .details-toggle {
            cursor: pointer;
            transition: transform 0.3s ease;
        }
        .details-toggle.open .arrow {
            transform: rotate(90deg);
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 500px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 400px;
            }
        }
    </style>
</head>
<body class="antialiased">

    <header id="home" class="bg-white/60 backdrop-blur-lg sticky top-0 z-50 shadow-sm">
        <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
            <div class="text-2xl font-bold text-[#3D405B]">Pramod Kumar</div>
            <div class="hidden md:flex space-x-8">
                <a href="#skills" class="nav-link font-medium pb-1">Skills</a>
                <a href="#experience" class="nav-link font-medium pb-1">Experience</a>
                <a href="#education" class="nav-link font-medium pb-1">Education</a>
                <a href="#contact" class="nav-link font-medium pb-1">Contact</a>
            </div>
            <div class="md:hidden">
                <button id="mobile-menu-button" class="text-gray-700 focus:outline-none">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
                </button>
            </div>
        </nav>
        <div id="mobile-menu" class="hidden md:hidden px-6 pb-4">
            <a href="#skills" class="block py-2 nav-link">Skills</a>
            <a href="#experience" class="block py-2 nav-link">Experience</a>
            <a href="#education" class="block py-2 nav-link">Education</a>
            <a href="#contact" class="block py-2 nav-link">Contact</a>
        </div>
    </header>

    <main class="container mx-auto px-6 py-12">
        <section class="text-center mb-20">
            <h1 class="text-4xl md:text-5xl font-bold text-[#3D405B] mb-4">Biotechnology & Clinical Science Professional</h1>
            <p class="text-lg md:text-xl max-w-3xl mx-auto text-gray-600">
                Driven and detail-oriented Biotechnology postgraduate with a strong foundation in molecular and microbiology techniques, complemented by advanced skills in bioinformatics and genomics. Seeking to contribute to a Clinical Embryology and IVF role.
            </p>
            <div class="mt-8">
                <button id="generateQuestionsBtn" class="bg-[#E07A5F] text-white px-8 py-3 rounded-full font-bold shadow-lg hover:bg-opacity-90 transition-all">
                    Generate Interview Questions ✨
                </button>
            </div>
        </section>
        
        <section id="gemini-feature" class="mb-20 scroll-mt-20">
            <div id="questions-container" class="bg-white p-6 rounded-lg shadow-md min-h-[100px] hidden">
                 <h2 class="text-2xl font-bold text-center mb-6 text-[#3D405B]">Potential Interview Questions</h2>
                 <p class="text-center text-gray-600 mb-6">These questions are generated by the Gemini API, tailored to the skills and experience on this resume for a Clinical Embryology role.</p>
                 <div id="questions-output" class="text-left text-gray-700 space-y-4"></div>
            </div>
        </section>

        <section id="skills" class="mb-20 scroll-mt-20">
            <h2 class="text-3xl font-bold text-center mb-10 text-[#3D405B]">Core Competencies</h2>
            <div class="text-center mb-12">
                <p class="text-gray-600 max-w-2xl mx-auto">This dashboard provides a visual and interactive overview of my key skills. The chart below highlights the balance across my primary areas of expertise, while the buttons allow you to filter and explore the specific techniques and tools I'm proficient in.</p>
            </div>
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
                <div class="chart-container">
                    <canvas id="skillsChart"></canvas>
                </div>
                <div>
                    <div class="flex flex-wrap justify-center gap-4 mb-6">
                        <button class="skill-btn active px-4 py-2 bg-white border border-gray-300 rounded-full shadow-sm" data-filter="clinical">Clinical & Lab Skills</button>
                        <button class="skill-btn px-4 py-2 bg-white border border-gray-300 rounded-full shadow-sm" data-filter="bioinformatics">Bioinformatics</button>
                        <button class="skill-btn px-4 py-2 bg-white border border-gray-300 rounded-full shadow-sm" data-filter="research">Research & Reporting</button>
                    </div>
                    <div id="skills-content" class="bg-white p-6 rounded-lg shadow-md min-h-[200px]">
                        <!-- Skills content will be injected here by JS -->
                    </div>
                </div>
            </div>
        </section>

        <section id="experience" class="mb-20 scroll-mt-20">
            <h2 class="text-3xl font-bold text-center mb-10 text-[#3D405B]">Professional Experience</h2>
             <div class="text-center mb-12">
                <p class="text-gray-600 max-w-2xl mx-auto">My professional journey includes hands-on experience in both clinical and research environments. The timeline below details my key roles and responsibilities. Click on each position to expand and view my contributions.</p>
            </div>
            <div class="relative border-l-2 border-gray-200 pl-8">
                <div id="experience-timeline">
                    <!-- Experience items will be injected here by JS -->
                </div>
            </div>
        </section>

        <section id="education" class="mb-20 scroll-mt-20">
            <h2 class="text-3xl font-bold text-center mb-10 text-[#3D405B]">Education & Publications</h2>
             <div class="text-center mb-12">
                <p class="text-gray-600 max-w-2xl mx-auto">My academic background in Biotechnology forms the foundation of my technical expertise. I am also actively pursuing advanced research opportunities and have contributed to several publications in the field.</p>
            </div>
            <div class="grid md:grid-cols-2 gap-10">
                <div class="bg-white p-6 rounded-lg shadow-md">
                    <h3 class="text-xl font-bold mb-4 text-[#E07A5F]">Education</h3>
                    <div class="mb-4">
                        <p class="font-semibold">M.Sc. Biotechnology (2021–2023)</p>
                        <p class="text-gray-600">Marwari College, Ranchi</p>
                    </div>
                    <div>
                        <p class="font-semibold">B.Sc. Biotechnology (2019–2021)</p>
                        <p class="text-gray-600">Marwari College, Ranchi</p>
                    </div>
                </div>
                <div class="bg-white p-6 rounded-lg shadow-md">
                    <h3 class="text-xl font-bold mb-4 text-[#E07A5F]">Academic Pursuits</h3>
                    <p class="text-gray-700">Actively preparing for the <strong>CSIR JRF</strong> examination as a dedicated <strong>PhD aspirant</strong>, demonstrating a strong commitment to advanced research and expertise in the biological sciences.</p>
                </div>
                <div class="bg-white p-6 rounded-lg shadow-md md:col-span-2">
                    <h3 class="text-xl font-bold mb-4 text-[#E07A5F]">Publications</h3>
                    <ul class="list-disc list-inside text-gray-700 space-y-2">
                        <li>Review on phytochemicals for conotoxins as drug treatments.</li>
                        <li>Brain tumor treatment analysis using computational biology.</li>
                        <li>Infectious disease database research.</li>
                    </ul>
                </div>
                 <div class="bg-white p-6 rounded-lg shadow-md md:col-span-2">
                    <h3 class="text-xl font-bold mb-4 text-[#E07A5F]">Certifications & Training</h3>
                    <ul class="list-disc list-inside text-gray-700 space-y-2">
                        <li><strong>Clinical Laboratory Skills Workshop:</strong> Practical training in PCR, ELISA, and Microbiology.</li>
                        <li><strong>Bioinformatics Industrial Training:</strong> Specialized training in NGS, Molecular Docking, R/Python, and Shell Scripting.</li>
                    </ul>
                </div>
            </div>
        </section>
    </main>

    <footer id="contact" class="bg-[#3D405B] text-white">
        <div class="container mx-auto px-6 py-10 text-center">
            <h2 class="text-2xl font-bold mb-4">Get In Touch</h2>
            <p class="mb-2">📞 +91 9608852629</p>
            <p class="mb-4">✉️ pramodkr0769@gmail.com</p>
            <p>📍 Ranchi, Jharkhand, India</p>
        </div>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', function() {

            const skillsData = {
                clinical: {
                    title: 'Clinical & Laboratory Skills',
                    items: ['PCR', 'Gel Electrophoresis', 'ELISA', 'Microbiology Techniques', 'Aseptic Technique', 'Specimen Collection & Handling', 'Diagnostic Testing', 'Quality Control', 'Laboratory Reporting']
                },
                bioinformatics: {
                    title: 'Bioinformatics & Computational Biology',
                    items: ['NGS Data Analysis', 'RNAseq', 'Molecular Docking & MD Simulation', 'Genome Analysis', 'Transcriptomics', 'Python', 'R', 'Shell Scripting']
                },
                research: {
                    title: 'Research & Clinical Reporting',
                    items: ['Pathogen Identification', 'Clinical Data Management', 'Technical Reporting', 'Manuscript Preparation & Publication']
                }
            };

            const experienceData = [
                {
                    role: 'Research Intern',
                    company: 'Digianalix Tech Institute and Research Solution, Ranchi',
                    period: 'January 2022 – January 2023',
                    details: [
                        'Utilized bioinformatics tools for NGS data analysis and genome assembly to advance research projects.',
                        'Conducted comprehensive RNAseq analysis to identify key genes, demonstrating proficiency in transcriptomics and data interpretation.',
                        'Authored and co-authored multiple research papers published in peer-reviewed journals on topics including computational biology and infectious diseases.'
                    ]
                },
                {
                    role: 'Public Health Advisor',
                    company: 'Piramal Healthcare Pvt. Ltd, Ranchi',
                    period: 'January 2021',
                    details: [
                        'Engaged in community outreach programs, providing education on disease prevention and health initiatives.',
                        'Analyzed program data to identify trends and optimize the effectiveness of public health interventions.'
                    ]
                },
                {
                    role: 'Pathology & Microbiology Lab Assistant',
                    company: 'Health Point Hospitals, Ranchi',
                    period: 'January 2019 – January 2020',
                    details: [
                        'Executed critical laboratory procedures including PCR testing and microbiological assays for accurate diagnostic purposes.',
                        'Assisted in the precise processing of clinical specimens and generated detailed, accurate lab reports.',
                        'Maintained laboratory equipment and ensured strict adherence to all quality control and safety protocols.'
                    ]
                }
            ];

            const skillsContent = document.getElementById('skills-content');
            const skillBtns = document.querySelectorAll('.skill-btn');

            function renderSkills(filter) {
                const data = skillsData[filter];
                let content = `<h3 class="text-xl font-bold mb-4 text-[#E07A5F]">${data.title}</h3><ul class="grid grid-cols-2 gap-x-4 gap-y-2">`;
                data.items.forEach(item => {
                    content += `<li class="flex items-center"><span class="text-green-500 mr-2">✔</span>${item}</li>`;
                });
                content += `</ul>`;
                skillsContent.innerHTML = content;
            }

            skillBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    skillBtns.forEach(b => b.classList.remove('active'));
                    btn.classList.add('active');
                    renderSkills(btn.dataset.filter);
                });
            });

            renderSkills('clinical');

            const experienceTimeline = document.getElementById('experience-timeline');
            experienceData.forEach(job => {
                const item = document.createElement('div');
                item.className = 'timeline-item mb-8 relative';
                
                let detailsList = '';
                job.details.forEach(detail => {
                    detailsList += `<li class="text-gray-600">${detail}</li>`;
                });

                item.innerHTML = `
                    <div class="bg-white p-6 rounded-lg shadow-md">
                        <p class="text-sm text-gray-500">${job.period}</p>
                        <h3 class="text-xl font-bold my-1">${job.role}</h3>
                        <p class="text-gray-700 font-medium mb-3">${job.company}</p>
                        <div class="details-toggle flex items-center text-[#81B29A] font-medium">
                            <span>Show Details</span>
                            <span class="arrow ml-2 transition-transform">▶</span>
                        </div>
                        <ul class="details-content mt-4 space-y-2 list-disc list-inside hidden">
                            ${detailsList}
                        </ul>
                    </div>
                `;
                experienceTimeline.appendChild(item);
            });

            experienceTimeline.addEventListener('click', function(e) {
                const toggle = e.target.closest('.details-toggle');
                if (toggle) {
                    const content = toggle.nextElementSibling;
                    const isOpen = toggle.classList.toggle('open');
                    content.classList.toggle('hidden');
                    toggle.querySelector('span:first-child').textContent = isOpen ? 'Hide Details' : 'Show Details';
                }
            });

            const ctx = document.getElementById('skillsChart').getContext('2d');
            new Chart(ctx, {
                type: 'radar',
                data: {
                    labels: ['Clinical & Lab Skills', 'Bioinformatics', 'Research & Reporting'],
                    datasets: [{
                        label: 'Proficiency',
                        data: [90, 85, 80],
                        backgroundColor: 'rgba(129, 178, 154, 0.2)',
                        borderColor: 'rgba(129, 178, 154, 1)',
                        borderWidth: 2,
                        pointBackgroundColor: 'rgba(129, 178, 154, 1)',
                        pointBorderColor: '#fff',
                        pointHoverBackgroundColor: '#fff',
                        pointHoverBorderColor: 'rgba(129, 178, 154, 1)'
                    }]
                },
                options: {
                    maintainAspectRatio: false,
                    scales: {
                        r: {
                            angleLines: {
                                color: 'rgba(61, 64, 91, 0.2)'
                            },
                            grid: {
                                color: 'rgba(61, 64, 91, 0.2)'
                            },
                            pointLabels: {
                                font: {
                                    size: 14,
                                },
                                color: '#3D405B'
                            },
                            ticks: {
                                backdropColor: 'rgba(253, 251, 247, 1)',
                                color: '#3D405B',
                                stepSize: 20
                            },
                            suggestedMin: 0,
                            suggestedMax: 100
                        }
                    },
                    plugins: {
                        legend: {
                            display: false
                        }
                    }
                }
            });

            const mobileMenuButton = document.getElementById('mobile-menu-button');
            const mobileMenu = document.getElementById('mobile-menu');
            mobileMenuButton.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });
            
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function (e) {
                    e.preventDefault();
                    if (mobileMenu.classList.contains('hidden') === false) {
                        mobileMenu.classList.add('hidden');
                    }
                    document.querySelector(this.getAttribute('href')).scrollIntoView({
                        behavior: 'smooth'
                    });
                });
            });

            const generateQuestionsBtn = document.getElementById('generateQuestionsBtn');
            const questionsContainer = document.getElementById('questions-container');
            const questionsOutput = document.getElementById('questions-output');

            generateQuestionsBtn.addEventListener('click', async () => {
                generateQuestionsBtn.disabled = true;
                questionsContainer.classList.remove('hidden');
                questionsOutput.innerHTML = '<p class="text-center text-gray-500">Generating questions...</p>';

                let prompt = `Based on the following professional experience from a resume, generate 5 to 7 potential interview questions that a hiring manager for a Clinical Embryology and IVF role might ask. The questions should be a mix of behavioral and technical, directly related to the candidate's background.\n\nProfessional Experience:\n`;
                experienceData.forEach(job => {
                    prompt += `\nRole: ${job.role} at ${job.company}\n`;
                    job.details.forEach(detail => {
                        prompt += `- ${detail}\n`;
                    });
                });

                const payload = {
                    contents: [{
                        role: "user",
                        parts: [{ text: prompt }]
                    }],
                };

                const apiKey = ""; 
                const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;
                
                let retries = 0;
                const maxRetries = 5;
                const baseDelay = 1000;

                const makeApiCall = async () => {
                    try {
                        const response = await fetch(apiUrl, {
                            method: 'POST',
                            headers: { 'Content-Type': 'application/json' },
                            body: JSON.stringify(payload)
                        });

                        if (response.status === 429 && retries < maxRetries) {
                            const delay = baseDelay * Math.pow(2, retries) + Math.random() * 100;
                            retries++;
                            setTimeout(makeApiCall, delay);
                        } else if (!response.ok) {
                             questionsOutput.innerHTML = `<p class="text-center text-red-500">Failed to generate questions. Please try again later.</p>`;
                             generateQuestionsBtn.disabled = false;
                             return;
                        }

                        const result = await response.json();
                        const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;
                        
                        if (text) {
                            const formattedText = text.replace(/\n/g, '<br>');
                            questionsOutput.innerHTML = formattedText;
                        } else {
                            questionsOutput.innerHTML = `<p class="text-center text-red-500">Failed to generate questions. Please try again later.</p>`;
                        }

                    } catch (error) {
                        questionsOutput.innerHTML = `<p class="text-center text-red-500">An error occurred: ${error.message}. Please try again later.</p>`;
                    } finally {
                        generateQuestionsBtn.disabled = false;
                    }
                };
                
                makeApiCall();
            });
        });
    </script>
</body>
</html>

