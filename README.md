All Scriptable API documentation links in one page

index.html


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Scriptable API References</title>
  <style>
    body { 
      font-family: sans-serif; 
      margin: 0; 
      background: #f5f5f5; 
      transition: background 0.3s, color 0.3s; 
    }
    body.dark { 
      background: #1e1e1e; 
      color: #e0e0e0; 
    }
    .container { 
      max-width: 800px; 
      margin: 40px auto; 
      background: white; 
      padding: 30px; 
      border-radius: 8px; 
      box-shadow: 0 4px 12px rgba(0,0,0,0.1); 
      transition: background 0.3s, color 0.3s;
    }
    .container.dark { 
      background: #2a2a2a; 
      color: #e0e0e0; 
    }
    h1 { color: #222; }
    h1.dark { color: #f5f5f5; }
    ul { line-height: 1.8; padding-left: 20px; }
    li { margin-bottom: 8px; }
    a { text-decoration: none; color: #1a73e8; }
    a:hover { text-decoration: underline; }
    input[type="text"] {
      width: 100%;
      padding: 10px;
      margin-bottom: 20px;
      border-radius: 6px;
      border: 1px solid #ccc;
      font-size: 16px;
    }
    button {
      margin-bottom: 20px;
      padding: 8px 16px;
      font-size: 14px;
      cursor: pointer;
      border-radius: 6px;
      border: none;
      background: #1a73e8;
      color: white;
    }
    button:hover { background: #155ab6; }
  </style>
</head>
<body>
  <div class="container" id="mainContainer">
    <h1 id="title">Scriptable API References</h1>
    <p>Click any link below to open the official Scriptable documentation page:</p>
    <input type="text" id="searchBox" placeholder="Search APIs...">
    <button id="toggleTheme">Toggle Dark/Light Mode</button>
    <ul id="apiList">
      <li><a href="https://docs.scriptable.app/dictation" target="_blank">Dictation</a></li>
      <li><a href="https://docs.scriptable.app/dictation/#start" target="_blank">Dictation Start</a></li>
      <li><a href="https://docs.scriptable.app/device" target="_blank">Device</a></li>
      <li><a href="https://docs.scriptable.app/config" target="_blank">Config</a></li>
      <li><a href="https://docs.scriptable.app/args" target="_blank">Args</a></li>
      <li><a href="https://docs.scriptable.app/importmodule" target="_blank">ImportModule</a></li>
      <li><a href="https://docs.scriptable.app/listwidget" target="_blank">ListWidget</a></li>
      <li><a href="https://docs.scriptable.app/location" target="_blank">Location</a></li>
      <li><a href="https://docs.scriptable.app/message" target="_blank">Message</a></li>
      <li><a href="https://docs.scriptable.app/notification" target="_blank">Notification</a></li>
      <li><a href="https://docs.scriptable.app/quicklook" target="_blank">QuickLook</a></li>
      <li><a href="https://docs.scriptable.app/request" target="_blank">Request</a></li>
      <li><a href="https://docs.scriptable.app/script" target="_blank">Script</a></li>
      <li><a href="https://docs.scriptable.app/sfsymbol" target="_blank">SFSymbol</a></li>
      <li><a href="https://docs.scriptable.app/sharesheet" target="_blank">ShareSheet</a></li>
      <li><a href="https://docs.scriptable.app/speech" target="_blank">Speech</a></li>
      <li><a href="https://docs.scriptable.app/uuid" target="_blank">UUID</a></li>
      <li><a href="https://docs.scriptable.app/widgetstack" target="_blank">WidgetStack</a></li>
      <li><a href="https://docs.scriptable.app/webview" target="_blank">WebView</a></li>
      <li><a href="https://docs.scriptable.app/widgetspacer" target="_blank">WidgetSpacer</a></li>
      <li><a href="https://docs.scriptable.app/xmlparser" target="_blank">XMLParser</a></li>
    </ul>
  </div>

  <script>
    const searchBox = document.getElementById('searchBox');
    const apiList = document.getElementById('apiList');
    const toggleThemeBtn = document.getElementById('toggleTheme');
    const body = document.body;
    const container = document.getElementById('mainContainer');
    const title = document.getElementById('title');

    // Filter function
    searchBox.addEventListener('input', () => {
      const filter = searchBox.value.toLowerCase();
      const items = apiList.getElementsByTagName('li');
      for (let i = 0; i < items.length; i++) {
        const text = items[i].textContent.toLowerCase();
        items[i].style.display = text.includes(filter) ? '' : 'none';
      }
    });

    // Toggle dark/light theme
    toggleThemeBtn.addEventListener('click', () => {
      body.classList.toggle('dark');
      container.classList.toggle('dark');
      title.classList.toggle('dark');
    });
  </script>
</body>
</html>
