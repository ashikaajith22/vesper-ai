# vesper-ai
!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Vesper AI — Intelligent Assistant</title>
  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Outfit:wght@400;500;600;700&display=swap" rel="stylesheet">
  <!-- FontAwesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <!-- CSS Stylesheet -->
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="app-container">
    
    <!-- Sidebar -->
    <aside class="sidebar" id="sidebar">
      <div class="sidebar-header">
        <div class="brand-logo">
          <i class="fa-solid fa-wand-magic-sparkles"></i>
          <span>Vesper</span>
        </div>
        <button class="close-sidebar-btn" id="close-sidebar-btn" title="Close Sidebar">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <div class="new-chat-wrapper">
        <button class="new-chat-btn" id="new-chat-btn">
          <i class="fa-solid fa-plus"></i>
          <span>New Chat</span>
        </button>
      </div>

      <!-- Chat History List -->
      <div class="chat-history-container">
        <div class="history-section-title">Recent Chats</div>
        <div class="chat-history-list" id="chat-history-list">
          <!-- Dynamically populated via JS -->
        </div>
      </div>

      <!-- Sidebar Footer / Settings -->
      <div class="sidebar-footer">
        <div class="api-status-card">
          <div class="status-indicator-container">
            <span class="status-dot offline" id="status-dot"></span>
            <span class="status-text" id="status-text">Connecting...</span>
          </div>
          <div class="model-badge" id="model-badge">gemini-2.5-flash</div>
        </div>
        <button class="sidebar-action-btn" id="clear-all-btn" title="Clear all history">
          <i class="fa-regular fa-trash-can"></i>
          <span>Clear All Chats</span>
        </button>
      </div>
    </aside>

    <!-- Main Chat Container -->
    <main class="chat-main">
      
      <!-- Top Header -->
      <header class="chat-header">
        <div class="header-left">
          <button class="menu-toggle-btn" id="menu-toggle-btn" title="Open Sidebar">
            <i class="fa-solid fa-bars"></i>
          </button>
          <div class="header-title-container">
            <h2 class="header-chat-title" id="header-chat-title">New Chat</h2>
          </div>
        </div>
        <div class="header-actions">
          <button class="header-action-btn" id="theme-toggle-btn" title="Toggle Light/Dark Theme">
            <i class="fa-regular fa-sun" id="theme-icon"></i>
          </button>
          <button class="header-action-btn" id="clear-chat-btn" title="Reset current conversation">
            <i class="fa-solid fa-rotate-left"></i>
            <span>Reset Chat</span>
          </button>
        </div>
      </header>

      <!-- Message Viewport -->
      <div class="chat-body" id="chat-body">
        
        <!-- Welcome Screen (shown when chat is empty) -->
        <div class="welcome-screen" id="welcome-screen">
          <div class="welcome-logo">
            <i class="fa-solid fa-wand-magic-sparkles"></i>
          </div>
          <h1>Meet Vesper</h1>
          <p class="welcome-subtitle">Your beautiful, intelligent companion. How can I help you today?</p>
          
          <!-- Quick Suggestions Grid -->
          <div class="suggestions-grid">
            <div class="suggestion-card" data-prompt="Explain quantum computing in simple terms">
              <div class="suggestion-icon"><i class="fa-solid fa-microchip"></i></div>
              <div class="suggestion-content">
                <h3>Explain quantum computing</h3>
                <p>in simple terms</p>
              </div>
            </div>
            <div class="suggestion-card" data-prompt="Write a modern CSS layout template for a SaaS landing page using Flexbox and Grid">
              <div class="suggestion-icon"><i class="fa-solid fa-code"></i></div>
              <div class="suggestion-content">
                <h3>Write CSS layout</h3>
                <p>for a landing page</p>
              </div>
            </div>
            <div class="suggestion-card" data-prompt="Help me plan a 3-day weekend itinerary for Tokyo focusing on food and culture">
              <div class="suggestion-icon"><i class="fa-solid fa-compass"></i></div>
              <div class="suggestion-content">
                <h3>Tokyo Itinerary</h3>
                <p>for food & culture</p>
              </div>
            </div>
            <div class="suggestion-card" data-prompt="Brainstorm 5 creative, catchy names for a sustainable, eco-friendly clothing brand">
              <div class="suggestion-icon"><i class="fa-solid fa-lightbulb"></i></div>
              <div class="suggestion-content">
                <h3>Brainstorm brand names</h3>
                <p>for sustainable fashion</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Messages Container -->
        <div class="messages-container" id="messages-container">
          <!-- Dynamic message bubbles will go here -->
        </div>

        <!-- Typing Indicator -->
        <div class="typing-indicator-wrapper" id="typing-indicator-wrapper">
          <div class="typing-avatar">
            <i class="fa-solid fa-wand-magic-sparkles"></i>
          </div>
          <div class="typing-bubble">
            <span class="typing-dot"></span>
            <span class="typing-dot"></span>
            <span class="typing-dot"></span>
          </div>
        </div>

      </div>

      <!-- Bottom Chat Inputs -->
      <footer class="chat-footer">
        <div class="input-area-wrapper">
          <div class="input-container">
            <textarea 
              id="chat-input" 
              placeholder="Message Vesper..." 
              rows="1" 
              autocomplete="off"
            ></textarea>
            <button class="send-btn" id="send-btn" disabled title="Send message">
              <i class="fa-solid fa-arrow-up"></i>
            </button>
          </div>
          <div class="disclaimer-text">
            Vesper can make mistakes. Consider checking important information.
          </div>
        </div>
      </footer>

    </main>

  </div>

  <!-- JavaScript Application -->
  <script src="app.js"></script>
</body>
</html>
