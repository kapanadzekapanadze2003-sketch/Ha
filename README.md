# <!DOCTYPE html>
<html lang="ka">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MedTest Pro - სამედიცინო ტესტირების პლატფორმა</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <style>
        .dark-mode { background-color: #0f172a; color: #f8fafc; }
        .light-mode { background-color: #f8fafc; color: #0f172a; }
    </style>
</head>
<body class="dark-mode font-sans transition-colors duration-300 min-h-screen flex flex-col">

    <header class="border-b border-gray-700 p-4 flex justify-between items-center bg-slate-900/50 backdrop-blur">
        <h1 class="text-xl font-bold text-emerald-400 flex items-center gap-2">🩺 MedTest <span class="text-xs bg-emerald-500/20 text-emerald-400 px-2 py-0.5 rounded">Pro</span></h1>
        <div class="flex items-center gap-4">
            <span id="timerDisplay" class="font-mono text-lg font-bold text-amber-400">00:00:00</span>
            <button id="themeToggle" class="px-3 py-1 bg-gray-800 hover:bg-gray-700 text-sm rounded cursor-pointer border border-gray-600">🌓 რეჟიმი</button>
        </div>
    </header>

    <main class="flex-1 container mx-auto max-w-3xl p-4 flex flex-col justify-center">
        
        <section id="uploadSection" class="bg-slate-950/40 p-6 rounded-2xl border border-gray-800 text-center space-y-4">
            <h2 class="text-lg font-semibold">ატვირთეთ ტესტების ბაზა (.txt)</h2>
            <div class="border-2 border-dashed border-gray-700 rounded-xl p-8 hover:border-emerald-500 transition cursor-pointer relative">
                <input type="file" id="fileInput" accept=".txt" class="absolute inset-0 opacity-0 cursor-pointer">
                <p class="text-gray-400">ჩააგდეთ ფაილი აქ ან დააწკაპუნეთ ასატვირთად</p>
                <p class="text-xs text-gray-500 mt-2">ფორმატი: //// კითხვა, /// არასწორი, // სწორი</p>
            </div>
            <div id="uploadStatus" class="text-sm font-medium text-emerald-400 hidden"></div>
            
            <div id="modeSelection" class="hidden pt-4 border-t border-gray-800 space-y-4">
                <p class="text-sm text-gray-400">აირჩიეთ სამუშაო სივრცე:</p>
                <div class="grid grid-cols-2 gap-4">
                    <button onclick="startApp('practice')" class="p-4 bg-blue-600/20 hover:bg-blue-600/30 text-blue-400 border border-blue-500/30 rounded-xl font-medium cursor-pointer">🏋️ ვარჯიშის რეჟიმი</button>
                    <button onclick="startApp('exam')" class="p-4 bg-purple-600/20 hover:bg-purple-600/30 text-purple-400 border border-purple-500/30 rounded-xl font-medium cursor-pointer">⏱️ საგამოცდო სიმულატორი</button>
                </div>
            </div>
        </section>

        <section id="quizSection" class="hidden space-y-6 relative">
            
            <div class="flex justify-between items-center">
                <div class="text-xs text-gray-400 bg-slate-900 px-3 py-1.5 rounded-lg border border-gray-800">
                    კითხვა: <span id="currentQuestionNum" class="text-emerald-400 font-bold">0</span> / <span id="totalQuestionsNum">0</span>
                </div>
                
                <div class="relative">
                    <button id="menuBtn" class="p-2 hover:bg-gray-800 rounded-lg cursor-pointer">✨ მენიუ (•••)</button>
                    <div id="dropdownMenu" class="hidden absolute right-0 mt-2 w-64 bg-slate-900 border border-gray-700 rounded-xl p-4 shadow-xl z-50 space-y-3 text-sm">
                        <div>
                            <label class="block text-xs text-gray-400 mb-1">🎯 აირჩიე დიაპაზონი:</label>
                            <div class="flex gap-2">
                                <input type="number" id="rangeStart" placeholder="დან" class="w-1/2 bg-slate-800 p-1 rounded text-center border border-gray-700">
                                <input type="number" id="rangeEnd" placeholder="მდე" class="w-1/2 bg-slate-800 p-1 rounded text-center border border-gray-700">
                            </div>
                            <button onclick="applyRange()" class="w-full mt-2 bg-emerald-600 py-1 rounded text-xs cursor-pointer">დიაპაზონის მორგება</button>
                        </div>
                        <hr class="border-gray-800">
                        <div>
                            <label class="block text-xs text-gray-400 mb-1">✂️ დიაპაზონის ამოჭრა ბაზიდან:</label>
                            <div class="flex gap-2">
                                <input type="number" id="cutStart" placeholder="დან" class="w-1/2 bg-slate-800 p-1 rounded text-center border border-gray-700">
                                <input type="number" id="cutEnd" placeholder="მდე" class="w-1/2 bg-slate-800 p-1 rounded text-center border border-gray-700">
                            </div>
                            <button onclick="applyCut()" class="w-full mt-2 bg-rose-600 py-1 rounded text-xs cursor-pointer">ამოჭრა</button>
                        </div>
                        <hr class="border-gray-800">
                        <div>
                            <label class="block text-xs text-gray-400 mb-1">📍 კონკრეტული კითხვიდან გაგრძელება:</label>
                            <input type="number" id="skipToNum" placeholder="კითხვის # " class="w-full bg-slate-800 p-1 rounded text-center border border-gray-700 mb-2">
                            <button onclick="skipToQuestion()" class="w-full bg-blue-600 py-1 rounded text-xs cursor-pointer">გადასვლა</button>
                        </div>
                    </div>
                </div>
            </div>

            <div class="w-full bg-gray-800 h-2 rounded-full overflow-hidden">
                <div id="progressBar" class="bg-emerald-500 h-full w-0 transition-all duration-300"></div>
            </div>

            <div id="errorBanner" class="hidden flex justify-between items-center bg-amber-500/10 border border-amber-500/30 p-3 rounded-xl text-amber-400 text-sm">
                <span>⚠️ გაქვთ დაგროვილი შეცდომები.</span>
                <button onclick="reviewErrorsNow()" class="bg-amber-500 text-slate-950 px-3 py-1 rounded-lg font-bold text-xs cursor-pointer">შეცდომების გავლა ახლავე</button>
            </div>

            <div class="flex justify-between items-center text-xs text-gray-400 bg-slate-900/40 p-2 rounded-xl border border-gray-800/60">
                <label class="flex items-center gap-2 cursor-pointer">
                    <input type="checkbox" id="shuffleToggle" class="accent-emerald-500"> 🔀 ორმაგი არევა (Double Shuffle)
                </label>
                <label id="autoModeContainer" class="flex items-center gap-2 cursor-pointer">
                    <input type="checkbox" id="autoModeToggle" checked class="accent-emerald-500"> ⚡ ავტომატური გადასვლა
                </label>
            </div>

            <div class="bg-slate-900 border border-gray-800 p-6 rounded-2xl shadow-xl space-y-6">
                <p id="questionText" class="text-lg font-medium leading-relaxed">ტექსტი იტვირთება...</p>
                <div id="answersContainer" class="flex flex-col gap-3"></div>
            </div>

            <div class="flex justify-end">
                <button id="nextBtn" class="hidden bg-emerald-500 hover:bg-emerald-600 text-slate-950 font-bold px-6 py-2.5 rounded-xl cursor-pointer">შემდეგი ➡️</button>
            </div>
        </section>

        <section id="resultsSection" class="hidden bg-slate-900 border border-gray-800 p-8 rounded-2xl text-center space-y-6">
            <h2 class="text-2xl font-bold text-emerald-400">🎉 სესია დასრულდა!</h2>
            
            <div class="grid grid-cols-3 gap-4 py-4">
                <div class="bg-slate-950/50 p-4 rounded-xl border border-gray-800">
                    <p class="text-xs text-gray-400">სწორი პასუხი</p>
                    <p id="resCorrect" class="text-2xl font-mono font-bold text-emerald-400">0</p>
                </div>
                <div class="bg-slate-950/50 p-4 rounded-xl border border-gray-800">
                    <p class="text-xs text-gray-400">შეცდომა</p>
                    <p id="resWrong" class="text-2xl font-mono font-bold text-rose-400">0</p>
                </div>
                <div class="bg-slate-950/50 p-4 rounded-xl border border-gray-800">
                    <p class="text-xs text-gray-400">წარმატება</p>
                    <p id="resPercent" class="text-2xl font-mono font-bold text-amber-400">0%</p>
                </div>
            </div>

            <div class="bg-slate-950/40 p-4 rounded-xl border border-gray-800 text-left space-y-2">
                <p class="text-xs text-gray-400">⏱️ დახარჯული დრო (გაყინული): <span id="resTime" class="font-mono text-gray-200 text-sm font-bold"></span></p>
                <p id="motivationMessage" class="text-sm font-medium leading-relaxed pt-2 border-t border-gray-800 text-gray-200"></p>
                <p id="nightMessage" class="text-xs text-amber-400 font-bold hidden">💤 შეხედე საათს! ძილის დროა.</p>
            </div>

            <button onclick="location.reload()" class="w-full bg-gray-800 hover:bg-gray-700 py-3 rounded-xl font-medium cursor-pointer transition">🔄 ახალი ბაზის ატვირთვა</button>
        </section>

    </main>

    <script>
        // State Management (უსაფრთხო, ფუნქციური განახლების მოდელი)
        let state = {
            rawQuestions: [],     // ორიგინალი ბაზა
            activeQuestions: [],  // მიმდინარე აქტიური მასივი (ფილტრების გათვალისწინებით)
            errorPool: [],        // დაშვებული შეცდომების ბაზა
            currentIndex: 0,
            correctCount: 0,
            wrongCount: 0,
            isExamMode: false,
            isErrorReviewMode: false,
            savedIndexBeforeReview: 0,
            
            // ტაიმერის ცვლადები
            timerInterval: null,
            secondsElapsed: 0
        };

        // UI ელემენტები
        const ui = {
            themeToggle: document.getElementById('themeToggle'),
            fileInput: document.getElementById('fileInput'),
            uploadStatus: document.getElementById('uploadStatus'),
            modeSelection: document.getElementById('modeSelection'),
            uploadSection: document.getElementById('uploadSection'),
            quizSection: document.getElementById('quizSection'),
            resultsSection: document.getElementById('resultsSection'),
            menuBtn: document.getElementById('menuBtn'),
            dropdownMenu: document.getElementById('dropdownMenu'),
            questionText: document.getElementById('questionText'),
            answersContainer: document.getElementById('answersContainer'),
            nextBtn: document.getElementById('nextBtn'),
            currentQuestionNum: document.getElementById('currentQuestionNum'),
            totalQuestionsNum: document.getElementById('totalQuestionsNum'),
            progressBar: document.getElementById('progressBar'),
            errorBanner: document.getElementById('errorBanner'),
            shuffleToggle: document.getElementById('shuffleToggle'),
            autoModeToggle: document.getElementById('autoModeToggle'),
            timerDisplay: document.getElementById('timerDisplay')
        };

        // 🌓 თემის შეცვლა (Dark / Light)
        ui.themeToggle.addEventListener('click', () => {
            if (document.body.classList.contains('dark-mode')) {
                document.body.classList.replace('dark-mode', 'light-mode');
            } else {
                document.body.classList.replace('light-mode', 'dark-mode');
            }
        });

        // ⚙️ 3 წერტილის მენიუს ტოგლი
        ui.menuBtn.addEventListener('click', (e) => {
            e.stopPropagation();
            ui.dropdownMenu.classList.toggle('hidden');
        });
        document.addEventListener('click', () => ui.dropdownMenu.classList.add('hidden'));
        ui.dropdownMenu.addEventListener('click', (e) => e.stopPropagation());

        // 📂 ფაილის ატვირთვა და პარსინგი (ავტომატურად არ ირევა დასაწყისში)
        ui.fileInput.addEventListener('change', (e) => {
            const file = e.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(evt) {
                parseFileContent(evt.target.result);
            };
            reader.readAsText(file, 'UTF-8');
        });

        function parseFileContent(text) {
            const lines = text.split('\n');
            let questions = [];
            let currentQ = null;

            lines.forEach(line => {
                let trimmed = line.trim();
                if (!trimmed) return;

                if (trimmed.startsWith('////')) {
                    if (currentQ) questions.push(currentQ);
                    currentQ = { question: trimmed.replace('////', '').trim(), answers: [] };
                } else if (trimmed.startsWith('///') && currentQ) {
                    currentQ.answers.push({ text: trimmed.replace('///', '').trim(), isCorrect: false });
                } else if (trimmed.startsWith('//') && currentQ) {
                    currentQ.answers.push({ text: trimmed.replace('//', '').trim(), isCorrect: true });
                }
            });
            if (currentQ) questions.push(currentQ);

            if (questions.length > 0) {
                state.rawQuestions = JSON.parse(JSON.stringify(questions)); // ღრმა კოპირება
                state.activeQuestions = JSON.parse(JSON.stringify(questions));
                
                ui.uploadStatus.textContent = `ფაილი წარმატებით ჩაიტვირთა — ნაპოვნია ${questions.length} კითხვა`;
                ui.uploadStatus.classList.remove('hidden');
                ui.modeSelection.classList.remove('hidden');
            } else {
                alert('ფაილის ფორმატი არასწორია!');
            }
        }

        // 🚀 აპლიკაციის დაწყება (ვარჯიში ან გამოცდა)
        function startApp(mode) {
            state.isExamMode = (mode === 'exam');
            ui.uploadSection.classList.add('hidden');
            ui.quizSection.classList.remove('hidden');
            
            if (state.isExamMode) {
                document.getElementById('autoModeContainer').classList.add('hidden');
                ui.autoModeToggle.checked = false; // გამოცდაზე ყოველთვის მექანიკურია
                setupExamPrompt();
            }

            // ტაიმერის გაშვება
            startTimer();
            renderQuestion();
        }

        // ⏱️ ტაიმერის ფუნქციები
        function startTimer() {
            state.secondsElapsed = 0;
            clearInterval(state.timerInterval);
            state.timerInterval = setInterval(() => {
                state.secondsElapsed++;
                const hrs = String(Math.floor(state.secondsElapsed / 3600)).padStart(2, '0');
                const mins = String(Math.floor((state.secondsElapsed % 3600) / 60)).padStart(2, '0');
                const secs = String(state.secondsElapsed % 60).padStart(2, '0');
                ui.timerDisplay.textContent = `${hrs}:${mins}:${secs}`;
            }, 1000);
        }

        function stopTimer() {
            clearInterval(state.timerInterval);
        }

        // ⏱️ საგამოcom სიმულატორის საწყისი პარამეტრები
        function setupExamPrompt() {
            let count = prompt(`ბაზაში არის ${state.rawQuestions.length} კითხვა. რამდენი კითხვისგან გსურთ გამოცდის შექმნა?`, state.rawQuestions.length);
            count = parseInt(count);
            if (!count || count <= 0 || count > state.rawQuestions.length) count = state.rawQuestions.length;
            
            // გამოცდისას ავტომატურად ირევა ბაზა Fisher-Yates-ით
            let shuffled = JSON.parse(JSON.stringify(state.rawQuestions));
            shuffleArray(shuffled);
            state.activeQuestions = shuffled.slice(0, count);
        }

        // 🔀 Fisher-Yates Shuffle ალგორითმი
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
        }

        // 🎯 დიაპაზონის მორგება მენიუდან
        function applyRange() {
            const start = parseInt(document.getElementById('rangeStart').value) - 1;
            const end = parseInt(document.getElementById('rangeEnd').value);
            
            if (isNaN(start) || isNaN(end) || start < 0 || end > state.rawQuestions.length || start >= end) {
                alert('გთხოვთ მიუთითოთ ვალიდური დიაპაზონი');
                return;
            }
            state.activeQuestions = state.rawQuestions.slice(start, end);
            state.currentIndex = 0;
            renderQuestion();
            ui.dropdownMenu.classList.add('hidden');
        }

        // ✂️ ბაზიდან კითხვების ამოჭრა
        function applyCut() {
            const start = parseInt(document.getElementById('cutStart').value) - 1;
            const end = parseInt(document.getElementById('cutEnd').value);

            if (isNaN(start) || isNaN(end) || start < 0 || end > state.rawQuestions.length || start >= end) {
                alert('არასწორი ამოჭრის დიაპაზონი');
                return;
            }
            // ვფილტრავთ მასივს ინდექსების მიხედვით
            state.activeQuestions = state.rawQuestions.filter((_, idx) => idx < start || idx >= end);
            state.currentIndex = 0;
            renderQuestion();
            ui.dropdownMenu.classList.add('hidden');
        }

        // 📍 კონკრეტულ კითხვაზე გადასვლა
        function skipToQuestion() {
            const num = parseInt(document.getElementById('skipToNum').value) - 1;
            if (isNaN(num) || num < 0 || num >= state.activeQuestions.length) {
                alert('კითხვის ნომერი ვერ მოიძებნა მიმდინარე მასივში');
                return;
            }
            state.currentIndex = num;
            renderQuestion();
            ui.dropdownMenu.classList.add('hidden');
        }

        // 👁️ კითხვის რენდერი
        function renderQuestion() {
            if (state.activeQuestions.length === 0) return;
            
            // თუ მივედით ბოლოში
            if (state.currentIndex >= state.activeQuestions.length) {
                if (state.isErrorReviewMode) {
                    endErrorReview();
                    return;
                } else {
                    finishQuiz();
                    return;
                }
            }

            ui.nextBtn.classList.add('hidden');
            let currentQ = state.activeQuestions[state.currentIndex];

            // 🔀 Double Shuffle მექანიზმი (თუ ჩართულია)
            let currentAnswers = JSON.parse(JSON.stringify(currentQ.answers));
            if (ui.shuffleToggle.checked) {
                shuffleArray(currentAnswers);
            }

            // UI განახლება
            ui.currentQuestionNum.textContent = state.currentIndex + 1;
            ui.totalQuestionsNum.textContent = state.activeQuestions.length;
            ui.progressBar.style.width = `${((state.currentIndex) / state.activeQuestions.length) * 100}%`;
            
            ui.questionText.textContent = currentQ.question;
            ui.answersContainer.innerHTML = '';

            // პასუხების გენერირება
            currentAnswers.forEach((ans) => {
                const button = document.createElement('button');
                button.className = "w-full text-left p-4 bg-slate-800 hover:bg-slate-700/80 border border-gray-700 rounded-xl transition text-sm font-medium cursor-pointer flex justify-between items-center";
                button.innerHTML = `<span>${ans.text}</span>`;
                
                button.addEventListener('click', () => handleAnswer(button, ans, currentAnswers));
                ui.answersContainer.appendChild(button);
            });

            // ვარჯიშის რეჟიმში შეცდომების ბანერის კონტროლი
            if (!state.isExamMode && state.errorPool.length > 0 && !state.isErrorReviewMode) {
                ui.errorBanner.classList.remove('hidden');
            } else {
                ui.errorBanner.classList.add('hidden');
            }
        }

        // ⚡ პასუხის დამუშავება
        function handleAnswer(selectedBtn, chosenAns, allAnswers) {
            // ბლოკირება, რომ რამდენჯერმე არ დააჭიროს
            const buttons = ui.answersContainer.querySelectorAll('button');
            buttons.forEach(btn => btn.disabled = true);

            if (chosenAns.isCorrect) {
                selectedBtn.classList.remove('bg-slate-800', 'hover:bg-slate-700/80');
                selectedBtn.classList.add('bg-emerald-600/20', 'border-emerald-500', 'text-emerald-400');
                state.correctCount++;

                if (ui.autoModeToggle.checked && !state.isExamMode) {
                    // ავტომატური რეჟიმი: მყისიერი გადასვლა ლაგის გარეშე
                    state.currentIndex++;
                    renderQuestion();
                } else {
                    // მექანიკური რეჟიმი
                    ui.nextBtn.classList.remove('hidden');
                }
            } else {
                // შეცდომა!
                selectedBtn.classList.remove('bg-slate-800');
                selectedBtn.classList.add('bg-rose-600/20', 'border-rose-500', 'text-rose-400');
                state.wrongCount++;

                // ვამატებთ შეცდომების ბაზაში (დუბლირების გარეშე)
                let currentQ = state.activeQuestions[state.currentIndex];
                if (!state.errorPool.some(q => q.question === currentQ.question)) {
                    state.errorPool.push(currentQ);
                }

                // სწორი პასუხის მწვანედ განათება
                const indexInLayout = allAnswers.findIndex(a => a.isCorrect);
                if (indexInLayout !== -1) {
                    buttons[indexInLayout].classList.remove('bg-slate-800');
                    buttons[indexInLayout].classList.add('bg-emerald-600/20', 'border-emerald-500', 'text-emerald-400');
                }

                // შეცდომისას ავტომატური გადასვლა ყოველთვის ითიშება
                ui.nextBtn.classList.remove('hidden');
            }
        }

        // მექანიკური "შემდეგი" ღილაკის ივენთი
        ui.nextBtn.addEventListener('click', () => {
            state.currentIndex++;
            renderQuestion();
        });

        // ⚠️ შეცდომების გავლა ახლავე (პაუზის მექანიზმი)
        function reviewErrorsNow() {
            state.savedIndexBeforeReview = state.currentIndex;
            state.isErrorReviewMode = true;
            
            // დროებით ვაქტიურებთ მხოლოდ შეცდომების მასივს
            state.activeQuestions = JSON.parse(JSON.stringify(state.errorPool));
            state.currentIndex = 0;
            ui.errorBanner.classList.add('hidden');
            renderQuestion();
        }

        function endErrorReview() {
            state.isErrorReviewMode = false;
            state.errorPool = []; // ვასუფთავებთ გასწორებულ შეცდომებს
            
            // ვაბრუნებთ ძირითად მასივს და ზუსტ პოზიციას
            if (state.isExamMode) {
                 setupExamPrompt();
            } else {
                state.activeQuestions = state.rawQuestions; // ან მიმდინარე მორგებული დიაპაზონი
            }
            state.currentIndex = state.savedIndexBeforeReview;
            alert('შეცდომები შესწავლილია! ბრუნდებით ძირითად ტესტზე.');
            renderQuestion();
        }

        // 🏁 ტესტის სრული დასრულება (Quiz Finish)
        function finishQuiz() {
            stopTimer(); // დროის მყისიერი გაყინვა
            
            ui.quizSection.classList.add('hidden');
            ui.resultsSection.classList.remove('hidden');

            // საგამოცდო რეჟიმში უპასუხო/გამოტოვებული კითხვების დაანგარიშება
            if (state.isExamMode && state.currentIndex < state.activeQuestions.length) {
                let remaining = state.activeQuestions.length - state.currentIndex;
                state.wrongCount += remaining;
            }

            const totalPassed = state.correctCount + state.wrongCount;
            const errorPercent = totalPassed > 0 ? (state.wrongCount / totalPassed) * 100 : 0;
            const successPercent = totalPassed > 0 ? Math.round((state.correctCount / totalPassed) * 100) : 0;

            // შედეგების გამოტანა
            document.getElementById('resCorrect').textContent = state.correctCount;
            document.getElementById('resWrong').textContent = state.wrongCount;
            document.getElementById('resPercent').textContent = `${successPercent}%`;
            document.getElementById('resTime').textContent = ui.timerDisplay.textContent;

            // 🧠 მოტივაციური მესიჯების ალგორითმი
            const motivationPara = document.getElementById('motivationMessage');
            if (errorPercent < 10) {
                motivationPara.innerHTML = `🚀 <strong>შენი ჰიპოკამპი პიკზე მუშაობს! ბაზა უბრალოდ გაანადგურე. ამ შედეგით გამოცდაზე მხოლოდ ფორმალობისთვის თუ მიხვალ!</strong>`;
            } else {
                motivationPara.innerHTML = `🧠 <strong>მე ვარსებობ შენი წარმატებისთვის. ახლა მთავარია დოფამინის დონე აიმაღლო, ცოტა დაისვენო და კვლავ თავიდან ვცადოთ.</strong>`;
            }

            // ⏰ ღამის საათის შემოწმება (00:00 - 06:00)
            const currentHour = new Date().getHours();
            if (currentHour >= 0 && currentHour < 6) {
                document.getElementById('nightMessage').classList.remove('hidden');
            } else {
                document.getElementById('nightMessage').classList.add('hidden');
            }
        }

        // კლავიატურით მართვის მხარდაჭერა (კონცენტრაციისთვის)
        document.addEventListener('keydown', (e) => {
            if (ui.quizSection.classList.contains('hidden')) return;
            
            if (e.key === 'Enter' || e.key === ' ') {
                if (!ui.nextBtn.classList.contains('hidden')) {
                    ui.nextBtn.click();
                }
            }
            // ციფრებით პასუხის არჩევა (1, 2, 3, 4)
            if (['1', '2', '3', '4'].includes(e.key)) {
                const buttons = ui.answersContainer.querySelectorAll('button');
                const idx = parseInt(e.key) - 1;
                if (buttons[idx] && !buttons[idx].disabled) {
                    buttons[idx].click();
                }
            }
        });
    </script>
</body>
</html>
