---
layout: post
title: "Δώσε Δεδομένα - Πάρε Αποτελέσματα"
description: "Διαδραστική εφαρμογή για ανάλυση πειραματικών δεδομένων Φυσικής"
category: Εφαρμογή
tags: [Εργαστήριο]

---

# Εφαρμογή Ανάλυσης Πειραματικών Δεδομένων

Διαδραστική εφαρμογή για την ανάλυση δεδομένων από πειράματα Φυσικής με υποστήριξη γραμμικής προσαρμογής και μετασχηματισμού X².

## Χαρακτηριστικά

- ✅ Εισαγωγή ζευγαριών δεδομένων με υποστήριξη επιστημονικής σημειογραφίας (π.χ. 1.6e-19)
- ✅ Υποστήριξη δυνάμεων του 10 στις μονάδες (π.χ. `10^14 Hz`) — εισάγετε μόνο τον αριθμό, η δύναμη υπολογίζεται αυτόματα
- ✅ Γραφικές παραστάσεις με LaTeX labels στους άξονες και απλούς αριθμούς στις κλίμακες
- ✅ Γραμμική προσαρμογή με τη μέθοδο ελαχίστων τετραγώνων
- ✅ Αυτόματος μετασχηματισμός σε X² για μη γραμμικές σχέσεις
- ✅ Αποτελέσματα με τα σύμβολα των φυσικών μεγεθών του χρήστη (π.χ. `f = a·λ + b`)
- ✅ Λειτουργία πλήρους οθόνης
- ✅ Responsive design για όλες τις συσκευές

---

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

<style>
    #physics-app-container * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }

    #physics-app-container {
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        min-height: 100vh;
        padding: 20px;
        overflow-x: hidden;
        margin: -20px;
    }

    #physics-app-container .app-container {
        max-width: 900px;
        margin: 0 auto;
        background: white;
        border-radius: 20px;
        box-shadow: 0 20px 60px rgba(0,0,0,0.3);
        padding: 40px;
    }

    #physics-app-container h1.app-title {
        color: #667eea;
        text-align: center;
        margin-bottom: 30px;
        font-size: 2em;
    }

    #physics-app-container .step {
        display: none;
    }

    #physics-app-container .step.active {
        display: block;
        animation: fadeIn 0.5s;
    }

    @keyframes fadeIn {
        from { opacity: 0; transform: translateY(20px); }
        to { opacity: 1; transform: translateY(0); }
    }

    #physics-app-container .form-group {
        margin-bottom: 20px;
    }

    #physics-app-container label {
        display: block;
        margin-bottom: 8px;
        color: #333;
        font-weight: 600;
    }

    #physics-app-container input[type="number"],
    #physics-app-container input[type="text"] {
        width: 100%;
        padding: 12px;
        border: 2px solid #e0e0e0;
        border-radius: 8px;
        font-size: 16px;
        transition: border-color 0.3s;
    }

    #physics-app-container input[type="number"]:focus,
    #physics-app-container input[type="text"]:focus {
        outline: none;
        border-color: #667eea;
    }

    #physics-app-container button {
        background: #667eea;
        color: white;
        border: none;
        padding: 12px 30px;
        border-radius: 8px;
        font-size: 16px;
        font-weight: 600;
        cursor: pointer;
        transition: all 0.3s;
        margin-right: 10px;
    }

    #physics-app-container button:hover {
        background: #5568d3;
        transform: translateY(-2px);
        box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
    }

    #physics-app-container button.secondary {
        background: #95a5a6;
    }

    #physics-app-container button.secondary:hover {
        background: #7f8c8d;
    }

    #physics-app-container button.danger {
        background: #e74c3c;
    }

    #physics-app-container button.danger:hover {
        background: #c0392b;
    }

    #physics-app-container button.success {
        background: #27ae60;
    }

    #physics-app-container button.success:hover {
        background: #229954;
    }

    #physics-app-container table {
        width: 100%;
        border-collapse: collapse;
        margin: 20px 0;
    }

    #physics-app-container th, #physics-app-container td {
        padding: 12px;
        border: 1px solid #ddd;
        text-align: center;
    }

    #physics-app-container th {
        background: #667eea;
        color: white;
        font-weight: 600;
    }

    #physics-app-container td input {
        width: 100%;
        padding: 8px;
        border: 1px solid #ddd;
        border-radius: 4px;
        text-align: center;
    }

    #physics-app-container .chart-container {
        position: relative;
        height: 400px;
        margin: 30px 0;
        padding-bottom: 48px;
        padding-left: 48px;
    }

    #physics-app-container .result-box {
        background: #f8f9fa;
        border-left: 4px solid #667eea;
        padding: 20px;
        margin: 20px 0;
        border-radius: 8px;
    }

    #physics-app-container .result-box h3 {
        color: #667eea;
        margin-bottom: 10px;
    }

    #physics-app-container .result-box p {
        font-size: 18px;
        color: #333;
        margin: 5px 0;
    }

    #physics-app-container .button-group {
        display: flex;
        gap: 10px;
        flex-wrap: wrap;
        margin-top: 20px;
    }

    #physics-app-container .question-box {
        background: #fff3cd;
        border: 2px solid #ffc107;
        padding: 20px;
        margin: 20px 0;
        border-radius: 8px;
        text-align: center;
    }

    #physics-app-container .question-box h3 {
        color: #856404;
        margin-bottom: 15px;
    }

    #physics-app-container .info-box {
        background: #d1ecf1;
        border: 2px solid #0c5460;
        padding: 15px;
        margin: 15px 0;
        border-radius: 8px;
        color: #0c5460;
    }

    #physics-app-container .fullscreen-btn {
        position: fixed;
        top: 20px;
        right: 20px;
        background: rgba(102, 126, 234, 0.9);
        color: white;
        border: none;
        width: 50px;
        height: 50px;
        border-radius: 50%;
        cursor: pointer;
        font-size: 20px;
        box-shadow: 0 4px 15px rgba(0,0,0,0.3);
        z-index: 1000;
        transition: all 0.3s;
    }

    #physics-app-container .fullscreen-btn:hover {
        background: rgba(85, 104, 211, 1);
        transform: scale(1.1);
    }

    #physics-app-container .social-buttons {
        position: fixed;
        bottom: 30px;
        right: 30px;
        display: flex;
        flex-direction: column;
        gap: 15px;
        z-index: 1000;
    }

    #physics-app-container .social-btn {
        width: 50px;
        height: 50px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        color: white;
        text-decoration: none;
        font-size: 24px;
        box-shadow: 0 4px 15px rgba(0,0,0,0.3);
        transition: all 0.3s;
        cursor: pointer;
    }

    #physics-app-container .social-btn:hover {
        transform: translateY(-5px) scale(1.1);
        box-shadow: 0 8px 25px rgba(0,0,0,0.4);
    }

    #physics-app-container .social-btn.github    { background: #333; }
    #physics-app-container .social-btn.facebook  { background: #3b5998; }
    #physics-app-container .social-btn.twitter   { background: #1DA1F2; }
    #physics-app-container .social-btn.linkedin  { background: #0077B5; }
    #physics-app-container .social-btn.youtube   { background: #FF0000; }
    #physics-app-container .social-btn.wordpress { background: #21759B; }
    #physics-app-container .social-btn.tumblr    { background: #35465C; }

    body.fullscreen-mode #physics-app-container {
        margin: 0;
        padding: 0;
    }

    body.fullscreen-mode #physics-app-container .app-container {
        max-width: 100%;
        height: 100vh;
        border-radius: 0;
        overflow-y: auto;
    }

    /* HTML axis labels rendered with MathJax */
    #physics-app-container .axis-label-html {
        position: absolute;
        font-size: 15px;
        font-weight: bold;
        color: #333;
        white-space: nowrap;
    }

    #physics-app-container .axis-label-x {
        bottom: 4px;
        left: calc(50% + 24px);
        transform: translateX(-50%);
        text-align: center;
    }

    #physics-app-container .axis-label-y {
        top: calc(50% - 24px);
        left: 22px;
        transform: translate(-50%, -50%) rotate(-90deg);
        transform-origin: center center;
        text-align: center;
    }

    @media (max-width: 600px) {
        #physics-app-container .app-container {
            padding: 20px;
        }

        #physics-app-container h1.app-title {
            font-size: 1.5em;
        }

        #physics-app-container .button-group {
            flex-direction: column;
        }

        #physics-app-container button {
            width: 100%;
            margin-right: 0;
            margin-bottom: 10px;
        }

        #physics-app-container .social-buttons {
            bottom: 20px;
            right: 20px;
            gap: 10px;
        }

        #physics-app-container .social-btn {
            width: 45px;
            height: 45px;
            font-size: 20px;
        }

        #physics-app-container .fullscreen-btn {
            top: 10px;
            right: 10px;
            width: 45px;
            height: 45px;
        }
    }
    #physics-app-container sup { font-size: 0.75em; line-height: 0; }
</style>

<div id="physics-app-container">
    <button class="fullscreen-btn" onclick="toggleFullscreenApp()" title="Πλήρης Οθόνη">
        <i class="fas fa-expand"></i>
    </button>

    <div class="social-buttons">
        <a href="https://github.com/4stem" target="_blank" class="social-btn github" title="GitHub - Panagiotis Petridis">
            <i class="fab fa-github"></i>
        </a>
        <a href="https://www.facebook.com/papetridis" target="_blank" class="social-btn facebook" title="Facebook - Panagiotis Petridis">
            <i class="fab fa-facebook-f"></i>
        </a>
        <a href="https://www.twitter.com/Petridis_P" target="_blank" class="social-btn twitter" title="Twitter - @Petridis_P">
            <i class="fab fa-twitter"></i>
        </a>
        <a href="http://www.linkedin.com/pub/panagiotis-petridis/42/840/516" target="_blank" class="social-btn linkedin" title="LinkedIn - Panagiotis Petridis">
            <i class="fab fa-linkedin-in"></i>
        </a>
        <a href="https://www.youtube.com/channel/UC0nvnxsK6_cBOFiM19tG0TA" target="_blank" class="social-btn youtube" title="YouTube Channel">
            <i class="fab fa-youtube"></i>
        </a>
        <a href="http://petridis.wordpress.com/" target="_blank" class="social-btn wordpress" title="WordPress Blog">
            <i class="fab fa-wordpress"></i>
        </a>
        <a href="http://28lykeio.tumblr.com/" target="_blank" class="social-btn tumblr" title="28ο Λύκειο - Tumblr">
            <i class="fab fa-tumblr"></i>
        </a>
    </div>

    <div class="app-container">
        <h1 class="app-title">📊 Δώσε Δεδομένα - Πάρε Αποτελέσματα</h1>

        <!-- Βήμα 1 -->
        <div id="step1" class="step active">
            <div class="form-group">
                <label for="numPairs">Πόσα ζευγάρια τιμών θα εισάγετε;</label>
                <input type="number" id="numPairs" min="2" placeholder="π.χ. 5">
            </div>
            <button onclick="goToStep2()">Επόμενο →</button>
        </div>

        <!-- Βήμα 2 -->
        <div id="step2" class="step">
            <div class="form-group">
                <label for="xLabel">Σύμβολο φυσικού μεγέθους άξονα X:</label>
                <input type="text" id="xLabel" placeholder="π.χ. t">
            </div>
            <div class="form-group">
                <label for="xUnit">Μονάδα μέτρησης άξονα X:</label>
                <input type="text" id="xUnit" placeholder="π.χ. s, m^2, 10^25 Hz">
            </div>
            <div class="form-group">
                <label for="yLabel">Σύμβολο φυσικού μεγέθους άξονα Y:</label>
                <input type="text" id="yLabel" placeholder="π.χ. x">
            </div>
            <div class="form-group">
                <label for="yUnit">Μονάδα μέτρησης άξονα Y:</label>
                <input type="text" id="yUnit" placeholder="π.χ. m, m/s^2, 10^-3 kg">
            </div>
            <div class="form-group">
                <label style="display:flex; align-items:center; gap:10px; cursor:pointer;">
                    <input type="checkbox" id="italicLabels" checked style="width:auto;">
                    Πλάγια γραμματοσειρά για τα σύμβολα των φυσικών μεγεθών
                </label>
            </div>
            <div class="button-group">
                <button class="secondary" onclick="goToStep1()">← Πίσω</button>
                <button onclick="goToStep3()">Επόμενο →</button>
            </div>
        </div>

        <!-- Βήμα 3 -->
        <div id="step3" class="step">
            <h3>Εισαγωγή Δεδομένων</h3>
            <div class="info-box">
                <strong>💡 Συμβουλή:</strong> Για δυνάμεις του 10, χρησιμοποιήστε:
                <code>1.6e-19</code> για 1.6×10⁻¹⁹<br>
                <strong>📌 Σημείωση:</strong> Η δύναμη του 10 που έβαλες στη μονάδα (π.χ. <code>10^25 Hz</code>) προστίθεται αυτόματα.
                Γράψε εδώ μόνο τον αριθμό που είναι μπροστά της, π.χ. <code>3.5</code> για 3.5×10²⁵ Hz.<br>
                <strong>📐 Εκθέτες στις μονάδες.</strong> Γράψτε τους με το σύμβολο ^ (π.χ. <code>m^2</code> για τετραγωνικά μέτρα, <code>m/s^2</code> για την επιτάχυνση, <code>10^3 m^2</code> αν θέλετε και δύναμη του 10).
            </div>
            <div id="dataTable"></div>
            <div class="button-group">
                <button class="secondary" onclick="goToStep2()">← Πίσω</button>
                <button onclick="goToStep4()">Επαλήθευση →</button>
            </div>
        </div>

        <!-- Βήμα 4 -->
        <div id="step4" class="step">
            <h3>Επαλήθευση Δεδομένων</h3>
            <div id="verificationTable"></div>
            <div class="button-group">
                <button class="danger" onclick="restartApp()">❌ Λάθος - Ξεκίνα από την αρχή</button>
                <button onclick="goToStep5()">✓ Σωστά - Συνέχεια</button>
            </div>
        </div>

        <!-- Βήμα 5 -->
        <div id="step5" class="step">
            <h3>Γραφική Παράσταση</h3>
            <div class="chart-container" id="chart-container-main">
                <canvas id="myChart"></canvas>
            </div>
            <div class="question-box">
                <h3>🤔 Είναι η σχέση γραμμική;</h3>
                <div class="button-group" style="justify-content: center;">
                    <button class="success" onclick="answerLinear(true)">✓ Ναι</button>
                    <button class="danger" onclick="answerLinear(false)">✗ Όχι - Δοκίμασε X²</button>
                </div>
            </div>
        </div>

        <!-- Βήμα 5b -->
        <div id="step5b" class="step">
            <h3>Μετασχηματισμός σε X²</h3>
            <div class="info-box">
                <strong>ℹ️ Πληροφορία:</strong> Δημιουργήθηκε νέα στήλη με τα δεδομένα X².
            </div>
            <div id="squaredDataTable"></div>
            <div class="button-group">
                <button class="secondary" onclick="goToStep5()">← Πίσω</button>
                <button onclick="goToStep5c()">Προβολή Γραφήματος →</button>
            </div>
        </div>

        <!-- Βήμα 5c -->
        <div id="step5c" class="step">
            <h3>Γραφική Παράσταση με X²</h3>
            <div class="chart-container" id="chart-container-squared">
                <canvas id="squaredChart"></canvas>
            </div>
            <div class="question-box">
                <h3>📈 Να σχεδιαστεί η ευθεία;</h3>
                <div class="button-group" style="justify-content: center;">
                    <button class="success" onclick="drawSquaredLine()">✓ Ναι</button>
                    <button class="danger" onclick="restartApp()">✗ Όχι - Ξανά από την αρχή</button>
                </div>
            </div>
        </div>

        <!-- Βήμα 6 -->
        <div id="step6" class="step">
            <h3>Γραφική Παράσταση με Ευθεία Προσαρμογής</h3>
            <div class="chart-container" id="chart-container-final">
                <canvas id="finalChart"></canvas>
            </div>
            <div id="slopeResult" class="result-box"></div>
            <div class="button-group">
                <button class="secondary" onclick="restartApp()">🔄 Νέα Ανάλυση</button>
            </div>
        </div>
    </div>
</div>

<script>
    let numPairs, xLabel, xUnit, yLabel, yUnit, dataPoints = [];
    let chart, finalChart, squaredChart;
    let isSquaredMode = false;
    let xPowerOf10 = 0, yPowerOf10 = 0;

    // Parse unit string: "10^N rest" → {exp: N, unit: rest}, else {exp: 0, unit: full}
    function parsePowerUnit(unitStr) {
        const match = unitStr.trim().match(/^10\^(-?\d+)\s*(.*)/i);
        if (match) {
            return { exp: parseInt(match[1]), unit: match[2] || '' };
        }
        return { exp: 0, unit: unitStr };
    }

    function toggleFullscreenApp() {
        const elem = document.documentElement;
        const btn = document.querySelector('#physics-app-container .fullscreen-btn i');
        if (!document.fullscreenElement) {
            elem.requestFullscreen().then(() => {
                document.body.classList.add('fullscreen-mode');
                btn.classList.remove('fa-expand');
                btn.classList.add('fa-compress');
            }).catch(err => {
                alert('Σφάλμα πλήρους οθόνης: ' + err.message);
            });
        } else {
            document.exitFullscreen();
            document.body.classList.remove('fullscreen-mode');
            btn.classList.remove('fa-compress');
            btn.classList.add('fa-expand');
        }
    }

    function formatScientific(value) {
        const absValue = Math.abs(value);
        if (absValue === 0) return '0';
        if (absValue >= 0.01 && absValue < 10000) return value.toFixed(4);
        const exponent = Math.floor(Math.log10(absValue));
        const mantissa = value / Math.pow(10, exponent);
        return `\\(${mantissa.toFixed(2)} \\times 10^{${exponent}}\\)`;
    }

    // Unicode superscript helper
    function superscript(n) {
        // πραγματικός εκθέτης HTML (<sup>) με σωστό σύμβολο μείον, ώστε να φαίνεται ίδιος σε όλες τις γραμματοσειρές
        return '<sup>' + String(n).replace('-', '\u2212') + '</sup>';
    }

    // Plain number without LaTeX (for result box)
    function formatPlain(value) {
        const absValue = Math.abs(value);
        if (absValue === 0) return '0';
        if (absValue >= 0.001 && absValue < 100000) {
            return parseFloat(value.toPrecision(4)).toString();
        }
        const exponent = Math.floor(Math.log10(absValue));
        const mantissa = value / Math.pow(10, exponent);
        return mantissa.toFixed(3) + ' × 10' + superscript(exponent);
    }

    // Unit with unicode superscripts: "10^14 Hz" → "10¹⁴ Hz"
    function formatUnitPlain(unitStr) {
        const match = unitStr.trim().match(/^10\^(-?\d+)\s*(.*)/i);
        if (match) {
            return '10' + superscript(parseInt(match[1])) + (match[2] ? ' ' + match[2] : '');
        }
        return unitStr;
    }

    // Base unit only, no 10^N prefix: "10^14 Hz" → "Hz", "s" → "s"
    function baseUnit(unitStr) {
        const match = unitStr.trim().match(/^10\^(-?\d+)\s*(.*)/i);
        if (match) return match[2] || '';
        return unitStr;
    }



    // Μονάδα για HTML (πίνακες) με unicode εκθέτες, υψωμένη στη δύναμη p
    function unitHTML(unitStr, p) {
        p = p || 1;
        const m = unitStr.trim().match(/^10\^(-?\d+)\s*(.*)/i);
        const parts = [];
        let rest = unitStr;
        if (m) {
            parts.push('10' + superscript(parseInt(m[1]) * p));
            rest = m[2] || '';
        }
        const u = plainUnit(rest, p);
        if (u) parts.push(u);
        return parts.join(' ');
    }

    // ── Πλάγια γραμματοσειρά για τα σύμβολα των φυσικών μεγεθών ──
    let italicLabels = true;

    // HTML (πίνακες, αποτελέσματα)
    function fmtLabel(l) {
        return italicLabels ? '<i>' + l + '</i>' : l;
    }

    // LaTeX (ετικέτες αξόνων)
    function latexLabel(l) {
        l = l.trim();
        const single = Array.from(l).length === 1;
        if (italicLabels) return single ? '\\mathit{' + l + '}' : '\\textit{' + l + '}';
        return single ? '\\mathrm{' + l + '}' : '\\text{' + l + '}';
    }

    // ── Μονάδες με εκθέτες (π.χ. m^2, m/s^2, 10^3 m^2) ──
    function isSimpleUnit(u) {
        return /^([^\s\/·*^]+)(?:\^\(?(-?\d+)\)?)?$/.test(u.trim());
    }

    // LaTeX για μονάδα (χωρίς το 10^N) υψωμένη στη δύναμη p
    function latexUnit(rest, p) {
        rest = rest.trim();
        if (!rest) return '';
        const conv = s => s.replace(/([^\s\/·*^]+)(?:\^\(?(-?\d+)\)?)?/g,
            (m, base, e) => '\\text{' + base + '}' + (e ? '^{' + e + '}' : ''))
            .replace(/·|\*/g, '\\cdot ')
            .replace(/\s+/g, '\\,');
        if (p === 1) return conv(rest);
        const m = rest.match(/^([^\s\/·*^]+)(?:\^\(?(-?\d+)\)?)?$/);
        if (m) return '\\text{' + m[1] + '}^{' + ((m[2] ? parseInt(m[2]) : 1) * p) + '}';
        return '\\left(' + conv(rest) + '\\right)^{' + p + '}';
    }

    // Απλό κείμενο με unicode εκθέτες για μονάδα υψωμένη στη δύναμη p
    function plainUnit(rest, p) {
        rest = rest.trim();
        if (!rest) return '';
        const conv = s => s.replace(/\^\(?(-?\d+)\)?/g, (m, e) => superscript(e));
        if (p === 1) return conv(rest);
        const m = rest.match(/^([^\s\/·*^]+)(?:\^\(?(-?\d+)\)?)?$/);
        if (m) return m[1] + superscript((m[2] ? parseInt(m[2]) : 1) * p);
        return '(' + conv(rest) + ')' + superscript(p);
    }

    // LaTeX ετικέτα άξονα, με υποστήριξη 10^N και εκθετών στις μονάδες
    function buildAxisLabel(physLabel, unitStr, squared) {
        const p = squared ? 2 : 1;
        const match = unitStr.trim().match(/^10\^(-?\d+)\s*(.*)/i);
        let parts = [];
        let rest = unitStr;
        if (match) {
            parts.push('10^{' + (parseInt(match[1]) * p) + '}');
            rest = match[2] || '';
        }
        const u = latexUnit(rest, p);
        if (u) parts.push(u);
        const unitLatex = parts.join('\\,');
        const lab = latexLabel(physLabel);
        const sym = squared ? lab + '^2' : lab;
        return '\\(' + sym + '\\;(' + unitLatex + ')\\)';
    }

    // Smart tick: show plain numbers by dividing by order of magnitude
    function smartTick(value, exp) {
        const scaled = value / Math.pow(10, exp);
        return parseFloat(scaled.toPrecision(4));
    }

    // Best display exponent for a set of values
    function bestDisplayExp(values) {
        const maxAbs = Math.max(...values.map(Math.abs));
        if (maxAbs === 0) return 0;
        return Math.floor(Math.log10(maxAbs));
    }

    // Inject MathJax-rendered HTML axis labels into a chart container
    function setAxisLabels(containerId, xTex, yTex) {
        const container = document.getElementById(containerId);
        container.querySelectorAll('.axis-label-html').forEach(el => el.remove());

        const xEl = document.createElement('div');
        xEl.className = 'axis-label-html axis-label-x';
        xEl.innerHTML = xTex + ' →';
        container.appendChild(xEl);

        const yEl = document.createElement('div');
        yEl.className = 'axis-label-html axis-label-y';
        yEl.innerHTML = yTex + ' →';
        container.appendChild(yEl);

        if (window.MathJax) MathJax.typesetPromise([xEl, yEl]);
    }

    // Ανάγνωση αριθμού από πεδίο κειμένου. Δέχεται κόμμα ή τελεία, αρνητικά και επιστημονική γραφή.
    // Επιστρέφει NaN αν το κείμενο δεν είναι καθαρός αριθμός.
    function parseNumber(str) {
        const t = String(str).trim().replace(/\u2212/g, '-').replace(',', '.');
        if (!/^[+-]?(\d+\.?\d*|\.\d+)([eE][+-]?\d+)?$/.test(t)) return NaN;
        return Number(t);
    }

    function goToStep1() {
        isSquaredMode = false;
        showStep('step1');
    }

    function goToStep2() {
        numPairs = parseInt(document.getElementById('numPairs').value);
        if (!numPairs || numPairs < 2) {
            alert('Παρακαλώ εισάγετε έγκυρο αριθμό ζευγαριών (τουλάχιστον 2)');
            return;
        }
        showStep('step2');
    }

    function goToStep3() {
        italicLabels = document.getElementById('italicLabels').checked;
        xLabel = document.getElementById('xLabel').value;
        const xUnitRaw = document.getElementById('xUnit').value;
        yLabel = document.getElementById('yLabel').value;
        const yUnitRaw = document.getElementById('yUnit').value;

        if (!xLabel || !xUnitRaw || !yLabel || !yUnitRaw) {
            alert('Παρακαλώ συμπληρώστε όλα τα πεδία');
            return;
        }

        const xParsed = parsePowerUnit(xUnitRaw);
        const yParsed = parsePowerUnit(yUnitRaw);
        xPowerOf10 = xParsed.exp;
        yPowerOf10 = yParsed.exp;
        xUnit = xUnitRaw;
        yUnit = yUnitRaw;

        createDataTable();
        showStep('step3');
    }

    function createDataTable() {
        let tableHTML = '<table><thead><tr>';
        tableHTML += `<th>${fmtLabel(xLabel)} (${unitHTML(xUnit)})</th>`;
        tableHTML += `<th>${fmtLabel(yLabel)} (${unitHTML(yUnit)})</th>`;
        tableHTML += '</tr></thead><tbody>';
        for (let i = 0; i < numPairs; i++) {
            tableHTML += '<tr>';
            tableHTML += `<td><input type="text" id="x${i}" placeholder="π.χ. 1.6e-19"></td>`;
            tableHTML += `<td><input type="text" id="y${i}" placeholder="Τιμή Y"></td>`;
            tableHTML += '</tr>';
        }
        tableHTML += '</tbody></table>';
        document.getElementById('dataTable').innerHTML = tableHTML;
    }

    function goToStep4() {
        dataPoints = [];
        const xMult = Math.pow(10, xPowerOf10);
        const yMult = Math.pow(10, yPowerOf10);
        for (let i = 0; i < numPairs; i++) {
            const xRaw = parseNumber(document.getElementById(`x${i}`).value);
            const yRaw = parseNumber(document.getElementById(`y${i}`).value);
            if (isNaN(xRaw) || isNaN(yRaw)) {
                alert('Παρακαλώ συμπληρώστε όλες τις τιμές');
                return;
            }
            dataPoints.push({ x: xRaw * xMult, y: yRaw * yMult });
        }
        createVerificationTable();
        showStep('step4');
    }

    function createVerificationTable() {
        let tableHTML = '<table><thead><tr>';
        tableHTML += `<th>${fmtLabel(xLabel)} (${unitHTML(xUnit)})</th>`;
        tableHTML += `<th>${fmtLabel(yLabel)} (${unitHTML(yUnit)})</th>`;
        tableHTML += '</tr></thead><tbody>';
        dataPoints.forEach(point => {
            tableHTML += `<tr><td>${formatScientific(point.x)}</td><td>${formatScientific(point.y)}</td></tr>`;
        });
        tableHTML += '</tbody></table>';
        document.getElementById('verificationTable').innerHTML = tableHTML;
        if (window.MathJax) MathJax.typesetPromise();
    }

    function goToStep5() {
        createChart();
        showStep('step5');
    }

    function createChart() {
        const ctx = document.getElementById('myChart');
        if (chart) chart.destroy();
        const allX = dataPoints.map(p => p.x);
        const allY = dataPoints.map(p => p.y);
        const expX = xPowerOf10;
        const expY = yPowerOf10;
        chart = new Chart(ctx, {
            type: 'scatter',
            data: {
                datasets: [{
                    label: 'Μετρήσεις',
                    data: dataPoints,
                    backgroundColor: '#e74c3c',
                    borderColor: '#c0392b',
                    pointRadius: 8,
                    pointHoverRadius: 10
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                scales: {
                    x: { title: { display: false }, ticks: { callback: v => smartTick(v, expX) } },
                    y: { title: { display: false }, ticks: { callback: v => smartTick(v, expY) } }
                },
                plugins: { legend: { display: true, position: 'top' } }
            }
        });
        setAxisLabels('chart-container-main',
            buildAxisLabel(xLabel, xUnit, false),
            buildAxisLabel(yLabel, yUnit, false));
    }

    function answerLinear(isLinear) {
        if (isLinear) {
            isSquaredMode = false;
            showStep('step6');
            setTimeout(() => calculateLinearRegression(dataPoints, false), 50);
        } else {
            isSquaredMode = true;
            createSquaredDataTable();
            showStep('step5b');
        }
    }

    function createSquaredDataTable() {
        let tableHTML = '<table><thead><tr>';
        tableHTML += `<th>${fmtLabel(xLabel)} (${unitHTML(xUnit)})</th>`;
        tableHTML += `<th>${fmtLabel(xLabel)}² (${unitHTML(xUnit, 2)})</th>`;
        tableHTML += `<th>${fmtLabel(yLabel)} (${unitHTML(yUnit)})</th>`;
        tableHTML += '</tr></thead><tbody>';
        dataPoints.forEach(point => {
            const x2 = point.x * point.x;
            tableHTML += `<tr>`;
            tableHTML += `<td>${formatScientific(point.x)}</td>`;
            tableHTML += `<td>${formatScientific(x2)}</td>`;
            tableHTML += `<td>${formatScientific(point.y)}</td>`;
            tableHTML += `</tr>`;
        });
        tableHTML += '</tbody></table>';
        document.getElementById('squaredDataTable').innerHTML = tableHTML;
        if (window.MathJax) MathJax.typesetPromise();
    }

    function goToStep5c() {
        createSquaredChart();
        showStep('step5c');
    }

    function createSquaredChart() {
        const ctx = document.getElementById('squaredChart');
        if (squaredChart) squaredChart.destroy();
        const squaredPoints = dataPoints.map(p => ({ x: p.x * p.x, y: p.y }));
        const allX2 = squaredPoints.map(p => p.x);
        const allY  = squaredPoints.map(p => p.y);
        const expX2 = 2 * xPowerOf10;
        const expY  = yPowerOf10;
        squaredChart = new Chart(ctx, {
            type: 'scatter',
            data: {
                datasets: [{
                    label: 'Μετρήσεις (X²)',
                    data: squaredPoints,
                    backgroundColor: '#e74c3c',
                    borderColor: '#c0392b',
                    pointRadius: 8,
                    pointHoverRadius: 10
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                scales: {
                    x: { title: { display: false }, ticks: { callback: v => smartTick(v, expX2) } },
                    y: { title: { display: false }, ticks: { callback: v => smartTick(v, expY) } }
                },
                plugins: { legend: { display: true, position: 'top' } }
            }
        });
        setAxisLabels('chart-container-squared',
            buildAxisLabel(xLabel, xUnit, true),
            buildAxisLabel(yLabel, yUnit, false));
    }

    function drawSquaredLine() {
        const squaredPoints = dataPoints.map(p => ({ x: p.x * p.x, y: p.y }));
        showStep('step6');
        setTimeout(() => calculateLinearRegression(squaredPoints, true), 50);
    }

    function calculateLinearRegression(points, isSquared) {
        const n = points.length;
        let sumX = 0, sumY = 0, sumXY = 0, sumX2 = 0;
        points.forEach(point => {
            sumX += point.x;
            sumY += point.y;
            sumXY += point.x * point.y;
            sumX2 += point.x * point.x;
        });
        const slope = (n * sumXY - sumX * sumY) / (n * sumX2 - sumX * sumX);
        const intercept = (sumY - slope * sumX) / n;
        const minX = Math.min(...points.map(p => p.x));
        const maxX = Math.max(...points.map(p => p.x));
        const linePoints = [
            { x: minX, y: slope * minX + intercept },
            { x: maxX, y: slope * maxX + intercept }
        ];
        createFinalChart(points, linePoints, slope, intercept, isSquared);
    }

    function createFinalChart(points, linePoints, slope, intercept, isSquared) {
        const ctx = document.getElementById('finalChart');
        if (finalChart) finalChart.destroy();
        const allX = points.map(p => p.x);
        const allY = points.map(p => p.y);
        const expX = (isSquared ? 2 : 1) * xPowerOf10;
        const expY = yPowerOf10;
        finalChart = new Chart(ctx, {
            type: 'scatter',
            data: {
                datasets: [
                    {
                        label: 'Μετρήσεις',
                        data: points,
                        backgroundColor: '#e74c3c',
                        borderColor: '#c0392b',
                        pointRadius: 8,
                        pointHoverRadius: 10,
                        showLine: false
                    },
                    {
                        label: 'Ευθεία Προσαρμογής',
                        data: linePoints,
                        type: 'line',
                        borderColor: '#3498db',
                        backgroundColor: 'rgba(52, 152, 219, 0.1)',
                        borderWidth: 3,
                        pointRadius: 0,
                        fill: false
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                scales: {
                    x: { title: { display: false }, ticks: { callback: v => smartTick(v, expX) } },
                    y: { title: { display: false }, ticks: { callback: v => smartTick(v, expY) } }
                },
                plugins: { legend: { display: true, position: 'top' } }
            }
        });
        setAxisLabels('chart-container-final',
            buildAxisLabel(xLabel, xUnit, isSquared),
            buildAxisLabel(yLabel, yUnit, false));

        // Result box: use base units (no 10^N) since slope already computed with real values
        const yRest      = baseUnit(yUnit);
        const xRest      = baseUnit(xUnit);
        const yUnitBase  = plainUnit(yRest, 1);
        let   xUnitBase  = plainUnit(xRest, isSquared ? 2 : 1);
        if (xUnitBase && !isSimpleUnit(xRest) && !isSquared) xUnitBase = '(' + xUnitBase + ')';
        const slopeSign  = intercept < 0 ? '-' : '+';
        const xSym       = isSquared ? `${fmtLabel(xLabel)}²` : fmtLabel(xLabel);
        const slopeUnits = xUnitBase ? `${yUnitBase} / ${xUnitBase}` : yUnitBase;

        document.getElementById('slopeResult').innerHTML = `
            <h3>📈 Αποτελέσματα Γραμμικής Προσαρμογής</h3>
            <p><strong>Κλίση (Εφαπτομένη):</strong> ${formatPlain(slope)} ${slopeUnits}</p>
            <p><strong>Σταθερά (y-intercept):</strong> ${formatPlain(intercept)} ${yUnitBase}</p>
            <p><strong>Εξίσωση Ευθείας:</strong> ${fmtLabel(yLabel)} = ${formatPlain(slope)} · ${xSym} ${slopeSign} ${formatPlain(Math.abs(intercept))}</p>
        `;
        if (window.MathJax) MathJax.typesetPromise();
    }

    function showStep(stepId) {
        document.querySelectorAll('#physics-app-container .step').forEach(step => {
            step.classList.remove('active');
        });
        document.getElementById(stepId).classList.add('active');
    }

    function restartApp() {
        if (confirm('Θέλετε να ξεκινήσετε από την αρχή;')) {
            dataPoints = [];
            isSquaredMode = false;
            if (chart) chart.destroy();
            if (finalChart) finalChart.destroy();
            if (squaredChart) squaredChart.destroy();
            document.getElementById('numPairs').value = '';
            document.getElementById('xLabel').value = '';
            document.getElementById('xUnit').value = '';
            document.getElementById('yLabel').value = '';
            document.getElementById('yUnit').value = '';
            showStep('step1');
        }
    }
</script>



## 📖 Οδηγίες χρήσης

### Τρόπος 1: Χρήση Online (Απλούστερο)

Απλά χρησιμοποιήστε την εφαρμογή πάνω σε αυτή τη σελίδα! Δεν χρειάζεται να κατεβάσετε τίποτα.

### Τρόπος 2: Κατέβασμα και Χρήση Offline

#### Βήμα 1: Κατέβασμα

## 💾 Λήψη από Google Drive

[📥 Κατέβασμα Εφαρμογής](https://drive.google.com/uc?export=download&id=1gG5bR42wTInPXK2EDc0KqSmkVVoAAXCb)


**Σημαντικό για Windows:**
- Αν ο browser σας ρωτήσει "Keep" ή "Discard", πατήστε **Keep**
- Αν εμφανιστεί προειδοποίηση ασφαλείας, πατήστε **Keep anyway** (το αρχείο είναι αρχείο html 100% ασφαλές)

#### Βήμα 2: Αποθήκευση

Το αρχείο θα αποθηκευτεί στον φάκελο **Downloads** (Λήψεις) του υπολογιστή σας με το όνομα `pare_dose.html`

#### Βήμα 3: Άνοιγμα

**Για Windows/Mac/Linux:**
- Βρείτε το αρχείο στον φάκελο Λήψεις
- Κάντε **διπλό κλικ** πάνω του
- Θα ανοίξει αυτόματα στον browser σας (Chrome, Firefox, Safari, Edge)

**Εναλλακτικά:**
- Δεξί κλικ στο αρχείο → **Open with** → Επιλέξτε τον browser σας

#### Βήμα 4: Χρήση

Τώρα μπορείτε να χρησιμοποιήσετε την εφαρμογή όποτε θέλετε, ακόμα και χωρίς Internet!

**💡 Συμβουλή:** Αντιγράψτε το αρχείο στην Επιφάνεια Εργασίας για πιο εύκολη πρόσβαση.

---

### Αντιμετώπιση Προβλημάτων

#### ❓ Το αρχείο δεν ανοίγει

**Λύση 1:**
- Δεξί κλικ στο αρχείο
- **Open with** → Επιλέξτε **Google Chrome** (ή Firefox, Edge)

**Λύση 2:**
- Ανοίξτε τον browser σας
- Πατήστε **Ctrl+O** (Windows) ή **Cmd+O** (Mac)
- Βρείτε και επιλέξτε το αρχείο

#### ❓ Εμφανίζεται σαν κείμενο αντί για εφαρμογή

Αυτό σημαίνει ότι άνοιξε με Notepad/TextEdit αντί για browser.
- Δεξί κλικ → **Open with** → **Browser** (Chrome, Firefox, etc.)

#### ❓ Τα μαθηματικά σύμβολα δεν φαίνονται σωστά

Χρειάζεται Internet την πρώτη φορά για να φορτώσει το MathJax.
Μετά από αυτό, θα δουλεύει και offline.

#### ❓ Τα γραφήματα δεν εμφανίζονται

Όπως παραπάνω - χρειάζεται Internet την πρώτη χρήση για Chart.js.

---

### 📱 Χρήση σε Κινητό/Tablet

Η εφαρμογή λειτουργεί και σε κινητές συσκευές!

**Android:**
1. Κατεβάστε το αρχείο
2. Ανοίξτε το με Chrome ή Firefox
3. Προσθέστε στην αρχική οθόνη για γρήγορη πρόσβαση

**iOS (iPhone/iPad):**
1. Κατεβάστε το αρχείο
2. Ανοίξτε το με Safari
3. Πατήστε το εικονίδιο κοινοποίησης → **Add to Home Screen**

---

### 🎯 Tips για Καλύτερη Εμπειρία

1. **Πλήρης Οθόνη**: Πατήστε το κουμπί ⛶ πάνω δεξιά για fullscreen mode
2. **Αποθήκευση Δεδομένων**: Προς το παρόν η εφαρμογή δεν αποθηκεύει δεδομένα. Σημειώστε τα αποτελέσματά σας!
3. **Screenshots**: Χρησιμοποιήστε το Print Screen για να αποθηκεύσετε τις γραφικές παραστάσεις

---

### 🆘 Χρειάζεστε Βοήθεια;

Αν έχετε πρόβλημα, επικοινωνήστε μαζί μου μέσω:
- Email: [sch(at)sch.gr]
ή στα social media buttons!
