<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>OpenMusic - Unlimited AI Song Generator</title>
    <style>
        :root {
            --bg-color: #0f0f11;
            --sidebar-bg: #18181c;
            --primary-color: #e5ff00;
            --text-main: #ffffff;
            --text-muted: #a1a1aa;
            --card-bg: #27272a;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            display: flex;
            height: 100vh;
            overflow: hidden;
        }

        /* Sidebar */
        .sidebar {
            width: 260px;
            background-color: var(--sidebar-bg);
            padding: 20px;
            display: flex;
            flex-direction: column;
            border-right: 1px solid #333;
        }

        .logo {
            font-size: 24px;
            font-weight: bold;
            color: var(--primary-color);
            margin-bottom: 40px;
        }

        .nav-item {
            padding: 12px 15px;
            margin-bottom: 10px;
            border-radius: 8px;
            cursor: pointer;
            transition: background 0.2s;
            font-weight: 500;
        }

        .nav-item:hover, .nav-item.active {
            background-color: #333;
        }

        /* Main Content */
        .main-content {
            flex-grow: 1;
            padding: 40px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
        }

        .header {
            margin-bottom: 30px;
        }

        .header h1 {
            font-size: 32px;
            margin-bottom: 10px;
        }

        /* Creation Area */
        .create-box {
            background-color: var(--card-bg);
            padding: 24px;
            border-radius: 16px;
            margin-bottom: 40px;
        }

        textarea {
            width: 100%;
            height: 100px;
            background-color: #18181c;
            border: 1px solid #444;
            color: white;
            padding: 15px;
            border-radius: 8px;
            resize: none;
            font-size: 16px;
            margin-bottom: 15px;
        }

        textarea:focus {
            outline: none;
            border-color: var(--primary-color);
        }

        .btn-generate {
            background-color: var(--primary-color);
            color: black;
            border: none;
            padding: 12px 24px;
            font-size: 16px;
            font-weight: bold;
            border-radius: 24px;
            cursor: pointer;
            transition: opacity 0.2s;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .btn-generate:hover {
            opacity: 0.9;
        }

        .btn-generate:disabled {
            background-color: #555;
            color: #888;
            cursor: not-allowed;
        }

        /* Results Area */
        .results {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .song-card {
            background-color: var(--sidebar-bg);
            padding: 15px 20px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border: 1px solid #333;
        }

        .song-info h3 {
            font-size: 16px;
            margin-bottom: 5px;
        }

        .song-info p {
            font-size: 13px;
            color: var(--text-muted);
        }

        .play-btn {
            background: none;
            border: 2px solid var(--primary-color);
            color: var(--primary-color);
            width: 40px;
            height: 40px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Loading Spinner */
        .loader {
            border: 3px solid #f3f3f3;
            border-top: 3px solid var(--primary-color);
            border-radius: 50%;
            width: 20px;
            height: 20px;
            animation: spin 1s linear infinite;
            display: none;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

    </style>
</head>
<body>

    <div class="sidebar">
        <div class="logo">🎵 OpenMusic</div>
        <div class="nav-item active">✨ Create</div>
        <div class="nav-item">📚 Library</div>
        <div class="nav-item">🔥 Explore</div>
        
        <div style="margin-top: auto;">
            <p style="color: var(--text-muted); font-size: 12px;">Unlimited Tier Active</p>
        </div>
    </div>

    <div class="main-content">
        <div class="header">
            <h1>Create a Song</h1>
            <p style="color: var(--text-muted);">Describe the song you want to hear. Be specific about genres and mood.</p>
        </div>

        <div class="create-box">
            <textarea id="promptInput" placeholder="A synthwave track about driving down a neon highway at midnight, female vocals..."></textarea>
            <button class="btn-generate" id="generateBtn" onclick="generateSong()">
                <span class="loader" id="loadingSpinner"></span>
                <span id="btnText">Create (Unlimited)</span>
            </button>
        </div>

        <h2>Your Generated Tracks</h2>
        <br>
        <div class="results" id="resultsArea">
            </div>
    </div>

    <script>
        function generateSong() {
            const prompt = document.getElementById('promptInput').value;
            if (!prompt) return alert("Please enter a prompt!");

            const btn = document.getElementById('generateBtn');
            const spinner = document.getElementById('loadingSpinner');
            const btnText = document.getElementById('btnText');
            const resultsArea = document.getElementById('resultsArea');

            // UI Loading state
            btn.disabled = true;
            spinner.style.display = 'block';
            btnText.innerText = 'Generating AI Music...';

            /* ========================================================================
            BACKEND INTEGRATION POINT
            ========================================================================
            This is where you would make a fetch() call to your Python/AI backend.
            Example:
            
            fetch('http://localhost:5000/generate', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ prompt: prompt })
            })
            .then(res => res.json())
            .then(data => playAudio(data.audioUrl))
            ========================================================================
            */

            // Simulating a wait time for the AI to generate the song (3 seconds)
            setTimeout(() => {
                // Reset UI
                btn.disabled = false;
                spinner.style.display = 'none';
                btnText.innerText = 'Create (Unlimited)';

                // Create a mock result card
                const songCard = document.createElement('div');
                songCard.className = 'song-card';
                
                // For demonstration, we just play a placeholder sound or do nothing.
                // In reality, the src would be the URL returned by your AI backend.
                songCard.innerHTML = `
                    <div class="song-info">
                        <h3>Generated Track #${Math.floor(Math.random() * 1000)}</h3>
                        <p>"${prompt}"</p>
                    </div>
                    <button class="play-btn" onclick="alert('In a real app, this would play the AI-generated MP3/WAV file!')">▶</button>
                `;

                // Add to top of list
                resultsArea.insertBefore(songCard, resultsArea.firstChild);
            }, 3000);
        }
    </script>
</body>
</html>
