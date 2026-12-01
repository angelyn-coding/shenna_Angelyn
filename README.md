<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#073b66">
  <meta name="description" content="A child-friendly 50-level treasure hunt learning game about data structures and algorithms.">
  <link rel="manifest" href="manifest.json">
  <link rel="icon" href="icons/icon.svg" type="image/svg+xml">image/svg+xml">
  <link rel="icon" href="icons/icon.svg" type="image/svg+xml">
  <title>Treasure Hunt Island</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="ambient" aria-hidden="true"><span>✦</span><span>✧</span><span>✦</span><span>✧</span></div>
  <header class="topbar">
    <a class="brand" href="#" aria-label="Treasure Hunt Island home"><span class="brand-icon">🧭</span><span>Treasure Hunt <b>Island</b></span></a>
    <div class="top-stats"><span>🪙 <b id="coinCount">0</b></span><span>❤️ <b id="lifeCount">3</b></span><button id="installAppBtn" class="quiet-btn install-app-btn" hidden>Install App</button></div>
  </header>

  <main>
    <section id="welcomeScreen" class="screen welcome-screen">
      <div class="welcome-art">
        <div class="sun"></div><div class="cloud cloud-a"></div><div class="cloud cloud-b"></div>
        <div class="sea"></div><div class="island"></div><div class="palm palm-one">🌴</div><div class="palm palm-two">🌴</div>
        <div class="welcome-chest">🧰</div><div class="explorer">🧑‍🌾</div>
        <span class="float-coin coin-a">🪙</span><span class="float-coin coin-b">✨</span>
      </div>
      <div class="welcome-copy">
        <p class="eyebrow">A 50-LEVEL LEARNING ADVENTURE</p>
        <h1>Treasure Hunt <span>Island</span></h1>
        <p class="story">Welcome, brave Explorer! Sail through five magical islands, solve clever challenges, collect knowledge coins, and unlock the Grand Treasure Chest.</p>
        <form id="startForm" class="name-form">
          <label for="playerName">What should we call you, Explorer?</label>
          <input id="playerName" maxlength="18" placeholder="Enter your name" autocomplete="given-name" required>
          <button class="primary-btn" type="submit">Start the Adventure <span>→</span></button>
        </form>
        <p class="small-note">Friendly challenges • Helpful hints • Save your progress</p>
      </div>
    </section>

    <section id="mapScreen" class="screen map-screen hidden">
      <div class="section-heading">
        <div><p class="eyebrow">ARCHIPELAGO OF KNOWLEDGE</p><h2>Choose your next adventure, <span id="mapPlayer">Explorer</span>!</h2></div>
        <div class="map-actions"><button id="newPlayerBtn" class="quiet-btn">＋ New Player</button><button id="resetBtn" class="quiet-btn" title="Reset saved progress">↻ Reset</button></div>
      </div>
      <div class="map-wrap">
        <div class="map-ocean"></div>
        <svg class="route" viewBox="0 0 1000 480" preserveAspectRatio="none" aria-hidden="true">
          <path d="M90 350 C160 230 210 190 300 210 S420 370 500 300 S650 100 720 155 S850 340 920 230" />
        </svg>
        <div id="islandGrid" class="island-grid"></div>
        <div class="map-legend"><span>🔒 Locked</span><span>🟡 Available</span><span>✨ Completed</span></div>
      </div>
      <div class="level-panel">
        <div><p class="eyebrow">YOUR JOURNEY</p><h3 id="progressTitle">Ready to explore?</h3><p id="progressText">Complete each challenge to unlock the next level.</p></div>
        <div class="progress-track"><div id="progressFill"></div></div>
      </div>
      <section class="records-grid">
        <article class="records-card">
          <div class="records-heading"><div><p class="eyebrow">YOUR ADVENTURE LOG</p><h3>Game History</h3></div><span>📜</span></div>
          <p class="records-subtitle">Your latest completed challenges and rewards.</p>
          <div id="historyList" class="history-list"><p class="empty-record">Your completed levels will appear here.</p></div>
        </article>
        <article class="records-card">
          <div class="records-heading"><div><p class="eyebrow">LOCAL LEADERBOARD</p><h3>Player Ranking</h3></div><span>🏅</span></div>
          <p class="records-subtitle">Ranked by completed levels, then knowledge coins. Saved in this browser.</p>
          <div id="playerRank" class="player-rank">Your rank will appear after you start playing.</div>
          <ol id="leaderboardList" class="leaderboard-list"><li class="empty-record">Play to join the leaderboard.</li></ol>
        </article>
      </section>
    </section>

    <section id="gameScreen" class="screen game-screen hidden">
      <div class="game-top">
        <button id="backToMap" class="quiet-btn">← Map</button>
        <div class="level-meta"><span id="islandLabel">Beginner Island</span><b id="levelLabel">LEVEL 1 / 50</b></div>
        <div class="game-stats"><span>🪙 <b id="gameCoins">0</b></span><span>❤️ <b id="gameLives">3</b></span></div>
      </div>
      <div class="game-layout">
        <aside class="adventure-side">
          <div class="scene-card" id="sceneCard">
            <div class="scene-sun"></div><div class="scene-land"></div><div class="scene-palm">🌴</div>
            <div class="scene-explorer">🧑‍🌾</div><div class="scene-treasure">🧰</div><div class="scene-sparkle">✨</div>
          </div>
          <div class="island-info"><span id="islandEmoji">🏝️</span><div><h3 id="islandName">Beginner Island</h3><p id="islandFocus">Ordering, counting & patterns</p></div></div>
          <div class="level-progress"><div><span>Level progress</span><b id="levelProgressText">1 of 10</b></div><div class="mini-track"><div id="levelProgressFill"></div></div></div>
        </aside>
        <article class="challenge-card">
          <div class="challenge-heading"><span class="question-badge">🧠 Challenge</span><span id="difficultyTag" class="difficulty-tag">Beginner</span></div>
          <h2 id="questionText">Loading your challenge…</h2>
          <p id="questionExtra" class="question-extra"></p>
          <div id="answerOptions" class="answer-options"></div>
          <div class="hint-box"><span>💡</span><div><b>Helpful hint</b><p id="hintText"></p></div></div>
          <div id="feedback" class="feedback" aria-live="polite"></div>
          <div class="challenge-actions"><button id="hintBtn" class="quiet-btn">Show hint</button><button id="submitAnswer" class="primary-btn" disabled>Check Answer</button></div>
        </article>
      </div>
    </section>

    <section id="completeScreen" class="screen complete-screen hidden">
      <div class="celebration">🎉</div><p class="eyebrow">ISLAND CLEARED!</p><h2 id="completeTitle">Amazing work, Explorer!</h2>
      <p id="completeText">You completed this island.</p><div class="reward-chest">🏆</div>
      <div class="complete-stats"><span>🪙 <b id="completeCoins">0</b> coins collected</span><span>✨ <b id="completeLevels">10</b> levels complete</span></div>
      <button id="continueBtn" class="primary-btn">Continue Adventure →</button>
      <button id="completeMapBtn" class="quiet-btn">Back to Island Map</button>
    </section>

    <section id="victoryScreen" class="screen victory-screen hidden">
      <div class="victory-sky"><span>✨</span><span>🌟</span><span>✨</span></div>
      <p class="eyebrow">THE GRAND TREASURE IS YOURS</p><h1>Legendary Explorer!</h1>
      <p>You sailed across all five islands and completed all 50 challenges. Your curiosity and clever thinking unlocked the Grand Treasure Chest!</p>
      <div class="grand-chest">🧰💎🪙</div><div class="complete-stats"><span>🪙 <b id="finalCoins">0</b> knowledge coins</span><span>🏝️ 5 islands explored</span></div>
      <button id="playAgainBtn" class="primary-btn">Sail Again ↻</button>
    </section>
  </main>
  <footer>Made for curious explorers • Learn, play, and keep going!</footer>
  <div id="toast" class="toast" role="status"></div>
  <script src="script.js"></script>
  <script src="pwa.js"></script>
</body>
</html>
