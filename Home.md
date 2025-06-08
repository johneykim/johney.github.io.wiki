<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- Chosen Palette: Subtle & Professional -->
    <!-- Application Structure Plan: The SPA is designed as a top-down narrative infographic. It starts with a high-level summary and key 2025 metrics to hook the user. It then flows into dedicated thematic sections for the core pillars of the report: The Economy, The Future of Work, The Rise of Physical AI, and The Green Transition. Each section contains relevant charts and concise explanations to make complex data digestible. The narrative concludes with a look at systemic challenges and strategic imperatives, presented as easily scannable cards. This thematic, storytelling structure was chosen over a strict chronological one to allow users to grasp the key trends and their interconnections more intuitively, improving usability and comprehension of the dense source material. -->
    <!-- Visualization & Content Choices: 
        - Global Economic Forecast (Table 1) -> Goal: Compare/Change -> Line Chart (Chart.js) -> Justification: Clearly shows trends and comparisons between economies over time.
        - Job Market Changes (Table 3) -> Goal: Compare -> Horizontal Bar Chart (Chart.js) -> Justification: Effectively contrasts growing vs. declining job categories with positive/negative bars.
        - AI & Energy Milestones (Table 2 & 4) -> Goal: Change/Compare -> Dual Line Charts (Chart.js) -> Justification: Side-by-side placement allows for easy comparison of the two main transition drivers.
        - Robotics Market Growth (Table 2) -> Goal: Change/Inform -> Bar & Line Chart Combo (Chart.js) -> Justification: Differentiates between discrete unit shipments (bar) and continuous market value growth (line).
        - Governance Lag (Text) -> Goal: Organize -> HTML/CSS Diagram -> Justification: A simple visual metaphor is more impactful than text for showing the speed mismatch.
        - Strategic Imperatives (Part 5) -> Goal: Organize/Inform -> HTML/CSS Card Grid -> Justification: Breaks down complex strategies into digestible, icon-paired points.
    -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <title>Interactive Report: Future Trends 2025-2030</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8f9fa; 
            color: #2c3e50;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 800px;
            height: 400px;
            margin: auto;
        }
        .kpi-card {
            background-color: #ffffff;
            border: 1px solid #dee2e6;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        .kpi-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.07);
        }
        .content-card {
            background-color: #ffffff;
            border-radius: 0.75rem;
            padding: 2rem;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            border: 1px solid #e9ecef;
        }
        .section-title {
            font-weight: 900;
            font-size: 2.25rem;
            line-height: 2.5rem;
            color: #2c3e50;
            text-align: center;
            margin-bottom: 3rem;
        }
        @media (min-width: 768px) {
            .section-title {
                font-size: 2.5rem;
                line-height: 2.75rem;
            }
        }
        .flowchart-node {
            border: 2px solid #3498DB;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
        }
        .flowchart-node:hover {
            transform: scale(1.05);
        }
        .flowchart-arrow {
            font-size: 2.5rem;
            color: #3498DB;
            line-height: 1;
            font-weight: bold;
        }
    </style>
</head>
<body class="antialiased">

    <div class="container mx-auto px-4 py-8 md:py-16">

        <header class="text-center mb-16 md:mb-24">
            <h1 class="text-4xl md:text-6xl font-black text-slate-800 mb-4">Future Forecast: 2025-2030</h1>
            <p class="text-xl md:text-2xl font-bold text-blue-600">Navigating the AI & Green Transitions</p>
            <p class="mt-4 max-w-4xl mx-auto text-lg text-slate-600">
                An interactive analysis of the complex interplay between AI, humanity, and the environment. This report forecasts the multidimensional shifts in industry, economy, and life, proposing a strategic framework for a mutually beneficial future.
            </p>
        </header>
        
        <section id="overview" class="mb-16 md:mb-24">
            <h2 class="section-title">2025: At the Horizon</h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
                <div class="kpi-card p-6 rounded-xl">
                    <p class="text-5xl md:text-6xl font-black text-blue-600">3.3%</p>
                    <h3 class="mt-2 text-xl font-bold text-slate-800">Global Economic Growth</h3>
                    <p class="mt-2 text-slate-500">The IMF projects stable but diverging growth paths across nations for 2025.</p>
                </div>
                <div class="kpi-card p-6 rounded-xl">
                    <p class="text-5xl md:text-6xl font-black text-green-600">> Coal</p>
                    <h3 class="mt-2 text-xl font-bold text-slate-800">Renewable Energy</h3>
                    <p class="mt-2 text-slate-500">For the first time, renewables will surpass coal in global power generation, a major milestone.</p>
                </div>
                <div class="kpi-card p-6 rounded-xl">
                    <p class="text-5xl md:text-6xl font-black text-amber-600">33%</p>
                    <h3 class="mt-2 text-xl font-bold text-slate-800">Agentic AI Adoption</h3>
                    <p class="mt-2 text-slate-500">Agentic AI will be in 33% of enterprise software by 2028, with initial adoption accelerating now.</p>
                </div>
            </div>
        </section>

        <section id="dual-transition" class="mb-16 md:mb-24">
            <h2 class="section-title">The Twin Engines of Transformation</h2>
            <div class="max-w-3xl mx-auto text-center text-lg text-slate-600 mb-12">
                <p>
                    The next five years will be defined by two powerful, intertwined forces: the AI revolution and the green energy transition. Their synergy and friction will reshape our world.
                </p>
            </div>
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 items-start">
                <div class="content-card">
                    <h3 class="text-2xl font-bold text-center mb-6 text-blue-700">The Trajectory of Artificial Intelligence</h3>
                    <div class="chart-container h-96">
                        <canvas id="aiEvolutionChart"></canvas>
                    </div>
                    <p class="mt-6 text-slate-600">
                        From the widespread adoption of Multimodal AI in 2025, the journey progresses to mature Agentic AI. By 2030, AI is expected to become a general-purpose utility, unlocking an estimated $4.4 trillion in annual productivity value.
                    </p>
                </div>
                <div class="content-card">
                    <h3 class="text-2xl font-bold text-center mb-6 text-green-700">Energy Transition Milestones</h3>
                    <div class="chart-container h-96">
                        <canvas id="energyTransitionChart"></canvas>
                    </div>
                    <p class="mt-6 text-slate-600">
                        The energy transition is accelerating. After surpassing coal in 2025, renewables will generate more power than nuclear by 2026. By 2030, they are projected to account for 46% of all electricity.
                    </p>
                </div>
            </div>
        </section>

        <section id="economy-jobs" class="mb-16 md:mb-24">
            <h2 class="section-title">Shifting Economies & The Future of Work</h2>
            
            <div class="content-card mb-12">
                <h3 class="text-2xl font-bold text-center mb-6 text-slate-800">Global Economic Growth Forecasts (2025-2028)</h3>
                <p class="text-center text-slate-600 mb-6">The global economy faces a period of modest growth amidst persistent inflation and trade tensions. AI's productivity benefits will begin to appear in macro indicators towards the end of this period.</p>
                <div class="chart-container h-96">
                    <canvas id="gdpGrowthChart"></canvas>
                </div>
            </div>

            <div class="content-card">
                <h3 class="text-2xl font-bold text-center mb-6 text-slate-800">The Great Job Reshuffle</h3>
                 <p class="text-center text-slate-600 mb-8">AI and automation will cause significant churn in the labor market. While routine tasks decline, demand for roles in AI, data science, and green technology will surge, creating an "adaptability gap" that needs to be bridged.</p>
                <div class="chart-container" style="height: 500px;">
                    <canvas id="jobMarketChart"></canvas>
                </div>
            </div>
        </section>
        
        <section id="physical-ai" class="mb-16 md:mb-24">
            <h2 class="section-title">The Rise of Physical AI</h2>
            <div class="max-w-3xl mx-auto text-center text-lg text-slate-600 mb-12">
                AI is moving from the digital realm into the physical world. Humanoid robots and autonomous systems will transform manufacturing, logistics, and eventually, our daily lives, marking a new frontier of human-machine interaction.
            </div>
             <div class="content-card">
                <h3 class="text-2xl font-bold text-center mb-6 text-slate-800">The Robotics Market Takes Off</h3>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
                    <div>
                        <h4 class="text-xl font-bold text-center mb-4 text-slate-700">Humanoid Robot Shipments</h4>
                        <div class="chart-container h-80">
                            <canvas id="humanoidRobotChart"></canvas>
                        </div>
                        <p class="mt-4 text-center text-slate-600">Mass production is set to begin in 2026, with shipments projected to reach 800,000 units annually by 2030, driving productivity gains of up to 30%.</p>
                    </div>
                    <div>
                        <h4 class="text-xl font-bold text-center mb-4 text-slate-700">Personal Robot Market Value</h4>
                        <div class="chart-container h-80">
                            <canvas id="personalRobotMarketChart"></canvas>
                        </div>
                         <p class="mt-4 text-center text-slate-600">The market for personal and service robots is forecast to grow exponentially, reaching a value of nearly $64 billion by 2030.</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="challenges" class="mb-16 md:mb-24">
             <h2 class="section-title">Systemic Challenges & Opportunities</h2>
             <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                 <div class="content-card">
                     <h3 class="text-2xl font-bold text-center mb-6 text-amber-700">The Governance Lag</h3>
                     <p class="text-center text-slate-600 mb-8">The exponential pace of technological advancement is outstripping our ability to establish effective ethical norms and governance, creating a critical risk gap.</p>
                     <div class="flex flex-col items-center space-y-4 md:space-y-0 md:flex-row md:justify-around md:items-center">
                         <div class="flowchart-node p-4 rounded-lg text-center w-52">
                             <p class="text-4xl mb-2">⚡️</p>
                             <h4 class="font-bold text-slate-800">Tech Development</h4>
                             <p class="text-sm text-slate-500">Exponential Acceleration</p>
                         </div>
                         <div class="flowchart-arrow font-black text-center mx-4 hidden md:block">→</div>
                         <div class="flowchart-arrow font-black text-center my-2 md:hidden">↓</div>
                         <div class="flowchart-node p-4 rounded-lg text-center w-52 border-red-500">
                             <p class="text-4xl mb-2">🐢</p>
                             <h4 class="font-bold text-slate-800">Governance & Policy</h4>
                             <p class="text-sm text-slate-500">Deliberate, Linear Pace</p>
                         </div>
                     </div>
                     <p class="mt-8 text-center text-slate-600">Closing this gap with agile, proactive governance is essential to harness technology's benefits while mitigating its risks.</p>
                 </div>
                 <div class="content-card">
                     <h3 class="text-2xl font-bold text-center mb-6 text-purple-700">Intertwined Destinies</h3>
                     <p class="text-center text-slate-600 mb-8">The digital and green transitions are deeply interconnected. Their success depends on managing the synergies and conflicts between them.</p>
                     <div class="relative w-full h-56 flex items-center justify-center">
                         <div class="absolute w-40 h-40 bg-blue-500/10 rounded-full border-2 border-blue-400 flex items-center justify-center text-center p-2" style="left: 20%;">
                             <span class="font-bold text-slate-800">Digital Transition</span>
                         </div>
                         <div class="absolute w-40 h-40 bg-green-500/10 rounded-full border-2 border-green-400 flex items-center justify-center text-center p-2" style="right: 20%;">
                            <span class="font-bold text-slate-800">Green Transition</span>
                         </div>
                         <div class="absolute z-10 text-center bg-white/70 backdrop-blur-sm p-2 rounded-lg">
                             <p class="font-bold text-lg text-green-700">🤝 Synergy</p>
                             <p class="text-sm text-slate-600">AI optimizes energy grids</p>
                             <p class="font-bold text-lg text-red-600 mt-2">💥 Conflict</p>
                             <p class="text-sm text-slate-600">Data center power usage</p>
                         </div>
                     </div>
                 </div>
             </div>
        </section>

        <section id="strategy">
            <h2 class="section-title">8 Strategic Imperatives for a Better Future</h2>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                <div class="kpi-card p-6 rounded-xl">
                    <p class="text-4xl mb-3">⚖️</p>
                    <h3 class="font-bold text-lg text-slate-800">Proactive AI Governance</h3>
                </div>
                <div class="kpi-card p-6 rounded-xl">
                    <p class="text-4xl mb-3">🧠</p>
                    <h3 class="font-bold text-lg text-slate-800">Invest in Human Capital</h3>
                </div>
                <div class="kpi-card p-6 rounded-xl">
                    <p class="text-4xl mb-3">🤝</p>
                    <h3 class="font-bold text-lg text-slate-800">Design Inclusive Transitions</h3>
                </div>
                <div class="kpi-card p-6 rounded-xl">
                    <p class="text-4xl mb-3">🌿</p>
                    <h3 class="font-bold text-lg text-slate-800">Accelerate a Just Green Transition</h3>
                </div>
                <div class="kpi-card p-6 rounded-xl">
                    <p class="text-4xl mb-3">🌐</p>
                    <h3 class="font-bold text-lg text-slate-800">Promote Global Cooperation</h3>
                </div>
                <div class="kpi-card p-6 rounded-xl">
                    <p class="text-4xl mb-3">🛡️</p>
                    <h3 class="font-bold text-lg text-slate-800">Ensure Digital Trust & Integrity</h3>
                </div>
                <div class="kpi-card p-6 rounded-xl">
                    <p class="text-4xl mb-3">👤</p>
                    <h3 class="font-bold text-lg text-slate-800">Embed Human Values in Tech</h3>
                </div>
                <div class="kpi-card p-6 rounded-xl">
                    <p class="text-4xl mb-3">📈</p>
                    <h3 class="font-bold text-lg text-slate-800">Cultivate Systemic Resilience</h3>
                </div>
            </div>
        </section>
        
    </div>

    <footer class="text-center py-8 mt-12 border-t border-t-slate-200">
        <p class="text-slate-500">Interactive Application based on the "AI Future Industry Multidimensional Forecast" Report.</p>
    </footer>

    <script>
        const chartColors = {
            blue: 'rgba(52, 152, 219, 0.8)',
            green: 'rgba(46, 204, 113, 0.8)',
            amber: 'rgba(243, 156, 18, 0.8)',
            purple: 'rgba(155, 89, 182, 0.8)',
            red: 'rgba(231, 76, 60, 0.8)',
            grey: 'rgba(149, 165, 166, 0.8)',
            gridColor: 'rgba(222, 226, 230, 0.5)',
            textColor: '#2c3e50'
        };

        const defaultChartOptions = {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
                legend: {
                    labels: {
                        color: chartColors.textColor,
                        font: {
                            size: 14,
                            family: 'Inter'
                        }
                    }
                },
                tooltip: {
                    enabled: true,
                    backgroundColor: 'rgba(44, 62, 80, 0.9)',
                    titleFont: { size: 16, family: 'Inter', weight: 'bold' },
                    bodyFont: { size: 14, family: 'Inter' },
                    callbacks: {
                        title: function(tooltipItems) {
                            const item = tooltipItems[0];
                            let label = item.chart.data.labels[item.dataIndex];
                            if (Array.isArray(label)) {
                                return label.join(' ');
                            }
                            return label;
                        }
                    }
                }
            },
            scales: {
                x: {
                    ticks: { color: chartColors.textColor, font: { size: 12, family: 'Inter' } },
                    grid: { color: chartColors.gridColor }
                },
                y: {
                    ticks: { color: chartColors.textColor, font: { size: 12, family: 'Inter' } },
                    grid: { color: chartColors.gridColor }
                }
            }
        };

        function wrapLabel(str, maxWidth = 16) {
            if (typeof str !== 'string' || str.length <= maxWidth) {
                return str;
            }
            const words = str.split(' ');
            let lines = [];
            let currentLine = words[0];
            for (let i = 1; i < words.length; i++) {
                if ((currentLine + " " + words[i]).length > maxWidth) {
                    lines.push(currentLine);
                    currentLine = words[i];
                } else {
                    currentLine += " " + words[i];
                }
            }
            lines.push(currentLine);
            return lines;
        }

        new Chart(document.getElementById('aiEvolutionChart'), {
            type: 'line',
            data: {
                labels: ['2025', '2026', '2027', '2028', '2029', '2030'],
                datasets: [{
                    label: 'AI Technology Maturity',
                    data: [20, 35, 55, 75, 90, 100],
                    borderColor: chartColors.blue,
                    backgroundColor: 'rgba(52, 152, 219, 0.1)',
                    fill: true,
                    tension: 0.4
                }]
            },
            options: {
                ...defaultChartOptions,
                 plugins: {
                    ...defaultChartOptions.plugins,
                    tooltip: {
                        ...defaultChartOptions.plugins.tooltip,
                        callbacks: {
                            ...defaultChartOptions.plugins.tooltip.callbacks,
                            label: function(context) {
                                let label = context.dataset.label || '';
                                if (label) label += ': ';
                                const milestones = {20: 'Multimodal AI', 35: 'Early Agentic AI', 75: 'Mature Agentic AI', 100: 'General AI Utility'};
                                label += milestones[context.parsed.y] || context.parsed.y;
                                return label;
                            }
                        }
                    }
                 }
            }
        });

        new Chart(document.getElementById('energyTransitionChart'), {
            type: 'line',
            data: {
                labels: ['2025', '2026', '2027', '2028', '2029', '2030'],
                datasets: [
                    {
                        label: 'Renewables Share of Electricity',
                        data: [35, 38, 40, 42, 44, 46],
                        borderColor: chartColors.green,
                        backgroundColor: 'rgba(46, 204, 113, 0.1)',
                        fill: true,
                        tension: 0.4,
                        yAxisID: 'y'
                    },
                     {
                        label: 'Solar Power Generation (TWh)',
                        data: [2000, 2500, 3200, 4000, 5000, 6100],
                        borderColor: chartColors.amber,
                        tension: 0.4,
                        yAxisID: 'y1'
                    }
                ]
            },
            options: { ...defaultChartOptions,
                scales: {
                    ...defaultChartOptions.scales,
                    y: { position: 'left', title: { display: true, text: 'Share (%)', color: chartColors.textColor } },
                    y1: { position: 'right', grid: { drawOnChartArea: false }, title: { display: true, text: 'Generation (TWh)', color: chartColors.textColor } },
                }
            }
        });

        new Chart(document.getElementById('gdpGrowthChart'), {
            type: 'line',
            data: {
                labels: ['2025', '2026', '2027', '2028'],
                datasets: [
                    { label: 'World', data: [3.3, 3.3, 3.1, 3.0], borderColor: chartColors.blue, tension: 0.1 },
                    { label: 'USA', data: [1.6, 1.5, 1.5, 1.5], borderColor: chartColors.red, tension: 0.1 },
                    { label: 'Eurozone', data: [1.0, 1.2, 1.4, 1.5], borderColor: chartColors.amber, tension: 0.1 },
                    { label: 'Korea', data: [0.8, 1.6, 2.0, 2.2], borderColor: chartColors.green, tension: 0.1 }
                ]
            },
            options: {
                ...defaultChartOptions,
                scales: {
                    ...defaultChartOptions.scales,
                    y: { ...defaultChartOptions.scales.y, ticks: { callback: value => value + '%' } }
                }
            }
        });
        
        const growingJobs = ['AI & ML Specialists', 'Sustainability Specialists', 'BI Analysts', 'InfoSec Analysts', 'FinTech Engineers', 'Data Scientists'];
        const decliningJobs = ['Bank Tellers', 'Postal Clerks', 'Cashiers', 'Data Entry Clerks', 'Admin Secretaries', 'Assembly Workers'];
        const jobData = [30, 28, 25, 24, 22, 20, -18, -20, -22, -25, -28, -30];

        new Chart(document.getElementById('jobMarketChart'), {
            type: 'bar',
            data: {
                labels: [...growingJobs.map(j => wrapLabel(j)), ...decliningJobs.map(j => wrapLabel(j))],
                datasets: [{
                    label: 'Expected Job Churn',
                    data: jobData,
                    backgroundColor: (context) => context.dataset.data[context.dataIndex] > 0 ? chartColors.green : chartColors.red
                }]
            },
            options: {
                ...defaultChartOptions,
                indexAxis: 'y',
                plugins: { legend: { display: false }, tooltip: defaultChartOptions.plugins.tooltip },
                scales: {
                    x: { ...defaultChartOptions.scales.x, ticks: { callback: value => value + '%' } },
                    y: { ...defaultChartOptions.scales.y }
                }
            }
        });

        new Chart(document.getElementById('humanoidRobotChart'), {
            type: 'bar',
            data: {
                labels: ['2026', '2027', '2028', '2029', '2030'],
                datasets: [{
                    label: 'Annual Shipments (in 10k units)',
                    data: [7.5, 15, 30, 50, 80],
                    backgroundColor: chartColors.amber
                }]
            },
            options: { ...defaultChartOptions, plugins: { legend: { position: 'top' } } }
        });

        new Chart(document.getElementById('personalRobotMarketChart'), {
            type: 'line',
            data: {
                labels: ['2025', '2026', '2027', '2028', '2029', '2030'],
                datasets: [{
                    label: 'Market Size ($ Billion)',
                    data: [3.9, 8, 15, 28, 45, 63.8],
                    borderColor: chartColors.purple,
                    backgroundColor: 'rgba(155, 89, 182, 0.1)',
                    fill: true,
                    tension: 0.4
                }]
            },
             options: { ...defaultChartOptions, plugins: { legend: { position: 'top' } } }
        });
        
    </script>
</body>
</html>

