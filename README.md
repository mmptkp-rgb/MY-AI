<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My AI</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: linear-gradient(135deg, #0f172a, #111827, #1e293b);
      color: white;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
    }

    .container {
      width: 90%;
      max-width: 800px;
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(255,255,255,0.1);
      border-radius: 25px;
      padding: 30px;
      backdrop-filter: blur(12px);
      box-shadow: 0 0 30px rgba(0,255,255,0.2);
      text-align: center;
    }

    h1 {
      font-size: 3rem;
      color: #38bdf8;
      margin-bottom: 10px;
    }

    p {
      color: #cbd5e1;
      margin-bottom: 25px;
    }

    .chat-box {
      height: 350px;
      overflow-y: auto;
      background: rgba(255,255,255,0.03);
      border-radius: 15px;
      padding: 15px;
      text-align: left;
      margin-bottom: 20px;
    }

    .message {
      padding: 12px;
      margin: 10px 0;
      border-radius: 12px;
      max-width: 80%;
    }

    .user {
      background: #2563eb;
      margin-left: auto;
    }

    .ai {
      background: #0ea5e9;
      color: white;
    }

    .input-area {
      display: flex;
      gap: 10px;
    }

    input {
      flex: 1;
      padding: 14px;
      border: none;
      border-radius: 12px;
      outline: none;
      font-size: 1rem;
    }

    button {
      padding: 14px 20px;
      border: none;
      border-radius: 12px;
      background: #06b6d4;
      color: white;
      font-size: 1rem;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background: #0891b2;
      transform: scale(1.05);
    }

    .footer {
      margin-top: 20px;
      color: #94a3b8;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>

  <div class="container">
    <h1>🤖 My AI</h1>
    <p>Your futuristic AI assistant</p>

    <div class="chat-box" id="chatBox">
      <div class="message ai">Hello! I am My AI. Ask me anything.</div>
    </div>

    <div class="input-area">
      <input type="text" id="userInput" placeholder="Type your message..." />
      <button onclick="sendMessage()">Send</button>
    </div>

    <div class="footer">
      Created by AARI 🚀
    </div>
  </div>

  <script>
    function sendMessage() {
      const input = document.getElementById('userInput');
      const chatBox = document.getElementById('chatBox');

      const userText = input.value.trim();

      if(userText === '') return;

      // User message
      const userMessage = document.createElement('div');
      userMessage.classList.add('message', 'user');
      userMessage.innerText = userText;
      chatBox.appendChild(userMessage);

      // AI reply
      const aiMessage = document.createElement('div');
      aiMessage.classList.add('message', 'ai');

      let response = '';

      const text = userText.toLowerCase();

      if(text.includes('hello') || text.includes('hi')) {
        response = 'Hello 👋 Welcome to My AI!';
      }
      else if(text.includes('your name')) {
        response = 'My name is My AI 🤖';
      }
      else if(text.includes('how are you')) {
        response = 'I am functioning perfectly 🚀';
      }
      else if(text.includes('robot')) {
        response = 'Robotics is awesome 🤖';
      }
      else if(text.includes('bye')) {
        response = 'Goodbye! Have a great day 😄';
      }
      else {
        response = 'Sorry, I am still learning.';
      }

      setTimeout(() => {
        aiMessage.innerText = response;
        chatBox.appendChild(aiMessage);
        chatBox.scrollTop = chatBox.scrollHeight;
      }, 500);

      input.value = '';
      chatBox.scrollTop = chatBox.scrollHeight;
    }

    document.getElementById('userInput').addEventListener('keypress', function(event) {
      if(event.key === 'Enter') {
        sendMessage();
      }
    });
  </script>

</body>
</html>
