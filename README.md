# class-10th-questions-physics1
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Class 10 Physics Master - Enhanced Edition</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@700;900&family=Inter:wght@400;500;600&family=Fira+Code:wght@400;500&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #00d9ff;
            --secondary: #7b2cbf;
            --accent: #ff006e;
            --success: #06ffa5;
            --dark: #0a0e27;
            --dark-secondary: #1a1f3a;
            --text: #e0e7ff;
            --text-dim: #8892b0;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--dark);
            color: var(--text);
            overflow-x: hidden;
            line-height: 1.6;
        }

        /* Animated Background */
        .bg-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            opacity: 0.15;
        }

        .content-wrapper {
            position: relative;
            z-index: 1;
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }

        /* Header */
        .header {
            text-align: center;
            padding: 40px 20px;
            background: linear-gradient(135deg, var(--secondary), var(--primary));
            border-radius: 20px;
            margin-bottom: 40px;
            position: relative;
            overflow: hidden;
            animation: fadeInDown 0.8s ease-out;
        }

        .header::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
            animation: rotate 20s linear infinite;
        }

        .header h1 {
            font-family: 'Orbitron', sans-serif;
            font-size: 3rem;
            font-weight: 900;
            text-shadow: 0 0 30px rgba(0, 217, 255, 0.5);
            position: relative;
            z-index: 1;
        }

        .header .subtitle {
            font-size: 1.2rem;
            margin-top: 10px;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        /* Navigation Tabs */
        .nav-tabs {
            display: flex;
            gap: 15px;
            margin-bottom: 30px;
            flex-wrap: wrap;
            animation: fadeIn 1s ease-out 0.2s both;
        }

        .nav-tab {
            flex: 1;
            min-width: 200px;
            padding: 20px;
            background: var(--dark-secondary);
            border: 2px solid transparent;
            border-radius: 15px;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            text-align: center;
            font-weight: 600;
            position: relative;
            overflow: hidden;
        }

        .nav-tab::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(0, 217, 255, 0.2), transparent);
            transition: left 0.5s;
        }

        .nav-tab:hover::before {
            left: 100%;
        }

        .nav-tab:hover {
            border-color: var(--primary);
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0, 217, 255, 0.3);
        }

        .nav-tab.active {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            border-color: var(--primary);
            transform: scale(1.05);
        }

        .nav-tab .icon {
            font-size: 2rem;
            margin-bottom: 10px;
            display: block;
        }

        /* Section Content */
        .section {
            display: none;
            animation: fadeIn 0.5s ease-out;
        }

        .section.active {
            display: block;
        }

        /* Topic Cards */
        .topic-card {
            background: var(--dark-secondary);
            border-radius: 20px;
            padding: 30px;
            margin-bottom: 30px;
            border: 1px solid rgba(0, 217, 255, 0.1);
            transition: all 0.3s ease;
            animation: slideUp 0.6s ease-out backwards;
        }

        .topic-card:nth-child(1) { animation-delay: 0.1s; }
        .topic-card:nth-child(2) { animation-delay: 0.2s; }
        .topic-card:nth-child(3) { animation-delay: 0.3s; }

        .topic-card:hover {
            border-color: var(--primary);
            box-shadow: 0 10px 40px rgba(0, 217, 255, 0.2);
            transform: translateY(-5px);
        }

        .topic-title {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.8rem;
            color: var(--primary);
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .topic-icon {
            font-size: 2.5rem;
        }

        /* Expandable Sections */
        .expandable {
            margin: 20px 0;
        }

        .expand-header {
            background: rgba(0, 217, 255, 0.1);
            padding: 15px 20px;
            border-radius: 10px;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: all 0.3s ease;
            border: 1px solid rgba(0, 217, 255, 0.2);
        }

        .expand-header:hover {
            background: rgba(0, 217, 255, 0.2);
            transform: translateX(5px);
        }

        .expand-header h3 {
            font-size: 1.3rem;
            color: var(--success);
        }

        .expand-icon {
            font-size: 1.5rem;
            transition: transform 0.3s ease;
        }

        .expandable.open .expand-icon {
            transform: rotate(180deg);
        }

        .expand-content {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.5s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .expandable.open .expand-content {
            max-height: 3000px;
        }

        .expand-inner {
            padding: 20px;
            background: rgba(255, 255, 255, 0.02);
            margin-top: 10px;
            border-radius: 10px;
            border-left: 3px solid var(--primary);
        }

        /* Animation Canvas */
        .animation-container {
            background: rgba(0, 0, 0, 0.3);
            border-radius: 15px;
            padding: 40px;
            margin: 25px 0;
            min-height: 300px;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
            border: 2px solid rgba(0, 217, 255, 0.2);
        }

        .animation-canvas {
            width: 100%;
            max-width: 600px;
            height: 400px;
            position: relative;
        }

        /* Formula Cards */
        .formula-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin: 20px 0;
        }

        .formula-card {
            background: linear-gradient(135deg, rgba(123, 44, 191, 0.2), rgba(0, 217, 255, 0.1));
            padding: 20px;
            border-radius: 12px;
            border: 1px solid rgba(0, 217, 255, 0.3);
            transition: all 0.3s ease;
        }

        .formula-card:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 20px rgba(0, 217, 255, 0.3);
        }

        .formula-name {
            font-weight: 600;
            color: var(--success);
            margin-bottom: 10px;
            font-size: 1.1rem;
        }

        .formula-equation {
            font-family: 'Fira Code', monospace;
            font-size: 1.3rem;
            color: var(--primary);
            margin: 10px 0;
            text-align: center;
            padding: 10px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 8px;
        }

        .formula-unit {
            text-align: right;
            color: var(--text-dim);
            font-size: 0.9rem;
        }

        /* MCQ Quiz */
        .quiz-container {
            background: var(--dark-secondary);
            border-radius: 20px;
            padding: 40px;
            margin-top: 20px;
        }

        .quiz-header {
            text-align: center;
            margin-bottom: 30px;
        }

        .quiz-progress {
            background: rgba(0, 0, 0, 0.3);
            height: 10px;
            border-radius: 10px;
            margin: 20px 0;
            overflow: hidden;
        }

        .quiz-progress-bar {
            height: 100%;
            background: linear-gradient(90deg, var(--primary), var(--success));
            transition: width 0.5s ease;
            box-shadow: 0 0 20px var(--primary);
        }

        .question-card {
            background: rgba(0, 217, 255, 0.05);
            padding: 30px;
            border-radius: 15px;
            margin: 20px 0;
            border: 1px solid rgba(0, 217, 255, 0.2);
        }

        .question-text {
            font-size: 1.3rem;
            margin-bottom: 25px;
            color: var(--text);
            font-weight: 500;
        }

        .options {
            display: grid;
            gap: 15px;
        }

        .option {
            background: var(--dark);
            padding: 20px;
            border-radius: 12px;
            cursor: pointer;
            border: 2px solid transparent;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .option:hover {
            border-color: var(--primary);
            background: rgba(0, 217, 255, 0.1);
            transform: translateX(10px);
        }

        .option.selected {
            border-color: var(--primary);
            background: rgba(0, 217, 255, 0.2);
        }

        .option.correct {
            border-color: var(--success);
            background: rgba(6, 255, 165, 0.2);
            animation: pulse 0.5s ease;
        }

        .option.incorrect {
            border-color: var(--accent);
            background: rgba(255, 0, 110, 0.2);
            animation: shake 0.5s ease;
        }

        .option-label {
            width: 35px;
            height: 35px;
            background: var(--primary);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            color: var(--dark);
            flex-shrink: 0;
        }

        .explanation {
            background: rgba(6, 255, 165, 0.1);
            padding: 20px;
            border-radius: 10px;
            margin-top: 20px;
            border-left: 4px solid var(--success);
            display: none;
        }

        .explanation.show {
            display: block;
            animation: slideDown 0.5s ease;
        }

        .explanation-title {
            font-weight: 600;
            color: var(--success);
            margin-bottom: 10px;
        }

        .quiz-controls {
            display: flex;
            gap: 15px;
            margin-top: 30px;
            flex-wrap: wrap;
        }

        .btn {
            padding: 15px 35px;
            border: none;
            border-radius: 12px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: 'Inter', sans-serif;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            box-shadow: 0 5px 20px rgba(0, 217, 255, 0.3);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 30px rgba(0, 217, 255, 0.5);
        }

        .btn-secondary {
            background: var(--dark);
            color: var(--text);
            border: 2px solid var(--primary);
        }

        .btn-secondary:hover {
            background: rgba(0, 217, 255, 0.1);
        }

        .score-display {
            text-align: center;
            font-size: 2rem;
            font-weight: bold;
            color: var(--success);
            margin: 20px 0;
        }

        /* Concept Boxes */
        .concept-box {
            background: linear-gradient(135deg, rgba(255, 0, 110, 0.1), rgba(123, 44, 191, 0.1));
            padding: 25px;
            border-radius: 15px;
            margin: 20px 0;
            border-left: 5px solid var(--accent);
        }

        .concept-box h4 {
            color: var(--accent);
            font-size: 1.3rem;
            margin-bottom: 15px;
        }

        .concept-list {
            list-style: none;
            padding-left: 0;
        }

        .concept-list li {
            padding: 10px 0;
            padding-left: 30px;
            position: relative;
        }

        .concept-list li::before {
            content: "⚡";
            position: absolute;
            left: 0;
            color: var(--primary);
            font-size: 1.2rem;
        }

        /* Animations */
        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes pulse {
            0%, 100% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.02);
            }
        }

        @keyframes shake {
            0%, 100% {
                transform: translateX(0);
            }
            25% {
                transform: translateX(-10px);
            }
            75% {
                transform: translateX(10px);
            }
        }

        @keyframes rotate {
            from {
                transform: rotate(0deg);
            }
            to {
                transform: rotate(360deg);
            }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .header h1 {
                font-size: 2rem;
            }

            .nav-tabs {
                flex-direction: column;
            }

            .nav-tab {
                min-width: 100%;
            }

            .formula-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <canvas class="bg-canvas" id="bgCanvas"></canvas>
    
    <div class="content-wrapper">
        <header class="header">
            <h1>⚡ CLASS 10 PHYSICS MASTER ⚡</h1>
            <p class="subtitle">Designed by Anmol Singh • Complete Learning Experience</p>
        </header>

        <div class="nav-tabs">
            <div class="nav-tab active" onclick="switchSection('theory')">
                <span class="icon">💡</span>
                <div>Theory & Concepts</div>
            </div>
            <div class="nav-tab" onclick="switchSection('formulas')">
                <span class="icon">∑</span>
                <div>Formula Sheet</div>
            </div>
            <div class="nav-tab" onclick="switchSection('animations')">
                <span class="icon">🎬</span>
                <div>Animations</div>
            </div>
            <div class="nav-tab" onclick="switchSection('quiz')">
                <span class="icon">📝</span>
                <div>MCQ Quiz</div>
            </div>
        </div>

        <!-- THEORY SECTION -->
        <div id="theory" class="section active">
            <!-- Light: Reflection & Refraction -->
            <div class="topic-card">
                <h2 class="topic-title">
                    <span class="topic-icon">🔆</span>
                    1. Light: Reflection & Refraction
                </h2>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>📖 Laws of Reflection</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <p><strong>First Law:</strong> The incident ray, reflected ray, and normal all lie in the same plane.</p>
                            <p><strong>Second Law:</strong> The angle of incidence (i) equals the angle of reflection (r).</p>
                            <p style="text-align: center; margin-top: 15px; font-family: 'Fira Code', monospace; font-size: 1.3rem; color: var(--primary);">∠i = ∠r</p>
                            
                            <div class="concept-box">
                                <h4>💡 Simple Explanation</h4>
                                <p>Imagine throwing a ball at a wall at an angle. It bounces off at the same angle on the other side. Light behaves exactly the same way when it hits a mirror!</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>📖 Snell's Law of Refraction</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <p><strong>Law:</strong> The ratio of sine of angle of incidence to sine of angle of refraction is constant for a given pair of media.</p>
                            <p style="text-align: center; margin-top: 15px; font-family: 'Fira Code', monospace; font-size: 1.3rem; color: var(--primary);">n = sin i / sin r = constant</p>
                            
                            <div class="concept-box">
                                <h4>💡 Simple Explanation</h4>
                                <p>When light travels from air to water, it bends! This is why a straw in a glass of water looks bent. The bending follows a mathematical relationship called Snell's Law.</p>
                                <ul class="concept-list">
                                    <li>Light bends TOWARDS normal when entering denser medium (air → glass)</li>
                                    <li>Light bends AWAY from normal when entering rarer medium (glass → air)</li>
                                    <li>No bending when light enters perpendicular to surface</li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>🪞 Concave Mirror - Image Formation</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <p><strong>Key Points:</strong></p>
                            <ul class="concept-list">
                                <li><strong>F (Focus):</strong> Point where parallel rays converge after reflection</li>
                                <li><strong>C (Centre of Curvature):</strong> Centre of the sphere of which mirror is a part</li>
                                <li><strong>P (Pole):</strong> Centre point of the mirror surface</li>
                                <li><strong>Focal Length (f):</strong> Distance from pole to focus</li>
                            </ul>
                            
                            <div class="concept-box">
                                <h4>📍 Object Positions & Images</h4>
                                <ul class="concept-list">
                                    <li><strong>Object at infinity:</strong> Image at F (highly diminished, real)</li>
                                    <li><strong>Object beyond C:</strong> Image between F and C (diminished, real, inverted)</li>
                                    <li><strong>Object at C:</strong> Image at C (same size, real, inverted)</li>
                                    <li><strong>Object between C and F:</strong> Image beyond C (magnified, real, inverted)</li>
                                    <li><strong>Object at F:</strong> Image at infinity (highly magnified)</li>
                                    <li><strong>Object between F and P:</strong> Image behind mirror (magnified, virtual, erect)</li>
                                </ul>
                            </div>

                            <div class="concept-box">
                                <h4>⚡ Relation: f = R/2</h4>
                                <p><strong>Derivation:</strong></p>
                                <p>For a concave mirror, when parallel rays from infinity hit the mirror, they all pass through the focus F. By geometry and the laws of reflection, it can be proven that the focal length is exactly half the radius of curvature.</p>
                                <p style="text-align: center; margin-top: 15px; font-family: 'Fira Code', monospace; font-size: 1.5rem; color: var(--success);">f = R/2</p>
                                <p style="margin-top: 10px;">Where R is the radius of curvature (distance from pole to centre)</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>🔍 Lenses - Convex & Concave</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <div class="concept-box">
                                <h4>🔵 Convex Lens (Converging)</h4>
                                <p>Thicker at the middle, thinner at edges. Converges light rays.</p>
                                <ul class="concept-list">
                                    <li>Used in magnifying glasses, cameras, human eye</li>
                                    <li>Forms real images (when object beyond F)</li>
                                    <li>Forms virtual images (when object between F and lens)</li>
                                    <li>Power is POSITIVE</li>
                                </ul>
                            </div>

                            <div class="concept-box">
                                <h4>🔴 Concave Lens (Diverging)</h4>
                                <p>Thinner at the middle, thicker at edges. Diverges light rays.</p>
                                <ul class="concept-list">
                                    <li>Used to correct myopia (short-sightedness)</li>
                                    <li>Always forms virtual, erect, diminished images</li>
                                    <li>Image always between F and lens</li>
                                    <li>Power is NEGATIVE</li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>⚡ Power of a Lens</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <p><strong>Definition:</strong> Power of a lens is its ability to converge or diverge light rays. It's the reciprocal of focal length (in meters).</p>
                            <p style="text-align: center; margin: 15px 0; font-family: 'Fira Code', monospace; font-size: 1.5rem; color: var(--primary);">P = 1/f (in meters)</p>
                            <p><strong>SI Unit:</strong> Diopter (D)</p>
                            
                            <div class="concept-box">
                                <h4>💡 Remember</h4>
                                <ul class="concept-list">
                                    <li>Convex lens: Power is POSITIVE (+)</li>
                                    <li>Concave lens: Power is NEGATIVE (−)</li>
                                    <li>Higher power = shorter focal length = more bending of light</li>
                                    <li>Example: P = 2D means f = 1/2 = 0.5m = 50cm</li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>🌈 Dispersion of Light</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <p><strong>What is it?</strong> Splitting of white light into its component colors (VIBGYOR) when passing through a prism.</p>
                            
                            <div class="concept-box">
                                <h4>💡 Why does it happen?</h4>
                                <p>Different colors of light travel at different speeds in a medium (like glass). This causes them to bend by different amounts:</p>
                                <ul class="concept-list">
                                    <li><strong>Red:</strong> Longest wavelength, bends LEAST (strong, doesn't bend easily)</li>
                                    <li><strong>Violet:</strong> Shortest wavelength, bends MOST (weak, bends easily)</li>
                                    <li><strong>Order:</strong> Red → Orange → Yellow → Green → Blue → Indigo → Violet</li>
                                </ul>
                                <p style="margin-top: 15px;"><strong>Real-world example:</strong> Rainbow formation! Tiny water droplets in air act like prisms and split sunlight.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Electricity -->
            <div class="topic-card">
                <h2 class="topic-title">
                    <span class="topic-icon">⚡</span>
                    2. Electricity
                </h2>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>📖 Ohm's Law</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <p><strong>Law:</strong> At constant temperature, the current flowing through a conductor is directly proportional to the potential difference across its ends.</p>
                            <p style="text-align: center; margin: 15px 0; font-family: 'Fira Code', monospace; font-size: 1.5rem; color: var(--primary);">V = IR</p>
                            <p>Where: V = Voltage (Volts), I = Current (Amperes), R = Resistance (Ohms)</p>
                            
                            <div class="concept-box">
                                <h4>💡 Water Pipe Analogy</h4>
                                <ul class="concept-list">
                                    <li><strong>Voltage (V):</strong> Water PRESSURE - the push that makes water flow</li>
                                    <li><strong>Current (I):</strong> Water FLOW rate - how much water flows per second</li>
                                    <li><strong>Resistance (R):</strong> Pipe NARROWNESS - how much the pipe restricts flow</li>
                                </ul>
                                <p style="margin-top: 15px;">More pressure = More flow. Narrower pipe = Less flow. Same with electricity!</p>
                            </div>

                            <p style="margin-top: 20px;"><strong>V-I Graph:</strong> For ohmic conductors (materials that follow Ohm's Law), the V-I graph is a straight line passing through origin with slope = R.</p>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>🔗 Series & Parallel Circuits</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <div class="concept-box">
                                <h4>🔵 Series Connection (End-to-End)</h4>
                                <p><strong>Characteristics:</strong></p>
                                <ul class="concept-list">
                                    <li>Same current flows through all resistors: I = I₁ = I₂ = I₃</li>
                                    <li>Voltage divides: V = V₁ + V₂ + V₃</li>
                                    <li>Equivalent Resistance: <strong>Rs = R₁ + R₂ + R₃</strong></li>
                                    <li>If one component fails, entire circuit breaks (like old Christmas lights!)</li>
                                </ul>
                                <p><strong>Derivation:</strong> V = V₁ + V₂ + V₃ = IR₁ + IR₂ + IR₃ = I(R₁ + R₂ + R₃) = IRs</p>
                            </div>

                            <div class="concept-box">
                                <h4>🔴 Parallel Connection (Side-by-Side)</h4>
                                <p><strong>Characteristics:</strong></p>
                                <ul class="concept-list">
                                    <li>Same voltage across all resistors: V = V₁ = V₂ = V₃</li>
                                    <li>Current divides: I = I₁ + I₂ + I₃</li>
                                    <li>Equivalent Resistance: <strong>1/Rp = 1/R₁ + 1/R₂ + 1/R₃</strong></li>
                                    <li>If one component fails, others continue working (home appliances!)</li>
                                </ul>
                                <p><strong>Derivation:</strong> I = I₁ + I₂ + I₃ = V/R₁ + V/R₂ + V/R₃ = V(1/R₁ + 1/R₂ + 1/R₃) = V/Rp</p>
                            </div>

                            <div class="concept-box">
                                <h4>💡 Key Insight</h4>
                                <p>In series: Total resistance INCREASES (resistors add obstacles)</p>
                                <p>In parallel: Total resistance DECREASES (more paths for current)</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>🔥 Joule's Law of Heating</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <p><strong>Law:</strong> The heat produced in a conductor is directly proportional to:</p>
                            <ul class="concept-list">
                                <li>Square of current (I²)</li>
                                <li>Resistance of conductor (R)</li>
                                <li>Time for which current flows (t)</li>
                            </ul>
                            <p style="text-align: center; margin: 20px 0; font-family: 'Fira Code', monospace; font-size: 1.5rem; color: var(--accent);">H = I²Rt</p>
                            <p>Where: H = Heat energy (Joules), I = Current (A), R = Resistance (Ω), t = Time (s)</p>
                            
                            <div class="concept-box">
                                <h4>💡 Applications</h4>
                                <ul class="concept-list">
                                    <li><strong>Electric Heater:</strong> Uses nichrome wire (high resistance) to produce heat</li>
                                    <li><strong>Electric Bulb:</strong> Tungsten filament gets so hot it glows white</li>
                                    <li><strong>Electric Iron:</strong> Heating element made of nichrome</li>
                                    <li><strong>Electric Kettle:</strong> Converts electrical energy to heat</li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>💡 Materials in Electrical Appliances</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <div class="concept-box">
                                <h4>🔥 Tungsten in Bulbs</h4>
                                <p><strong>Why?</strong></p>
                                <ul class="concept-list">
                                    <li>Very HIGH melting point (3422°C) - doesn't melt when hot</li>
                                    <li>Good electrical resistance - produces heat and light</li>
                                    <li>Doesn't oxidize easily - lasts long when sealed in inert gas</li>
                                </ul>
                            </div>

                            <div class="concept-box">
                                <h4>🔧 Nichrome in Heaters</h4>
                                <p><strong>Why?</strong></p>
                                <ul class="concept-list">
                                    <li>HIGH resistance - produces more heat (H = I²Rt)</li>
                                    <li>High melting point (1400°C) - doesn't melt</li>
                                    <li>Doesn't oxidize at high temperature - doesn't burn/corrode</li>
                                    <li>Cheap and readily available</li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>💰 Electric Power & Energy Bill</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <p><strong>Electric Power:</strong> Rate of doing work or consuming energy</p>
                            <p style="text-align: center; margin: 15px 0; font-family: 'Fira Code', monospace; font-size: 1.4rem; color: var(--primary);">P = VI = I²R = V²/R</p>
                            <p>SI Unit: Watt (W) or Joules/second</p>
                            
                            <div class="concept-box">
                                <h4>⚡ Commercial Unit of Energy</h4>
                                <p><strong>Kilowatt-hour (kWh) or "UNIT"</strong></p>
                                <p>1 kWh = 1000 W × 3600 s = 3.6 × 10⁶ J</p>
                                <p style="margin-top: 15px;"><strong>Example Calculation:</strong></p>
                                <ul class="concept-list">
                                    <li>A 100W bulb runs for 10 hours daily for 30 days</li>
                                    <li>Energy = Power × Time = 100W × 10h × 30 = 30,000 Wh = 30 kWh</li>
                                    <li>If cost is ₹5 per kWh, Bill = 30 × 5 = ₹150</li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Magnetic Effects -->
            <div class="topic-card">
                <h2 class="topic-title">
                    <span class="topic-icon">🧲</span>
                    3. Magnetic Effects of Electric Current
                </h2>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>🧲 Magnetic Field Lines</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <p><strong>Properties of Magnetic Field Lines:</strong></p>
                            <ul class="concept-list">
                                <li>They form closed loops (from North to South outside, South to North inside)</li>
                                <li>They never intersect each other</li>
                                <li>More crowded lines = stronger magnetic field</li>
                                <li>Direction: Tangent to field line gives direction of magnetic field</li>
                            </ul>
                            
                            <div class="concept-box">
                                <h4>📍 Bar Magnet Field Pattern</h4>
                                <p>Field lines emerge from North pole, curve around, and enter South pole. They're densest at the poles (strongest field).</p>
                            </div>

                            <div class="concept-box">
                                <h4>🔄 Solenoid (Coil) Field Pattern</h4>
                                <p>When current flows through a solenoid, it behaves like a bar magnet with North and South poles. Inside the coil, field lines are parallel (uniform field). Outside, they spread out like a bar magnet.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>👍 Right-Hand Thumb Rule</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <p><strong>For a straight conductor:</strong></p>
                            <p>Imagine holding a current-carrying wire with your right hand, thumb pointing in direction of current. Your curled fingers show the direction of magnetic field lines (circular around the wire).</p>
                            
                            <div class="concept-box">
                                <h4>💡 Simple Memory Trick</h4>
                                <ul class="concept-list">
                                    <li><strong>Thumb:</strong> Current direction (I)</li>
                                    <li><strong>Fingers:</strong> Magnetic field direction (B)</li>
                                </ul>
                            </div>

                            <p style="margin-top: 20px;"><strong>For a coil/solenoid:</strong></p>
                            <p>Curl your fingers in the direction of current flow in the coil. Your thumb points toward the NORTH pole of the electromagnet.</p>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>🤚 Fleming's Left-Hand Rule</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <p><strong>Used to find:</strong> Direction of force on a current-carrying conductor in a magnetic field</p>
                            
                            <div class="concept-box">
                                <h4>✋ The Three Fingers</h4>
                                <p>Stretch your left hand with thumb, forefinger, and middle finger perpendicular to each other:</p>
                                <ul class="concept-list">
                                    <li><strong>First finger (Forefinger):</strong> Magnetic Field direction (North to South)</li>
                                    <li><strong>SeCond finger (Middle):</strong> Current direction (+ to −)</li>
                                    <li><strong>Thumb:</strong> Motion/Force direction</li>
                                </ul>
                                <p style="margin-top: 15px;"><strong>Memory Trick:</strong> FBI → Force (thumb), B-field (first), I-current (second)</p>
                            </div>

                            <p style="margin-top: 20px;"><strong>Application:</strong> Electric Motors use this principle to convert electrical energy to mechanical energy.</p>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>⚙️ Electric Motor</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <p><strong>Principle:</strong> A current-carrying coil placed in a magnetic field experiences a force (Fleming's Left-Hand Rule) and rotates.</p>
                            
                            <div class="concept-box">
                                <h4>🔧 Working</h4>
                                <ul class="concept-list">
                                    <li>A rectangular coil ABCD is placed in a magnetic field</li>
                                    <li>Current enters through one end, creates forces on arms AB and CD</li>
                                    <li>By Fleming's Left-Hand Rule, forces are in opposite directions</li>
                                    <li>This creates a TORQUE (turning force) that rotates the coil</li>
                                    <li>Split-ring commutator reverses current every half rotation</li>
                                    <li>This keeps the rotation continuous in one direction</li>
                                </ul>
                            </div>

                            <div class="concept-box">
                                <h4>💡 Real Applications</h4>
                                <p>Electric fans, washing machines, mixer grinders, electric cars, toys, drills, etc.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>🔌 Domestic Electric Circuits</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <div class="concept-box">
                                <h4>⚡ Three Wires</h4>
                                <ul class="concept-list">
                                    <li><strong>Live Wire (Red/Brown):</strong> Carries current at 220V, DANGEROUS</li>
                                    <li><strong>Neutral Wire (Black/Blue):</strong> Completes circuit, at 0V</li>
                                    <li><strong>Earth Wire (Green/Yellow):</strong> Safety wire, prevents electric shock</li>
                                </ul>
                            </div>

                            <div class="concept-box">
                                <h4>🛡️ Fuse - The Protector</h4>
                                <p><strong>What is it?</strong> A safety device made of a wire with low melting point (tin-lead alloy)</p>
                                <p><strong>How it works:</strong></p>
                                <ul class="concept-list">
                                    <li>Connected in series with Live wire</li>
                                    <li>If current becomes too high (overload/short circuit), fuse wire heats up</li>
                                    <li>It MELTS and breaks the circuit</li>
                                    <li>This prevents fire and damage to appliances</li>
                                </ul>
                                <p style="margin-top: 15px;"><strong>Rating:</strong> Fuses come in ratings like 5A, 10A, 15A. Choose based on appliance power.</p>
                            </div>

                            <div class="concept-box">
                                <h4>🔄 AC vs DC</h4>
                                <p><strong>AC (Alternating Current):</strong></p>
                                <ul class="concept-list">
                                    <li>Direction reverses periodically (50 Hz in India = 50 times/second)</li>
                                    <li>Used in homes, generated by power stations</li>
                                    <li>Can be transmitted over long distances efficiently</li>
                                </ul>
                                <p style="margin-top: 15px;"><strong>DC (Direct Current):</strong></p>
                                <ul class="concept-list">
                                    <li>Flows in one direction only</li>
                                    <li>Produced by batteries, solar cells</li>
                                    <li>Used in electronics, mobile phones, laptops</li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- FORMULAS SECTION -->
        <div id="formulas" class="section">
            <div class="topic-card">
                <h2 class="topic-title">
                    <span class="topic-icon">∑</span>
                    Complete Formula Sheet
                </h2>

                <h3 style="color: var(--primary); margin: 30px 0 20px;">Chapter 1: Light - Reflection & Refraction</h3>
                <div class="formula-grid">
                    <div class="formula-card">
                        <div class="formula-name">Mirror Formula</div>
                        <div class="formula-equation">1/f = 1/v + 1/u</div>
                        <div class="formula-unit">f, v, u in meters</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Lens Formula</div>
                        <div class="formula-equation">1/f = 1/v - 1/u</div>
                        <div class="formula-unit">f, v, u in meters</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Magnification (Mirror)</div>
                        <div class="formula-equation">m = -v/u = h'/h</div>
                        <div class="formula-unit">No unit</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Magnification (Lens)</div>
                        <div class="formula-equation">m = v/u = h'/h</div>
                        <div class="formula-unit">No unit</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Power of Lens</div>
                        <div class="formula-equation">P = 1/f</div>
                        <div class="formula-unit">Diopter (D)</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Snell's Law</div>
                        <div class="formula-equation">n = sin i / sin r</div>
                        <div class="formula-unit">No unit</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Refractive Index</div>
                        <div class="formula-equation">n = c / v</div>
                        <div class="formula-unit">No unit</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Radius of Curvature</div>
                        <div class="formula-equation">R = 2f</div>
                        <div class="formula-unit">Meter (m)</div>
                    </div>
                </div>

                <h3 style="color: var(--primary); margin: 50px 0 20px;">Chapter 2: Electricity</h3>
                <div class="formula-grid">
                    <div class="formula-card">
                        <div class="formula-name">Current</div>
                        <div class="formula-equation">I = Q / t</div>
                        <div class="formula-unit">Ampere (A)</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Potential Difference</div>
                        <div class="formula-equation">V = W / Q</div>
                        <div class="formula-unit">Volt (V)</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Ohm's Law</div>
                        <div class="formula-equation">V = I × R</div>
                        <div class="formula-unit">-</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Resistance</div>
                        <div class="formula-equation">R = ρL / A</div>
                        <div class="formula-unit">Ohm (Ω)</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Series Combination</div>
                        <div class="formula-equation">Rs = R₁ + R₂ + R₃...</div>
                        <div class="formula-unit">Ohm (Ω)</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Parallel Combination</div>
                        <div class="formula-equation">1/Rp = 1/R₁ + 1/R₂...</div>
                        <div class="formula-unit">Ohm (Ω)</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Electric Power</div>
                        <div class="formula-equation">P = VI = I²R = V²/R</div>
                        <div class="formula-unit">Watt (W)</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Heat Energy (Joule's)</div>
                        <div class="formula-equation">H = I²Rt</div>
                        <div class="formula-unit">Joule (J)</div>
                    </div>
                    <div class="formula-card">
                        <div class="formula-name">Commercial Energy</div>
                        <div class="formula-equation">E = P × t</div>
                        <div class="formula-unit">kWh (Unit)</div>
                    </div>
                </div>

                <div class="concept-box" style="margin-top: 40px;">
                    <h4>📝 Important Sign Conventions</h4>
                    <ul class="concept-list">
                        <li><strong>Mirrors:</strong> Distances measured from pole. Right = +ve, Left = -ve. Above principal axis = +ve, Below = -ve</li>
                        <li><strong>Lenses:</strong> Distances measured from optical centre. Object side = -ve, Image side = +ve</li>
                        <li><strong>Focal Length:</strong> Concave mirror/Convex lens = -ve, Convex mirror/Concave lens = +ve</li>
                        <li><strong>Magnification:</strong> -ve = real & inverted, +ve = virtual & erect</li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- ANIMATIONS SECTION -->
        <div id="animations" class="section">
            <div class="topic-card">
                <h2 class="topic-title">
                    <span class="topic-icon">🎬</span>
                    Interactive Animations
                </h2>

                <div class="expandable open">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>🌈 Light Dispersion Through Prism</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <div class="animation-container">
                                <canvas id="prismCanvas" width="600" height="400"></canvas>
                            </div>
                            <div class="concept-box">
                                <h4>What you're seeing:</h4>
                                <p>White light entering a prism splits into 7 colors (VIBGYOR). Red bends the least, violet bends the most. This is because different colors travel at different speeds in glass!</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>⚡ Ohm's Law - Water Flow Analogy</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <div class="animation-container">
                                <canvas id="ohmCanvas" width="600" height="400"></canvas>
                            </div>
                            <div class="concept-box">
                                <h4>What you're seeing:</h4>
                                <p>Think of voltage as water pressure, current as flow rate, and resistance as pipe narrowness. More pressure = more flow. Narrower pipe = less flow. That's Ohm's Law!</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>🧲 Magnetic Field Lines - Bar Magnet</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <div class="animation-container">
                                <canvas id="magnetCanvas" width="600" height="400"></canvas>
                            </div>
                            <div class="concept-box">
                                <h4>What you're seeing:</h4>
                                <p>Magnetic field lines flow from North (red) to South (blue) pole outside the magnet. They never intersect! The closer the lines, the stronger the magnetic field.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="expandable">
                    <div class="expand-header" onclick="toggleExpand(this)">
                        <h3>🔄 Electric Motor Rotation</h3>
                        <span class="expand-icon">▼</span>
                    </div>
                    <div class="expand-content">
                        <div class="expand-inner">
                            <div class="animation-container">
                                <canvas id="motorCanvas" width="600" height="400"></canvas>
                            </div>
                            <div class="concept-box">
                                <h4>What you're seeing:</h4>
                                <p>Current-carrying coil in a magnetic field experiences forces (Fleming's Left-Hand Rule). The forces create rotation. Split-ring commutator reverses current every half turn to keep rotation going!</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- QUIZ SECTION -->
        <div id="quiz" class="section">
            <div class="quiz-container">
                <div class="quiz-header">
                    <h2 style="font-family: 'Orbitron', sans-serif; color: var(--primary); margin-bottom: 10px;">📝 MCQ Challenge - 50 Questions</h2>
                    <div class="score-display">Score: <span id="score">0</span> / 50</div>
                    <div class="quiz-progress">
                        <div class="quiz-progress-bar" id="progressBar" style="width: 2%;"></div>
                    </div>
                    <p style="text-align: center; color: var(--text-dim);">Question <span id="currentQ">1</span> of 50</p>
                </div>

                <div id="quizContent"></div>

                <div class="quiz-controls">
                    <button class="btn btn-secondary" onclick="prevQuestion()">← Previous</button>
                    <button class="btn btn-primary" onclick="nextQuestion()">Next →</button>
                    <button class="btn btn-secondary" onclick="resetQuiz()">🔄 Reset Quiz</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Background Animation
        const bgCanvas = document.getElementById('bgCanvas');
        const bgCtx = bgCanvas.getContext('2d');
        bgCanvas.width = window.innerWidth;
        bgCanvas.height = window.innerHeight;

        const particles = [];
        for (let i = 0; i < 50; i++) {
            particles.push({
                x: Math.random() * bgCanvas.width,
                y: Math.random() * bgCanvas.height,
                vx: (Math.random() - 0.5) * 0.5,
                vy: (Math.random() - 0.5) * 0.5,
                radius: Math.random() * 2 + 1
            });
        }

        function animateBg() {
            bgCtx.fillStyle = 'rgba(10, 14, 39, 0.1)';
            bgCtx.fillRect(0, 0, bgCanvas.width, bgCanvas.height);

            particles.forEach(p => {
                p.x += p.vx;
                p.y += p.vy;

                if (p.x < 0 || p.x > bgCanvas.width) p.vx *= -1;
                if (p.y < 0 || p.y > bgCanvas.height) p.vy *= -1;

                bgCtx.beginPath();
                bgCtx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);
                bgCtx.fillStyle = '#00d9ff';
                bgCtx.fill();
            });

            // Draw connections
            particles.forEach((p1, i) => {
                particles.slice(i + 1).forEach(p2 => {
                    const dx = p1.x - p2.x;
                    const dy = p1.y - p2.y;
                    const dist = Math.sqrt(dx * dx + dy * dy);

                    if (dist < 150) {
                        bgCtx.beginPath();
                        bgCtx.moveTo(p1.x, p1.y);
                        bgCtx.lineTo(p2.x, p2.y);
                        bgCtx.strokeStyle = `rgba(0, 217, 255, ${1 - dist / 150})`;
                        bgCtx.lineWidth = 0.5;
                        bgCtx.stroke();
                    }
                });
            });

            requestAnimationFrame(animateBg);
        }
        animateBg();

        window.addEventListener('resize', () => {
            bgCanvas.width = window.innerWidth;
            bgCanvas.height = window.innerHeight;
        });

        // Navigation
        function switchSection(sectionId) {
            document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
            document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
            
            document.getElementById(sectionId).classList.add('active');
            event.currentTarget.classList.add('active');

            // Start animations when switching to animations section
            if (sectionId === 'animations') {
                setTimeout(() => {
                    initPrismAnimation();
                    initOhmAnimation();
                    initMagnetAnimation();
                    initMotorAnimation();
                }, 100);
            }
        }

        // Expandable sections
        function toggleExpand(header) {
            const expandable = header.parentElement;
            expandable.classList.toggle('open');
        }

        // PRISM ANIMATION
        function initPrismAnimation() {
            const canvas = document.getElementById('prismCanvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            
            let angle = 0;
            const colors = [
                { name: 'Red', color: '#ff0000', bend: 1.514 },
                { name: 'Orange', color: '#ff7f00', bend: 1.517 },
                { name: 'Yellow', color: '#ffff00', bend: 1.519 },
                { name: 'Green', color: '#00ff00', bend: 1.521 },
                { name: 'Blue', color: '#0000ff', bend: 1.524 },
                { name: 'Indigo', color: '#4b0082', bend: 1.527 },
                { name: 'Violet', color: '#9400d3', bend: 1.530 }
            ];

            function animate() {
                ctx.fillStyle = 'rgba(0, 0, 0, 0.8)';
                ctx.fillRect(0, 0, canvas.width, canvas.height);

                // Draw prism
                ctx.beginPath();
                ctx.moveTo(250, 150);
                ctx.lineTo(350, 250);
                ctx.lineTo(250, 350);
                ctx.closePath();
                ctx.fillStyle = 'rgba(200, 200, 255, 0.3)';
                ctx.fill();
                ctx.strokeStyle = '#00d9ff';
                ctx.lineWidth = 2;
                ctx.stroke();

                // White light beam
                ctx.beginPath();
                ctx.moveTo(50, 250);
                ctx.lineTo(250, 250);
                ctx.strokeStyle = '#ffffff';
                ctx.lineWidth = 4;
                ctx.stroke();

                // Dispersed colors
                colors.forEach((c, i) => {
                    const bendAngle = (c.bend - 1.514) * 30;
                    const yOffset = (i - 3) * 8;
                    
                    ctx.beginPath();
                    ctx.moveTo(250, 250 + yOffset);
                    ctx.lineTo(500, 250 + yOffset + bendAngle);
                    ctx.strokeStyle = c.color;
                    ctx.lineWidth = 3;
                    ctx.stroke();

                    // Label
                    ctx.fillStyle = c.color;
                    ctx.font = '12px Inter';
                    ctx.fillText(c.name, 510, 254 + yOffset + bendAngle);
                });

                angle += 0.02;
                requestAnimationFrame(animate);
            }
            animate();
        }

        // OHM'S LAW ANIMATION
        function initOhmAnimation() {
            const canvas = document.getElementById('ohmCanvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            
            let flowOffset = 0;
            const particles = [];
            for (let i = 0; i < 20; i++) {
                particles.push({
                    x: Math.random() * 200,
                    speed: 2
                });
            }

            function animate() {
                ctx.fillStyle = 'rgba(0, 0, 0, 0.8)';
                ctx.fillRect(0, 0, canvas.width, canvas.height);

                // Pipe (resistor)
                ctx.fillStyle = '#555';
                ctx.fillRect(100, 180, 400, 40);
                ctx.fillStyle = '#333';
                ctx.fillRect(250, 160, 100, 80);

                // Labels
                ctx.fillStyle = '#00d9ff';
                ctx.font = 'bold 16px Inter';
                ctx.fillText('VOLTAGE (Pressure)', 20, 170);
                ctx.fillText('CURRENT (Flow)', 100, 140);
                ctx.fillText('RESISTANCE', 250, 150);

                // Water particles (current)
                particles.forEach(p => {
                    p.x += p.speed;
                    if (p.x > 500) p.x = 100;

                    // Slow down in resistance area
                    if (p.x > 250 && p.x < 350) {
                        ctx.fillStyle = '#ff006e';
                    } else {
                        ctx.fillStyle = '#00d9ff';
                    }
                    
                    ctx.beginPath();
                    ctx.arc(p.x, 200, 4, 0, Math.PI * 2);
                    ctx.fill();
                });

                // Formula
                ctx.fillStyle = '#06ffa5';
                ctx.font = 'bold 24px Fira Code';
                ctx.fillText('V = I × R', 220, 320);

                requestAnimationFrame(animate);
            }
            animate();
        }

        // MAGNET ANIMATION
        function initMagnetAnimation() {
            const canvas = document.getElementById('magnetCanvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            
            function drawFieldLine(startAngle, endAngle, radius) {
                ctx.beginPath();
                ctx.arc(300, 200, radius, startAngle * Math.PI / 180, endAngle * Math.PI / 180);
                ctx.strokeStyle = 'rgba(0, 217, 255, 0.4)';
                ctx.lineWidth = 1;
                ctx.stroke();

                // Arrow
                const arrowAngle = (startAngle + endAngle) / 2 * Math.PI / 180;
                const arrowX = 300 + radius * Math.cos(arrowAngle);
                const arrowY = 200 + radius * Math.sin(arrowAngle);
                
                ctx.beginPath();
                ctx.moveTo(arrowX, arrowY);
                ctx.lineTo(arrowX - 5, arrowY - 5);
                ctx.moveTo(arrowX, arrowY);
                ctx.lineTo(arrowX - 5, arrowY + 5);
                ctx.stroke();
            }

            function animate() {
                ctx.fillStyle = 'rgba(0, 0, 0, 0.8)';
                ctx.fillRect(0, 0, canvas.width, canvas.height);

                // Bar magnet
                // North pole (red)
                ctx.fillStyle = '#ff0000';
                ctx.fillRect(200, 175, 100, 50);
                ctx.fillStyle = '#fff';
                ctx.font = 'bold 20px Inter';
                ctx.fillText('N', 240, 207);

                // South pole (blue)
                ctx.fillStyle = '#0000ff';
                ctx.fillRect(300, 175, 100, 50);
                ctx.fillStyle = '#fff';
                ctx.fillText('S', 340, 207);

                // Field lines
                for (let i = 0; i < 8; i++) {
                    drawFieldLine(-90 + i * 22.5, 90 - i * 22.5, 80 + i * 15);
                }

                requestAnimationFrame(animate);
            }
            animate();
        }

        // MOTOR ANIMATION
        function initMotorAnimation() {
            const canvas = document.getElementById('motorCanvas');
            if (!canvas) return;
            const ctx = canvas.getContext('2d');
            
            let rotation = 0;

            function animate() {
                ctx.fillStyle = 'rgba(0, 0, 0, 0.8)';
                ctx.fillRect(0, 0, canvas.width, canvas.height);

                // Magnets
                ctx.fillStyle = '#ff0000';
                ctx.fillRect(150, 100, 50, 200);
                ctx.fillStyle = '#fff';
                ctx.font = 'bold 24px Inter';
                ctx.fillText('N', 165, 210);

                ctx.fillStyle = '#0000ff';
                ctx.fillRect(400, 100, 50, 200);
                ctx.fillStyle = '#fff';
                ctx.fillText('S', 415, 210);

                // Rotating coil
                ctx.save();
                ctx.translate(300, 200);
                ctx.rotate(rotation);

                // Coil
                ctx.strokeStyle = '#00d9ff';
                ctx.lineWidth = 4;
                ctx.strokeRect(-60, -40, 120, 80);

                // Current direction
                ctx.fillStyle = '#06ffa5';
                ctx.font = '20px Inter';
                ctx.fillText('⊗', -50, -5); // Into page
                ctx.fillText('⊙', 40, -5);  // Out of page

                ctx.restore();

                // Labels
                ctx.fillStyle = '#00d9ff';
                ctx.font = '14px Inter';
                ctx.fillText('Current causes rotation', 200, 350);
                ctx.fillText('Fleming\'s Left-Hand Rule', 200, 370);

                rotation += 0.02;
                requestAnimationFrame(animate);
            }
            animate();
        }

        // MCQ QUIZ DATA
        const quizData = [
            // Light Questions (15)
            { q: "What is the SI unit of power of a lens?", options: ["Watt", "Diopter", "Meter", "Joule"], correct: 1, explanation: "The power of a lens is measured in Diopters (D). It's the reciprocal of focal length in meters: P = 1/f." },
            { q: "A concave mirror forms a real, inverted, same-sized image when object is placed at:", options: ["Focus F", "Centre C", "Between F and C", "Beyond C"], correct: 1, explanation: "When object is at Centre of Curvature (C), the image forms at C itself with same size, real and inverted." },
            { q: "The focal length of a convex lens is 20 cm. Its power is:", options: ["0.5 D", "5 D", "0.05 D", "50 D"], correct: 1, explanation: "P = 1/f = 1/0.2m = 5 Diopters. Remember to convert cm to meters!" },
            { q: "Which color of light bends the MOST when passing through a prism?", options: ["Red", "Yellow", "Green", "Violet"], correct: 3, explanation: "Violet has the shortest wavelength and highest refractive index, so it bends the most (maximum deviation)." },
            { q: "The refractive index of glass with respect to air is 1.5. What does this mean?", options: ["Light travels 1.5 times slower in glass", "Light travels 1.5 times faster in glass", "Glass is 1.5 times denser", "None of these"], correct: 0, explanation: "n = c/v. If n = 1.5, then speed in glass = c/1.5, meaning light travels slower in glass." },
            { q: "For a concave mirror, if object is between F and P, the image is:", options: ["Real and inverted", "Virtual and erect", "No image forms", "At infinity"], correct: 1, explanation: "Object between Focus and Pole gives Virtual, Erect, and Magnified image behind the mirror." },
            { q: "The mirror formula is:", options: ["1/f = 1/v + 1/u", "1/f = 1/v - 1/u", "f = v + u", "f = v - u"], correct: 0, explanation: "Mirror formula: 1/f = 1/v + 1/u, where f=focal length, v=image distance, u=object distance." },
            { q: "A convex lens of focal length 10 cm forms an image at 20 cm. Object distance is:", options: ["-20 cm", "20 cm", "-6.67 cm", "6.67 cm"], correct: 0, explanation: "Using lens formula: 1/f = 1/v - 1/u → 1/10 = 1/20 - 1/u → u = -20 cm (negative as per sign convention)." },
            { q: "Magnification of -2 means:", options: ["Image is virtual and 2× magnified", "Image is real, inverted, 2× magnified", "Image is diminished", "No image"], correct: 1, explanation: "Negative magnification means real and inverted image. Value of 2 means image is 2× the object size." },
            { q: "Total internal reflection occurs when light travels from:", options: ["Denser to rarer medium", "Rarer to denser medium", "Same medium", "Vacuum to air"], correct: 0, explanation: "Total internal reflection happens when light goes from denser (like glass) to rarer (like air) medium at angle greater than critical angle." },
            { q: "Which lens is used to correct myopia (short-sightedness)?", options: ["Convex lens", "Concave lens", "Cylindrical lens", "Bifocal lens"], correct: 1, explanation: "Concave lens diverges light rays, helping to form image on retina for short-sighted people." },
            { q: "If R = 20 cm for a concave mirror, focal length is:", options: ["40 cm", "20 cm", "10 cm", "5 cm"], correct: 2, explanation: "f = R/2 = 20/2 = 10 cm. Focal length is always half of radius of curvature." },
            { q: "The angle of incidence is 30°. Angle of reflection will be:", options: ["30°", "60°", "90°", "0°"], correct: 0, explanation: "According to Law of Reflection: Angle of incidence = Angle of reflection. So both are 30°." },
            { q: "A ray of light strikes a plane mirror at 40° to the mirror surface. Angle of reflection is:", options: ["40°", "50°", "90°", "80°"], correct: 1, explanation: "Angle with surface = 40°, so angle with normal = 90° - 40° = 50°. Angle of reflection = 50°." },
            { q: "Dispersion of white light occurs because:", options: ["Different colors have different wavelengths", "Prism is colored", "Light is too bright", "None"], correct: 0, explanation: "Different wavelengths (colors) travel at different speeds in glass, causing different amounts of bending." },

            // Electricity Questions (20)
            { q: "Ohm's Law states that V is proportional to I when:", options: ["Temperature varies", "Resistance is constant", "Current varies", "All of these"], correct: 1, explanation: "Ohm's Law (V = IR) is valid only when temperature and thus resistance remains constant." },
            { q: "The SI unit of electric current is:", options: ["Volt", "Ampere", "Ohm", "Watt"], correct: 1, explanation: "Electric current is measured in Amperes (A). 1 Ampere = 1 Coulomb/second." },
            { q: "Three resistors 2Ω, 3Ω, 4Ω are connected in series. Total resistance is:", options: ["9Ω", "0.92Ω", "1.08Ω", "24Ω"], correct: 0, explanation: "In series: Rs = R₁ + R₂ + R₃ = 2 + 3 + 4 = 9Ω." },
            { q: "Two resistors 6Ω and 3Ω are in parallel. Equivalent resistance is:", options: ["9Ω", "2Ω", "4.5Ω", "18Ω"], correct: 1, explanation: "1/Rp = 1/6 + 1/3 = 1/6 + 2/6 = 3/6 = 1/2. So Rp = 2Ω." },
            { q: "Power consumed by a device is 100W at 220V. Current drawn is:", options: ["0.45 A", "22000 A", "2.2 A", "320 A"], correct: 0, explanation: "P = VI, so I = P/V = 100/220 = 0.45 A approximately." },
            { q: "Joule's Law of Heating is given by:", options: ["H = VIt", "H = I²Rt", "H = V²t/R", "All of these"], correct: 3, explanation: "All three formulas are correct: H = I²Rt = VIt = V²t/R (using V = IR)." },
            { q: "1 kWh equals:", options: ["3.6 × 10⁶ J", "1000 J", "3600 J", "1 J"], correct: 0, explanation: "1 kWh = 1000 W × 3600 s = 3,600,000 J = 3.6 × 10⁶ J." },
            { q: "Tungsten is used in bulb filaments because:", options: ["It's cheap", "High melting point", "Low resistance", "It's colorful"], correct: 1, explanation: "Tungsten has very high melting point (3422°C), so it doesn't melt when heated to produce light." },
            { q: "Nichrome is used in heaters because it has:", options: ["Low resistance", "High resistance", "No resistance", "Variable resistance"], correct: 1, explanation: "High resistance produces more heat (H = I²Rt). Nichrome also has high melting point and doesn't oxidize." },
            { q: "What happens to total resistance when more resistors are added in series?", options: ["Increases", "Decreases", "Remains same", "Becomes zero"], correct: 0, explanation: "In series, resistances add up: Rs = R₁ + R₂ + R₃... Total resistance increases." },
            { q: "What happens to total resistance when more resistors are added in parallel?", options: ["Increases", "Decreases", "Remains same", "Becomes infinite"], correct: 1, explanation: "In parallel, more paths for current. Total resistance decreases: 1/Rp = 1/R₁ + 1/R₂ + ..." },
            { q: "A 60W, 220V bulb draws a current of:", options: ["0.27 A", "13200 A", "3.67 A", "280 A"], correct: 0, explanation: "I = P/V = 60/220 = 0.27 A approximately." },
            { q: "If voltage is doubled and resistance is halved, current becomes:", options: ["Same", "Double", "Four times", "Half"], correct: 2, explanation: "I = V/R. New I = 2V/(R/2) = 4V/R = 4 times original current." },
            { q: "The resistance of a conductor is directly proportional to:", options: ["Its area", "Its length", "Its volume", "Its mass"], correct: 1, explanation: "R = ρL/A. Resistance is directly proportional to length (L) and inversely proportional to area (A)." },
            { q: "What is the commercial unit of electrical energy?", options: ["Joule", "Watt", "kWh", "Volt"], correct: 2, explanation: "Commercial unit is kilowatt-hour (kWh), also called 'Unit'. 1 Unit = 1 kWh = 3.6 × 10⁶ J." },
            { q: "A heater draws 10A current at 220V for 2 hours. Energy consumed is:", options: ["4.4 kWh", "2.2 kWh", "22 kWh", "0.44 kWh"], correct: 0, explanation: "E = VIt = 220 × 10 × 2 = 4400 Wh = 4.4 kWh." },
            { q: "In household wiring, appliances are connected in:", options: ["Series", "Parallel", "Both", "Neither"], correct: 1, explanation: "Parallel connection ensures all appliances get same voltage (220V) and work independently." },
            { q: "The V-I graph for an ohmic conductor is:", options: ["Straight line through origin", "Parabola", "Hyperbola", "Curve"], correct: 0, explanation: "Ohmic conductors follow V = IR. Graph is a straight line through origin with slope = R." },
            { q: "Power of a device is 1000W. Energy used in 5 hours:", options: ["5000 J", "5 kWh", "5000 kWh", "1 kWh"], correct: 1, explanation: "E = Pt = 1000W × 5h = 5000 Wh = 5 kWh = 5 Units." },
            { q: "Fuse wire is made of material with:", options: ["High melting point", "Low melting point", "High resistance only", "Low resistance only"], correct: 1, explanation: "Fuse wire has low melting point so it melts quickly during overload, breaking the circuit and preventing damage." },

            // Magnetism Questions (15)
            { q: "Magnetic field lines from a bar magnet:", options: ["Form closed loops", "Start at North, end nowhere", "Start at South", "Are straight"], correct: 0, explanation: "Magnetic field lines always form closed loops - from North to South outside, and South to North inside the magnet." },
            { q: "Fleming's Left-Hand Rule is used to find:", options: ["Current direction", "Magnetic field direction", "Force direction", "All of these"], correct: 2, explanation: "Fleming's Left-Hand Rule finds the direction of FORCE on a current-carrying conductor in a magnetic field." },
            { q: "Right-Hand Thumb Rule gives direction of:", options: ["Current only", "Magnetic field only", "Both current and field", "Force"], correct: 2, explanation: "Thumb = current direction, Curled fingers = magnetic field direction around a straight conductor." },
            { q: "Electric motor converts:", options: ["Mechanical to electrical", "Electrical to mechanical", "Heat to electrical", "Light to electrical"], correct: 1, explanation: "Electric motor uses magnetic force to convert electrical energy into mechanical (rotational) energy." },
            { q: "The function of split-ring commutator in motor is:", options: ["To increase current", "To reverse current direction", "To increase speed", "To decrease resistance"], correct: 1, explanation: "Split-ring commutator reverses current direction every half rotation, maintaining continuous rotation in same direction." },
            { q: "Magnetic field inside a solenoid is:", options: ["Zero", "Uniform", "Non-uniform", "Infinite"], correct: 1, explanation: "Inside a long solenoid, magnetic field lines are parallel and equally spaced, indicating uniform field." },
            { q: "The device used for producing electric current is:", options: ["Motor", "Generator", "Heater", "Fuse"], correct: 1, explanation: "Generator (or dynamo) converts mechanical energy into electrical energy using electromagnetic induction." },
            { q: "Domestic electric supply in India is:", options: ["220V DC", "220V AC", "110V AC", "440V DC"], correct: 1, explanation: "India uses 220V Alternating Current (AC) at 50 Hz frequency for domestic supply." },
            { q: "The color of live wire in domestic wiring is:", options: ["Green", "Black", "Red/Brown", "Blue"], correct: 2, explanation: "Live wire is Red or Brown colored (carries 220V), Neutral is Black/Blue, Earth is Green/Yellow." },
            { q: "Fuse is connected to:", options: ["Live wire", "Neutral wire", "Earth wire", "Any wire"], correct: 0, explanation: "Fuse is always connected in series with Live wire to break circuit during overload." },
            { q: "AC current changes direction:", options: ["Once per second", "100 times/sec", "50 times/sec", "Never"], correct: 1, explanation: "In India, AC has frequency 50 Hz = 50 cycles/second. Each cycle has 2 direction changes = 100 changes/second." },
            { q: "Earth wire is used for:", options: ["Completing circuit", "Safety", "Increasing current", "Reducing voltage"], correct: 1, explanation: "Earth wire (Green/Yellow) provides safety by directing leakage current to ground, preventing electric shock." },
            { q: "When current through a wire increases, magnetic field:", options: ["Decreases", "Increases", "Remains same", "Becomes zero"], correct: 1, explanation: "Magnetic field strength is directly proportional to current. More current = stronger magnetic field." },
            { q: "Magnetic field lines:", options: ["Can intersect", "Never intersect", "Sometimes intersect", "Always intersect"], correct: 1, explanation: "Field lines never intersect because at any point, magnetic field has only one direction." },
            { q: "An electromagnet is made of:", options: ["Permanent magnet", "Current-carrying coil", "Iron bar", "Copper wire"], correct: 1, explanation: "Electromagnet is a current-carrying coil (solenoid), often with iron core to strengthen the magnetic field." }
        ];

        let currentQuestion = 0;
        let score = 0;
        let userAnswers = new Array(quizData.length).fill(null);

        function displayQuestion() {
            const q = quizData[currentQuestion];
            const content = document.getElementById('quizContent');
            
            content.innerHTML = `
                <div class="question-card">
                    <div class="question-text"><strong>Q${currentQuestion + 1}.</strong> ${q.q}</div>
                    <div class="options">
                        ${q.options.map((opt, i) => `
                            <div class="option ${userAnswers[currentQuestion] === i ? 'selected' : ''} 
                                 ${userAnswers[currentQuestion] !== null ? (i === q.correct ? 'correct' : (userAnswers[currentQuestion] === i ? 'incorrect' : '')) : ''}"
                                 onclick="selectAnswer(${i})">
                                <div class="option-label">${String.fromCharCode(65 + i)}</div>
                                <div>${opt}</div>
                            </div>
                        `).join('')}
                    </div>
                    <div class="explanation ${userAnswers[currentQuestion] !== null ? 'show' : ''}">
                        <div class="explanation-title">💡 Explanation:</div>
                        <div>${q.explanation}</div>
                    </div>
                </div>
            `;

            document.getElementById('currentQ').textContent = currentQuestion + 1;
            updateProgress();
        }

        function selectAnswer(answerIndex) {
            if (userAnswers[currentQuestion] !== null) return; // Already answered
            
            userAnswers[currentQuestion] = answerIndex;
            if (answerIndex === quizData[currentQuestion].correct) {
                score++;
                document.getElementById('score').textContent = score;
            }
            displayQuestion();
        }

        function nextQuestion() {
            if (currentQuestion < quizData.length - 1) {
                currentQuestion++;
                displayQuestion();
            }
        }

        function prevQuestion() {
            if (currentQuestion > 0) {
                currentQuestion--;
                displayQuestion();
            }
        }

        function updateProgress() {
            const progress = ((currentQuestion + 1) / quizData.length) * 100;
            document.getElementById('progressBar').style.width = progress + '%';
        }

        function resetQuiz() {
            if (confirm('Are you sure you want to reset the quiz? All progress will be lost.')) {
                currentQuestion = 0;
                score = 0;
                userAnswers = new Array(quizData.length).fill(null);
                document.getElementById('score').textContent = score;
                displayQuestion();
            }
        }

        // Initialize quiz
        displayQuestion();
    </script>
</body>
</html>
