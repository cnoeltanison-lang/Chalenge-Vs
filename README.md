Code
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mario Kart Challenge Dashboard</title>
    <style>
        :root {
            --primary-red: #e74c3c;
            --primary-green: #2ecc71;
            --primary-blue: #3498db;
            --dark-bg: #1e1e24;
            --gui-white: #f8f9fa;
        }

        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-image: url('https://unsplash.com');
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            font-family: 'Segoe UI', -apple-system, BlinkMacSystemFont, Roboto, sans-serif;
            overflow: hidden;
        }

        body::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(15, 15, 20, 0.65);
            z-index: 1;
        }

        /* GUI Main Console Window Box */
        .gui-console {
            position: relative;
            z-index: 2;
            background: var(--gui-white);
            border-radius: 16px;
            box-shadow: 0 24px 60px rgba(0,0,0,0.8);
            border: 4px solid var(--primary-red);
            max-width: 480px;
            width: 90%;
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }

        /* GUI Windows System Header Bar */
        .gui-header {
            background: #2c3e50;
            padding: 12px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid rgba(0,0,0,0.1);
        }

        .gui-title {
            color: #ffffff;
            font-weight: 700;
            font-size: 14px;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .gui-controls {
            display: flex;
            gap: 6px;
        }

        .gui-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: #7f8c8d;
        }
        .gui-dot.red { background: #fc5c65; }
        .gui-dot.yellow { background: #fed330; }
        .gui-dot.green { background: #26de81; }

        /* Main Workspace Display Content Panel */
        .gui-body {
            padding: 40px 30px;
            text-align: center;
            background: #ffffff;
        }

        /* Dialog Header Message Layout */
        .msg-text {
            color: #2c3e50;
            font-size: 20px;
            font-weight: 800;
            line-height: 1.5;
            margin-bottom: 35px;
            text-transform: uppercase;
        }

        /* Action Buttons Grid Component */
        .btn-group {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 16px;
            max-width: 320px;
            margin: 0 auto;
            position: relative;
        }

        .btn {
            padding: 16px;
            font-size: 16px;
            font-weight: 700;
            cursor: pointer;
            border: none;
            border-radius: 12px;
            text-transform: uppercase;
            transition: transform 0.2s, background 0.2s, box-shadow 0.2s;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.2);
        }

        .btn:active {
            transform: translateY(1px);
        }

        #accept {
            background: var(--primary-green);
            color: white;
        }

        #deny {
            background: var(--primary-red);
            color: white;
        }

        /* Button-Specific Flying and Fading Away Animation */
        .button-fly-fade {
            animation: btnFlyAway 0.85s forwards cubic-bezier(0.25, 1, 0.5, 1);
            pointer-events: none; /* Prevent double clicks while flying */
        }

        @keyframes btnFlyAway {
            0% { transform: scale(1) translate(0, 0) rotate(0deg); opacity: 1; }
            20% { transform: scale(0.9) translate(-50px, 50px) rotate(-10deg); opacity: 0.9; }
            100% { transform: scale(0.1) translate(1500px, -1500px) rotate(90deg); opacity: 0; visibility: hidden; }
        }

        .hidden {
            display: none !important;
        }

        /* Input Form Block Container */
        .input-wrapper {
            position: relative;
            margin-top: 10px;
        }

        .input-field {
            width: 100%;
            box-sizing: border-box;
            padding: 18px;
            font-size: 16px;
            font-weight: 600;
            border: 2px solid #e2e8f0;
            border-radius: 12px;
            outline: none;
            text-align: center;
            background: #f8fafc;
            color: #334155;
            transition: all 0.25s ease;
        }

        .input-field:focus {
            border-color: var(--primary-blue);
            background: #ffffff;
            box-shadow: 0 0 0 4px rgba(52, 152, 219, 0.2);
        }

        /* Dynamic Error Component UI */
        .error-badge {
            background: #fff5f5;
            border: 1px solid #fed7d7;
            color: var(--primary-red);
            font-size: 13px;
            font-weight: 700;
            padding: 10px;
            border-radius: 8px;
            margin-top: 16px;
            display: none;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        /* Window Shake Dynamic Action on Error */
        .shake {
            animation: shakeInput 0.4s ease-in-out;
        }

        @keyframes shakeInput {
            0%, 100% { transform: translateX(0); }
            20%, 60% { transform: translateX(-10px); }
            40%, 80% { transform: translateX(10px); }
        }

        /* Typewriter Animation Utility */
        .typewriter-text {
            display: inline-block;
            overflow: hidden;
            border-right: 3px solid var(--primary-blue);
            white-space: nowrap;
            margin: 0 auto;
            letter-spacing: 0.5px;
            width: 0;
            animation: typing 1.4s steps(24) forwards, blink-caret 0.75s infinite;
        }

        /* Record Board Screen Presentation Graphics */
        .time-card {
            background: #fff9f2;
            border: 2px dashed #f39c12;
            border-radius: 12px;
            padding: 20px;
            margin-top: 15px;
        }

        .time-display {
            font-size: 54px;
            font-weight: 900;
            color: #d35400;
            font-family: 'Courier New', Courier, monospace;
            letter-spacing: 1px;
            animation: flashTime 0.6s ease-in-out infinite alternate;
        }

        @keyframes typing {
            from { width: 0 }
            to { width: 100% }
        }

        @keyframes blink-caret {
            50% { border-color: transparent }
        }

        @keyframes flashTime {
            0% { opacity: 0.4; transform: scale(0.97); }
            100% { opacity: 1; transform: scale(1.03); }
        }
    </style>
</head>
<body>

    <!-- GUI Main Console Window Box -->
    <div class="gui-console" id="challengeBox">
        
        <!-- GUI Header Bar -->
        <div class="gui-header">
            <div class="gui-title">
                🏁 SYSTEM_CHALLENGE.EXE
            </div>
            <div class="gui-controls">
                <div class="gui-dot red"></div>
                <div class="gui-dot yellow"></div>
                <div class="gui-dot green"></div>
            </div>
        </div>

        <!-- Main Workspace Workspace Panel -->
        <div class="gui-body">
            
            <!-- Panel Screen 1: Dashboard Offer -->
            <div id="step-msg">
                <div class="msg-text">Hey Finish Mario Kart Challenge Finish Before Im Done An Be 1st</div>
                <div class="btn-group">
                    <button class="btn" id="accept">Accept</button>
                    <button class="btn" id="deny">Deny</button>
                </div>
            </div>

            <!-- Panel Screen 2: User Input Registry -->
            <div id="step-input" class="hidden">
                <div class="msg-text" style="margin-bottom: 20px;">
                    <span class="typewriter-text">Enter your email address</span>
                </div>
                <div class="input-wrapper">
                    <input type="email" class="input-field" id="emailInput" placeholder="name@example.com" autocomplete="off" required>
                </div>
                <div class="error-badge" id="errorMsg">Wrong email use real email</div>
            </div>

            <!-- Panel Screen 3: Output Metrics Presentation Layout -->
            <div id="step-complete" class="hidden">
                <div class="msg-text" style="margin-bottom: 10px; color: var(--primary-green);">⚡ Challenge Complete!</div>
                <div class="time-card">
                    <div class="time-display">1:42:06</div>
                </div>
            </div>

        </div>
    </div>

    <script>
        const challengeBox = document.getElementById('challengeBox');
        const stepMsg = document.getElementById('step-msg');
        const stepInput = document.getElementById('step-input');
        const stepComplete = document.getElementById('step-complete');
        const acceptBtn = document.getElementById('accept');
        const denyBtn = document.getElementById('deny');
        const emailInput = document.getElementById('emailInput');
        const errorMsg = document.getElementById('errorMsg');

        // Embedded Audio Layer Generator Node 
        function playChime() {
            const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            
            const osc1 = audioCtx.createOscillator();
            const gain1 = audioCtx.createGain();
            osc1.type = 'triangle';
            osc1.frequency.setValueAtTime(523.25, audioCtx.currentTime); 
            gain1.gain.setValueAtTime(0.15, audioCtx.currentTime);
            gain1.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.4);
            osc1.connect(gain1);
            gain1.connect(audioCtx.destination);
            osc1.start();
            osc1.stop(audioCtx.currentTime + 0.4);

            setTimeout(() => {
                const osc2 = audioCtx.createOscillator();
                const gain2 = audioCtx.createGain();
                osc2.type = 'triangle';
                osc2.frequency.setValueAtTime(659.25, audioCtx.currentTime); 
                gain2.gain.setValueAtTime(0.15, audioCtx.currentTime);
                gain2.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.6);
                osc2.connect(gain2);
                gain2.connect(audioCtx.destination);
                osc2.start();
                osc2.stop(audioCtx.currentTime + 0.6);
            }, 120);
        }

        // Action Response Deny Handler: Only the deny button flies away
        denyBtn.addEventListener('click', () => {
            denyBtn.classList.add('button-fly-fade');
            
            // Totally clear the button from code after animation finishes
            setTimeout(() => {
                denyBtn.remove();
            }, 850);
        });

        // Action Response Accept Handler
        acceptBtn.addEventListener('click', () => {
            stepMsg.classList.add('hidden');
            stepInput.classList.remove('hidden');
            emailInput.focus();
        });

        // Registry Form Core Submission Execution Node
        emailInput.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') {
                const emailValue = emailInput.value.trim();
                const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

                if (emailPattern.test(emailValue)) {
                    errorMsg.style.display = 'none';
                    emailInput.blur();
                    
                    playChime();

                    stepInput.classList.add('hidden');
                    stepComplete.classList.remove('hidden');

                    setTimeout(() => {
                        window.close();
                    }, 2500);
                    
                } else {
                    errorMsg.style.display = 'block';
                    emailInput.style.borderColor = 'var(--primary-red)';
                    challengeBox.classList.add('shake');
                    
                    setTimeout(() => {
                        challengeBox.classList.remove('shake');
                    }, 400);
                }
            }
        });

        emailInput.addEventListener('input', () => {
            errorMsg.style.display = 'none';
            emailInput.style.borderColor = '#e2e8f0';
        });
    </script>
</body>
</html>
