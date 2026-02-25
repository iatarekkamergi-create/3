# 3
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Qui veut passer en 4ème année - Chimie Analytique</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fontsource.org/roboto/400.css" rel="stylesheet">
    <link href="https://fontsource.org/roboto/700.css" rel="stylesheet">
    <style>
        body {
            font-family: 'Roboto', sans-serif;
            background: radial-gradient(circle at center, #1a237e 0%, #000000 100%);
            color: white;
            min-height: 100vh;
            overflow-x: hidden;
        }

        .game-container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 20px;
        }

        .question-box {
            background: linear-gradient(180deg, #0d47a1 0%, #000000 100%);
            border: 2px solid #ffd700;
            border-radius: 15px;
            padding: 30px;
            text-align: center;
            margin-bottom: 30px;
            box-shadow: 0 0 20px rgba(255, 215, 0, 0.3);
            position: relative;
        }

        .question-box::before, .question-box::after {
            content: '';
            position: absolute;
            top: 50%;
            width: 50px;
            height: 2px;
            background: #ffd700;
        }
        .question-box::before { left: -50px; }
        .question-box::after { right: -50px; }

        .answer-btn {
            background: linear-gradient(90deg, #0d47a1 0%, #1a237e 50%, #0d47a1 100%);
            border: 1px solid #4fc3f7;
            color: white;
            padding: 15px 20px;
            border-radius: 30px;
            width: 100%;
            margin-bottom: 15px;
            cursor: pointer;
            transition: all 0.3s ease;
            text-align: left;
            position: relative;
            font-size: 1.1rem;
        }

        .answer-btn:hover:not(:disabled) {
            background: linear-gradient(90deg, #1565c0 0%, #283593 50%, #1565c0 100%);
            border-color: #ffd700;
            transform: scale(1.02);
        }

        .answer-btn:disabled {
            cursor: not-allowed;
            opacity: 0.5;
        }

        .answer-btn.selected {
            background: #ffd700;
            color: black;
            border-color: white;
        }

        .answer-btn.correct {
            background: #2e7d32;
            border-color: #81c784;
            animation: flash 0.5s infinite alternate;
        }

        .answer-btn.wrong {
            background: #c62828;
            border-color: #ef9a9a;
        }

        .answer-btn.hidden-answer {
            visibility: hidden;
        }

        .money-ladder {
            background: rgba(0, 0, 0, 0.8);
            border: 1px solid #333;
            border-radius: 10px;
            padding: 10px;
            width: 280px;
            margin-left: auto;
        }

        .ladder-step {
            display: flex;
            justify-content: space-between;
            padding: 5px 10px;
            color: #ffd700;
            font-weight: bold;
            font-size: 0.9rem;
        }

        .ladder-step.active {
            background: #1a237e;
            border-radius: 5px;
            color: white;
        }

        .ladder-step.passed {
            color: white;
        }

        .ladder-step.milestone {
            color: white;
            background: rgba(255, 215, 0, 0.2);
        }

        .input-field {
            background: rgba(255, 255, 255, 0.1);
            border: 2px solid #4fc3f7;
            color: white;
            padding: 15px;
            border-radius: 8px;
            width: 100%;
            max-width: 400px;
            margin: 20px auto;
            display: block;
            text-align: center;
            font-size: 1.2rem;
        }

        .start-btn, .send-btn {
            background: linear-gradient(45deg, #ffd700, #ff8f00);
            color: black;
            font-weight: bold;
            padding: 15px 40px;
            border: none;
            border-radius: 50px;
            font-size: 1.5rem;
            cursor: pointer;
            box-shadow: 0 0 15px rgba(255, 215, 0, 0.5);
            transition: transform 0.2s;
        }

        .start-btn:hover, .send-btn:hover {
            transform: scale(1.05);
        }

        @keyframes flash {
            from { opacity: 1; }
            to { opacity: 0.7; }
        }

        .hidden { display: none; }

        .lifeline-container {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .lifeline-btn {
            background: linear-gradient(180deg, #1a237e 0%, #0d47a1 100%);
            border: 2px solid #4fc3f7;
            color: #4fc3f7;
            padding: 10px 20px;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .lifeline-btn:hover:not(:disabled) {
            border-color: #ffd700;
            color: #ffd700;
            transform: scale(1.05);
        }

        .lifeline-btn:disabled {
            opacity: 0.4;
            cursor: not-allowed;
            border-color: #555;
            color: #555;
        }

        .lifeline-btn.used {
            opacity: 0.3;
            border-color: #555;
            color: #555;
        }

        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.9);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }

        .modal-content {
            background: linear-gradient(180deg, #0d47a1 0%, #000000 100%);
            border: 3px solid #ffd700;
            border-radius: 20px;
            padding: 30px;
            max-width: 500px;
            width: 90%;
            text-align: center;
            box-shadow: 0 0 40px rgba(255, 215, 0, 0.4);
            max-height: 80vh;
            overflow-y: auto;
        }

        .modal-title {
            color: #ffd700;
            font-size: 1.8rem;
            margin-bottom: 20px;
            font-weight: bold;
        }

        .modal-body {
            color: white;
            font-size: 1.1rem;
            margin-bottom: 20px;
        }

        .close-modal-btn {
            background: #ffd700;
            color: black;
            border: none;
            padding: 10px 30px;
            border-radius: 25px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 15px;
            transition: transform 0.2s;
        }

        .close-modal-btn:hover {
            transform: scale(1.05);
        }

        @media (max-width: 768px) {
            .game-layout {
                flex-direction: column;
            }
            .money-ladder {
                width: 100%;
                margin: 20px 0;
                display: flex;
                overflow-x: auto;
                gap: 10px;
            }
            .ladder-step {
                writing-mode: vertical-rl;
                transform: rotate(180deg);
                min-width: 30px;
                justify-content: center;
                font-size: 0.7rem;
            }
            .question-box::before, .question-box::after {
                display: none;
            }
            .lifeline-btn {
                padding: 8px 15px;
                font-size: 0.9rem;
            }
        }

        .logo-container {
            margin-bottom: 30px;
        }

        .logo-circle {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            border: 4px solid #ffd700;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            background: radial-gradient(circle, #1a237e 0%, #000000 100%);
            box-shadow: 0 0 30px rgba(255, 215, 0, 0.4);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { box-shadow: 0 0 30px rgba(255, 215, 0, 0.4); }
            50% { box-shadow: 0 0 50px rgba(255, 215, 0, 0.6); }
        }

        .logo-circle svg {
            width: 60px;
            height: 60px;
            fill: #ffd700;
        }

        .stats-box {
            background: rgba(255, 215, 0, 0.1);
            border: 1px solid #ffd700;
            border-radius: 10px;
            padding: 15px;
            margin: 10px 0;
        }
    </style>
</head>
<body>

    <div id="start-screen" class="game-container flex flex-col items-center justify-center min-h-screen text-center">
        <div class="logo-container">
            <div class="logo-circle">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                    <path d="M19 3H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zm-1 11h-4v4h-4v-4H6v-4h4V6h4v4h4v4z"/>
                </svg>
            </div>
        </div>
        
        <h1 class="text-3xl md:text-5xl font-bold text-yellow-400 mb-2 drop-shadow-lg">QUI VEUT PASSER EN<br/>4ÈME ANNÉE DE PHARMACIE ?</h1>
        <p class="text-lg md:text-xl text-cyan-400 mb-8">🧪 Édition Spéciale Chimie Analytique 🧪</p>
        
        <div class="bg-gray-900 p-6 md:p-8 rounded-xl border border-yellow-600 shadow-2xl w-full max-w-md">
            <label class="block text-yellow-400 mb-3 text-lg font-bold">ENTREZ VOTRE PSEUDO</label>
            <input type="text" id="user-pseudo" class="input-field" placeholder="Votre pseudo..." maxlength="20" required>
            <button onclick="startGame()" class="start-btn mt-4 w-full">COMMENCER L'EXAMEN</button>
            <div class="text-gray-400 text-sm mt-4 space-y-1">
                <p>📝 15 questions de chimie analytique</p>
                <p>🎯 3 outils d'aide disponibles</p>
                <p>📧 Résultats envoyés au professeur</p>
            </div>
        </div>
    </div>

    <div id="game-screen" class="game-container hidden min-h-screen flex flex-col justify-between py-10">
        <div class="game-layout flex flex-col md:flex-row justify-between items-start w-full gap-4">
            <div class="flex-1">
                <div class="text-yellow-400 font-bold text-lg md:text-xl mb-2 flex items-center gap-2">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
                    </svg>
                    <span id="display-pseudo"></span>
                </div>
                <div class="text-blue-300 text-sm md:text-base">Question <span id="q-number">1</span> / 15</div>
                <div class="text-green-400 text-sm md:text-base mt-1">Note actuelle: <span id="current-gain">Non évalué</span></div>
            </div>
            
            <div class="money-ladder"></div>
        </div>

        <div class="lifeline-container">
            <button id="lifeline-5050" class="lifeline-btn" onclick="use5050()">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                </svg>
                50:50
            </button>
            <button id="lifeline-audience" class="lifeline-btn" onclick="useAudience()">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
                </svg>
                Public
            </button>
            <button id="lifeline-phone" class="lifeline-btn" onclick="usePhone()">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                </svg>
                Ami
            </button>
        </div>

        <div class="flex-1 flex flex-col justify-center">
            <div class="question-box">
                <h2 id="question-text" class="text-lg md:text-2xl lg:text-3xl font-bold text-white">Chargement...</h2>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-3 md:gap-4" id="answers-container"></div>
        </div>

        <div class="text-center mt-8 text-gray-500 text-sm">
            🔒 Vos résultats seront envoyés à ia.tarek.kamergi@gmail.com
        </div>
    </div>

    <div id="end-screen" class="game-container hidden flex flex-col items-center justify-center min-h-screen text-center">
        <div class="logo-container">
            <div class="logo-circle">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                    <path d="M19 3H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zm-1 11h-4v4h-4v-4H6v-4h4V6h4v4h4v4z"/>
                </svg>
            </div>
        </div>
        
        <h1 class="text-3xl md:text-5xl font-bold text-white mb-4">EXAMEN TERMINÉ</h1>
        
        <div class="bg-gray-900 p-6 md:p-8 rounded-xl border border-yellow-600 shadow-2xl max-w-md w-full">
            <p class="text-gray-400 mb-2">Pseudo: <span id="end-pseudo" class="text-yellow-400 font-bold"></span></p>
            <p class="text-gray-400 mb-4">Votre note finale est :</p>
            <div id="final-score" class="text-4xl md:text-6xl font-bold text-yellow-400 mb-2">Non évalué</div>
            <div id="final-remark" class="text-lg md:text-xl text-green-400 mb-6 font-bold"></div>
            <p id="result-message" class="text-base md:text-lg mb-6 text-white"></p>

            <div class="stats-box text-left">
                <h3 class="text-yellow-400 font-bold mb-3 text-center">📊 Statistiques de l'examen</h3>
                <div class="grid grid-cols-2 gap-3 text-sm">
                    <div class="bg-gray-800 p-3 rounded">
                        <p class="text-gray-400">Questions</p>
                        <p class="text-white font-bold text-lg"><span id="stats-answered">0</span> / 15</p>
                    </div>
                    <div class="bg-gray-800 p-3 rounded">
                        <p class="text-gray-400">Outils utilisés</p>
                        <p class="text-white font-bold text-lg"><span id="stats-lifelines">0</span> / 3</p>
                    </div>
                    <div class="bg-gray-800 p-3 rounded col-span-2">
                        <p class="text-gray-400">Détails outils</p>
                        <p id="stats-lifelines-details" class="text-white font-bold">Aucun</p>
                    </div>
                </div>
            </div>

            <button onclick="sendResults()" id="send-btn" class="send-btn w-full mb-4 flex items-center justify-center gap-2 text-base md:text-lg">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                </svg>
                ENVOYER AU PROFESSEUR
            </button>
            
            <button onclick="location.reload()" class="text-blue-400 hover:text-white underline mt-4 text-sm md:text-base">Recommencer l'examen</button>
        </div>
    </div>

    <div id="modal-overlay" class="modal-overlay hidden">
        <div class="modal-content">
            <h3 id="modal-title" class="modal-title">Titre</h3>
            <div id="modal-body" class="modal-body">Contenu</div>
            <button onclick="closeModal()" class="close-modal-btn">FERMER</button>
        </div>
    </div>

    <script>
        const questions = [
            { q: "La chromatographie est une technique qui permet principalement :", answers: ["La synthèse des composés", "La séparation des constituants d'un mélange", "La neutralisation des solutions", "La dilution des analytes"], correct: 1 },
            { q: "La chromatographie en phase gazeuse est adaptée surtout aux composés :", answers: ["Ionisés", "Non volatils", "Volatils et thermostables", "Insolubles"], correct: 2 },
            { q: "Une extraction liquide–liquide nécessite obligatoirement :", answers: ["Deux solvants miscibles", "Deux solvants non miscibles", "Un solide et un liquide", "Une réaction chimique"], correct: 1 },
            { q: "Dans une extraction, le soluté se répartit entre deux phases selon :", answers: ["Sa masse molaire", "Sa couleur", "Sa solubilité relative", "Son volume"], correct: 2 },
            { q: "Le partage d'un soluté correspond :", answers: ["À sa dégradation dans l'eau", "À sa répartition entre deux phases liquides", "À sa volatilisation", "À sa réaction avec le solvant"], correct: 1 },
            { q: "Un acide organique est mieux extrait par un solvant organique lorsqu'il est :", answers: ["Ionisé", "Sous forme de sel", "Non ionisé", "Complexé"], correct: 2 },
            { q: "En chromatographie gazeuse, la phase mobile est :", answers: ["Un liquide", "Un solide", "Un gaz", "Un gel"], correct: 2 },
            { q: "Une augmentation du débit de la phase mobile entraîne généralement :", answers: ["Une augmentation du temps de rétention", "Une diminution du temps de rétention", "Aucune influence", "Une disparition des pics"], correct: 1 },
            { q: "La séparation en chromatographie gazeuse dépend principalement :", answers: ["Du volume injecté uniquement", "De la volatilité et de la polarité", "De la couleur des composés", "Du rendement d'extraction"], correct: 1 },
            { q: "Une phase stationnaire polaire est plus adaptée à la séparation de composés :", answers: ["Apolaires", "Très lourds", "Polaires ou moyennement polaires", "Ionisés uniquement"], correct: 2 },
            { q: "Le coefficient de partage d'un soluté dépend principalement :", answers: ["Du nombre d'extractions", "De la nature des solvants et de la température", "Du rendement expérimental", "Du volume de la phase aqueuse"], correct: 1 },
            { q: "Effectuer deux extractions successives avec un petit volume est généralement :", answers: ["Moins efficace qu'une seule extraction", "Aussi efficace", "Plus efficace", "Sans influence sur le rendement"], correct: 2 },
            { q: "L'analogie de polarité entre l'analyte et la phase stationnaire permet :", answers: ["D'augmenter la volatilité", "De réduire le temps d'analyse", "De renforcer les interactions et améliorer la séparation", "D'éliminer les impuretés"], correct: 2 },
            { q: "En chromatographie gazeuse, un débit de phase mobile trop élevé entraîne :", answers: ["Une meilleure résolution", "Une perte d'efficacité de séparation", "Une augmentation du nombre de plateaux", "Une meilleure symétrie des pics"], correct: 1 },
            { q: "La méthode de l'étalon interne est utilisée afin de :", answers: ["Supprimer la phase stationnaire", "Corriger les variations liées à l'injection et à la matrice", "Éviter toute courbe d'étalonnage", "Augmenter la volatilité de l'analyte"], correct: 1 }
        ];

        const gradeValues = [
            { grade: "8/20", remark: "Insuffisant" }, { grade: "9/20", remark: "Insuffisant" },
            { grade: "10/20", remark: "Passable" }, { grade: "11/20", remark: "Passable" },
            { grade: "12/20", remark: "Assez Bien" }, { grade: "13/20", remark: "Assez Bien" },
            { grade: "14/20", remark: "Bien" }, { grade: "15/20", remark: "Bien" },
            { grade: "16/20", remark: "Très Bien" }, { grade: "17/20", remark: "Très Bien" },
            { grade: "18/20", remark: "Excellent" }, { grade: "19/20", remark: "Excellent" },
            { grade: "19.5/20", remark: "Parfait" }, { grade: "19.8/20", remark: "Parfait" },
            { grade: "20/20", remark: "MAJOR DE PROMOTION ! 🎓" }
        ];

        const milestones = [4, 9, 14];
        let currentQuestionIndex = 0;
        let userPseudo = "";
        let isAnswering = false;
        let currentGrade = null;
        let lifelinesUsed = { fiftyFifty: false, audience: false, phone: false };
        let hiddenAnswers = [];

        const startScreen = document.getElementById('start-screen');
        const gameScreen = document.getElementById('game-screen');
        const endScreen = document.getElementById('end-screen');
        const questionText = document.getElementById('question-text');
        const answersContainer = document.getElementById('answers-container');
        const ladderContainer = document.querySelector('.money-ladder');
        const qNumberDisplay = document.getElementById('q-number');
        const displayPseudo = document.getElementById('display-pseudo');
        const currentGainDisplay = document.getElementById('current-gain');
        const finalScoreDisplay = document.getElementById('final-score');
        const finalRemarkDisplay = document.getElementById('final-remark');
        const resultMessage = document.getElementById('result-message');
        const endPseudoDisplay = document.getElementById('end-pseudo');
        const modalOverlay = document.getElementById('modal-overlay');
        const modalTitle = document.getElementById('modal-title');
        const modalBody = document.getElementById('modal-body');

        function initLadder() {
            ladderContainer.innerHTML = '';
            [...gradeValues].reverse().forEach((val, index) => {
                const originalIndex = gradeValues.length - 1 - index;
                const div = document.createElement('div');
                div.className = `ladder-step ${milestones.includes(originalIndex) ? 'milestone' : ''}`;
                div.id = `ladder-${originalIndex}`;
                div.innerHTML = `<span>${originalIndex + 1}</span> <span>${val.grade}</span>`;
                ladderContainer.appendChild(div);
            });
        }

        function startGame() {
            const pseudoInput = document.getElementById('user-pseudo');
            if (!pseudoInput.value || pseudoInput.value.trim().length < 2) {
                alert("Veuillez entrer un pseudo valide (minimum 2 caractères).");
                return;
            }
            userPseudo = pseudoInput.value.trim();
            displayPseudo.textContent = userPseudo;
            startScreen.classList.add('hidden');
            gameScreen.classList.remove('hidden');
            initLadder();
            loadQuestion();
        }

        function loadQuestion() {
            isAnswering = false;
            hiddenAnswers = [];
            const qData = questions[currentQuestionIndex];
            qNumberDisplay.textContent = currentQuestionIndex + 1;
            questionText.textContent = qData.q;
            answersContainer.innerHTML = '';
            
            document.querySelectorAll('.ladder-step').forEach(el => el.classList.remove('active'));
            const currentLadderStep = document.getElementById(`ladder-${currentQuestionIndex}`);
            if(currentLadderStep) currentLadderStep.classList.add('active');

            const labels = ['A', 'B', 'C', 'D'];
            qData.answers.forEach((ans, idx) => {
                const btn = document.createElement('button');
                btn.className = 'answer-btn';
                btn.id = `answer-${idx}`;
                btn.innerHTML = `<span class="text-yellow-400 font-bold mr-2">${labels[idx]})</span> ${ans}`;
                btn.onclick = () => selectAnswer(idx, btn);
                answersContainer.appendChild(btn);
            });
            updateLifelineButtons();
        }

        function updateLifelineButtons() {
            document.getElementById('lifeline-5050').disabled = lifelinesUsed.fiftyFifty || isAnswering;
            document.getElementById('lifeline-audience').disabled = lifelinesUsed.audience || isAnswering;
            document.getElementById('lifeline-phone').disabled = lifelinesUsed.phone || isAnswering;
            if (lifelinesUsed.fiftyFifty) document.getElementById('lifeline-5050').classList.add('used');
            if (lifelinesUsed.audience) document.getElementById('lifeline-audience').classList.add('used');
            if (lifelinesUsed.phone) document.getElementById('lifeline-phone').classList.add('used');
        }

        function use5050() {
            if (lifelinesUsed.fiftyFifty || isAnswering) return;
            const qData = questions[currentQuestionIndex];
            const wrongAnswers = [0, 1, 2, 3].filter(i => i !== qData.correct);
            const shuffled = wrongAnswers.sort(() => Math.random() - 0.5);
            const toHide = shuffled.slice(0, 2);
            toHide.forEach(idx => {
                const btn = document.getElementById(`answer-${idx}`);
                if (btn) {
                    btn.classList.add('hidden-answer');
                    btn.disabled = true;
                }
            });
            hiddenAnswers = toHide;
            lifelinesUsed.fiftyFifty = true;
            updateLifelineButtons();
        }

        function useAudience() {
            if (lifelinesUsed.audience || isAnswering) return;
            const qData = questions[currentQuestionIndex];
            const correctIdx = qData.correct;
            const percentages = [0, 0, 0, 0];
            let remaining = 100;
            percentages[correctIdx] = Math.floor(Math.random() * 25) + 45;
            remaining -= percentages[correctIdx];
            const wrongAnswers = [0, 1, 2, 3].filter(i => i !== correctIdx);
            wrongAnswers.forEach((idx, i) => {
                if (i === wrongAnswers.length - 1) {
                    percentages[idx] = remaining;
                } else {
                    const share = Math.floor(Math.random() * (remaining / 2));
                    percentages[idx] = share;
                    remaining -= share;
                }
            });
            const labels = ['A', 'B', 'C', 'D'];
            let pollHTML = '<div class="space-y-2">';
            percentages.forEach((pct, idx) => {
                pollHTML += `
                    <div class="mb-2">
                        <div class="flex justify-between mb-1">
                            <span class="text-yellow-400 font-bold">${labels[idx]})</span>
                            <span>${pct}%</span>
                        </div>
                        <div style="background: rgba(255,255,255,0.1); border-radius: 5px; height: 25px;">
                            <div style="width: ${pct}%; background: linear-gradient(90deg, #1a237e, ${idx === correctIdx ? '#2e7d32' : '#4fc3f7'}); height: 100%; border-radius: 5px; display: flex; align-items: center; justify-content: flex-end; padding-right: 8px; font-size: 0.8rem; font-weight: bold;">
                                ${pct > 10 ? pct + '%' : ''}
                            </div>
                        </div>
                    </div>
                `;
            });
            pollHTML += '</div>';
            showModal("📊 Sondage du Public", `<p class="mb-4">Le public a voté :</p>${pollHTML}`);
            lifelinesUsed.audience = true;
            updateLifelineButtons();
        }

        function usePhone() {
            if (lifelinesUsed.phone || isAnswering) return;
            const qData = questions[currentQuestionIndex];
            const correctIdx = qData.correct;
            const labels = ['A', 'B', 'C', 'D'];
            const confidence = Math.random() > 0.3 ? "Je suis assez sûr" : "Je pense que";
            const messages = [
                `${confidence}, c'est la réponse ${labels[correctIdx]})`,
                `Hmm... J'hésite mais je dirais ${labels[correctIdx]})`,
                `Attends, je réfléchis... Oui, ${labels[correctIdx]}) me semble correct`,
                `Mon cours dit que c'est ${labels[correctIdx]})`
            ];
            const randomMessage = messages[Math.floor(Math.random() * messages.length)];
            showModal("📞 Appel à un Ami", `
                <div class="flex items-center gap-4 mb-4">
                    <div style="width: 60px; height: 60px; background: #4fc3f7; border-radius: 50%; display: flex; align-items: center; justify-content: center;">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
                        </svg>
                    </div>
                    <div class="text-left">
                        <p class="font-bold text-yellow-400">Votre ami(e)</p>
                        <p class="text-sm text-gray-400">En ligne...</p>
                    </div>
                </div>
                <div style="background: rgba(255,255,255,0.1); padding: 15px; border-radius: 10px; text-align: left;">
                    <p class="italic">"${randomMessage}"</p>
                </div>
            `);
            lifelinesUsed.phone = true;
            updateLifelineButtons();
        }

        function showModal(title, body) {
            modalTitle.textContent = title;
            modalBody.innerHTML = body;
            modalOverlay.classList.remove('hidden');
        }

        function closeModal() {
            modalOverlay.classList.add('hidden');
        }

        function selectAnswer(selectedIndex, btnElement) {
            if (isAnswering) return;
            if (hiddenAnswers.includes(selectedIndex)) return;
            isAnswering = true;
            updateLifelineButtons();
            btnElement.classList.add('selected');

            setTimeout(() => {
                const correctIndex = questions[currentQuestionIndex].correct;
                if (selectedIndex === correctIndex) {
                    btnElement.classList.remove('selected');
                    btnElement.classList.add('correct');
                    currentGrade = gradeValues[currentQuestionIndex];
                    currentGainDisplay.textContent = `${currentGrade.grade} - ${currentGrade.remark}`;
                    const ladderStep = document.getElementById(`ladder-${currentQuestionIndex}`);
                    if(ladderStep) {
                        ladderStep.classList.remove('active');
                        ladderStep.classList.add('passed');
                    }
                    setTimeout(() => {
                        currentQuestionIndex++;
                        if (currentQuestionIndex < questions.length) {
                            loadQuestion();
                        } else {
                            endGame(true);
                        }
                    }, 1500);
                } else {
                    btnElement.classList.remove('selected');
                    btnElement.classList.add('wrong');
                    const allBtns = answersContainer.children;
                    allBtns[correctIndex].classList.add('correct');
                    setTimeout(() => { endGame(false); }, 2000);
                }
            }, 2000);
        }

        function endGame(won) {
            gameScreen.classList.add('hidden');
            endScreen.classList.remove('hidden');
            endPseudoDisplay.textContent = userPseudo;
            
            let finalGrade = "Non évalué";
            let finalRemark = "";
            
            if (currentQuestionIndex === 15) {
                finalGrade = gradeValues[14].grade;
                finalRemark = gradeValues[14].remark;
                resultMessage.textContent = "🎉 FÉLICITATIONS ! VOUS PASSEZ EN 4ÈME ANNÉE ! 🎉";
                resultMessage.className = "text-lg md:text-xl mb-6 text-yellow-400 font-bold";
            } else {
                if (currentQuestionIndex > 10) {
                    finalGrade = gradeValues[9].grade;
                    finalRemark = gradeValues[9].remark;
                } else if (currentQuestionIndex > 5) {
                    finalGrade = gradeValues[4].grade;
                    finalRemark = gradeValues[4].remark;
                } else if (currentQuestionIndex > 3) {
                    finalGrade = gradeValues[2].grade;
                    finalRemark = gradeValues[2].remark;
                } else {
                    finalGrade = "Échec";
                    finalRemark = "À revoir";
                }
                resultMessage.textContent = "Continuez vos révisions et retentez l'examen !";
                resultMessage.className = "text-base md:text-lg mb-6 text-gray-300";
            }

            finalScoreDisplay.textContent = finalGrade;
            finalRemarkDisplay.textContent = finalRemark;
            currentGrade = { grade: finalGrade, remark: finalRemark };
            
            document.getElementById('stats-answered').textContent = currentQuestionIndex;
            const lifelinesCount = Object.values(lifelinesUsed).filter(v => v).length;
            document.getElementById('stats-lifelines').textContent = lifelinesCount;
            
            const lifelinesDetails = [];
            if (lifelinesUsed.fiftyFifty) lifelinesDetails.push("50:50");
            if (lifelinesUsed.audience) lifelinesDetails.push("Public");
            if (lifelinesUsed.phone) lifelinesDetails.push("Ami");
            document.getElementById('stats-lifelines-details').textContent = lifelinesDetails.join(', ') || "Aucun";
        }

        function sendResults() {
            const btn = document.getElementById('send-btn');
            btn.innerHTML = "ENVOI EN COURS...";
            btn.disabled = true;
            btn.classList.add('opacity-50');

            const lifelinesCount = Object.values(lifelinesUsed).filter(v => v).length;
            const lifelinesDetails = [];
            if (lifelinesUsed.fiftyFifty) lifelinesDetails.push("50:50");
            if (lifelinesUsed.audience) lifelinesDetails.push("Public");
            if (lifelinesUsed.phone) lifelinesDetails.push("Ami");

            const payload = {
                pseudo: userPseudo,
                grade: currentGrade ? currentGrade.grade : "Non évalué",
                remark: currentGrade ? currentGrade.remark : "Non évalué",
                questionsAnswered: currentQuestionIndex,
                lifelinesUsed: lifelinesCount,
                lifelinesDetails: lifelinesDetails.join(', ') || "Aucun",
                timestamp: new Date().toISOString(),
                recipient: "ia.tarek.kamergi@gmail.com"
            };

            setTimeout(() => {
                const subject = encodeURIComponent(`Résultat Examen 4ème Année Pharmacie - ${userPseudo}`);
                const body = encodeURIComponent(`Bonjour Professeur,\n\nVoici le résultat d'un étudiant à l'examen de Chimie Analytique :\n\n👤 Pseudo: ${userPseudo}\n📊 Note Finale: ${payload.grade}\n💬 Remarque: ${payload.remark}\n📝 Questions répondues: ${payload.questionsAnswered} / 15\n🛠️ Outils d'aide utilisés: ${payload.lifelinesUsed} / 3 (${payload.lifelinesDetails})\n🕐 Date: ${new Date().toLocaleString('fr-FR')}\n\nCordialement,\nApplication "Qui veut passer en 4ème année de pharmacie"`);
                window.location.href = `mailto:ia.tarek.kamergi@gmail.com?subject=${subject}&body=${body}`;
                btn.innerHTML = "✅ RÉSULTATS ENVOYÉS !";
                btn.classList.remove('opacity-50');
                setTimeout(() => { alert(`Les résultats ont été préparés pour l'envoi à ${payload.recipient}`); }, 500);
            }, 1500);
        }

        document.getElementById('user-pseudo').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') { startGame(); }
        });

        modalOverlay.addEventListener('click', function(e) {
            if (e.target === modalOverlay) { closeModal(); }
        });
    </script>
</body>
</html>

