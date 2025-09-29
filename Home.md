Welcome to the Gee-birthday- wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Happy 28th Birthday, Gee!</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      /* Soft pink/orange gradient */
      background: linear-gradient(135deg, #ffecd2, #fcb69f); 
      text-align: center;
      color: #333;
      overflow-x: hidden;
      min-height: 100vh;
    }
    h1 {
      margin-top: 50px;
      font-size: 3em;
      color: #e63946; /* Vibrant Red */
      text-shadow: 2px 2px #fff;
    }
    h2 {
      color: #e63946;
      border-bottom: 2px solid #ffedec;
      padding-bottom: 10px;
    }
    .button-container {
      margin: 40px auto;
      display: flex;
      justify-content: center;
      gap: 20px;
      flex-wrap: wrap;
    }
    /* Button Styling */
    button {
      padding: 15px 25px;
      font-size: 1.1em;
      font-weight: 600;
      border: none;
      border-radius: 30px; /* Pill shape */
      cursor: pointer;
      background: #ff6b6b; /* Bright Coral */
      color: white;
      transition: 0.3s ease-in-out;
      box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    }
    button:hover {
      background: #ff4757;
      transform: translateY(-2px) scale(1.02);
      box-shadow: 0 6px 10px rgba(0, 0, 0, 0.15);
    }
    .content {
      margin-top: 30px;
      padding: 20px;
      max-width: 700px;
      margin-left: auto;
      margin-right: auto;
      background: white;
      border-radius: 12px;
      box-shadow: 0px 8px 20px rgba(0,0,0,0.1);
      display: none;
      animation: fadeIn 0.8s ease-in-out;
      text-align: left;
    }
    /* Removed img styles since there are no images */
    
    .memories-text {
        font-size: 1.15em;
        line-height: 1.8;
        padding: 10px;
        text-align: center; /* Center the unique memory message */
        font-style: italic;
        color: #555;
    }

    @keyframes fadeIn {
      from {opacity: 0; transform: translateY(20px);}
      to {opacity: 1; transform: translateY(0);}
    }

    /* Balloon styles for Prank */
    .balloon {
      position: absolute;
      bottom: -150px;
      font-size: 3em;
      animation: floatUp 6s linear forwards;
      z-index: 100;
      pointer-events: none;
    }
    @keyframes floatUp {
      from { transform: translateY(0) rotate(0deg); opacity: 1; }
      to { transform: translateY(-110vh) rotate(360deg); opacity: 0; }
    }
  </style>
</head>
<body>

  <h1>🎉 Happy 28th Birthday, Gee! 🎂</h1>

  <div class="button-container">
    <button onclick="showContent('letter')">Birthday Letter 💌</button>
    <button onclick="showContent('memories')">Memories 📸</button>
    <button onclick="showContent('gratitude')">Gratitude 🙏</button>
    <button onclick="prank()">Prank 😆</button>
  </div>

  <div id="letter" class="content">
    <h2>My Birthday Letter to You</h2>
    <p>
      **Hey gorgeous,** <br><br>
      You know I love you, right? I wish you a happy and beautiful birthday. I hope you know you're the best mom I know and the sweetest sister anyone could ask for... To more chaos and love!
      <br><br>
      You're little bird, <br>
      **Jonnah**
    </p>
  </div>

  <div id="memories" class="content">
    <h2>Our Memories</h2>
    <p class="memories-text">
        To more late night gossip and karaoke <br>
        Let's have less mental breakdowns <br>
        To more facts and nerdy stuff <br>
        I hope you know you have made each year special by being my best friend, not like I ever had a choice 😉
    </p>
  </div>

  <div id="gratitude" class="content">
    <h2>My Gratitude</h2>
    <p>
      Thank you for always being there for me through thick and thin. 
      I’m so grateful for all the laughter, advice, and **love** you’ve given me. 
      I wouldn’t trade you for the world. You truly are the best sister a person could ask for. 💖
    </p>
  </div>

  <script>
    const originalBackground = "linear-gradient(135deg, #ffecd2, #fcb69f)";

    function showContent(id) {
      // Hide all contents
      document.querySelectorAll('.content').forEach(div => {
        div.style.display = 'none';
      });
      // Show the selected one
      // NOTE: We changed the ID from 'pictures' to 'memories' here and in the button.
      document.getElementById(id).style.display = 'block';
    }

    function prank() {
      // Change background for the duration of the prank
      document.body.style.background = "linear-gradient(135deg, #ff6ec4, #7873f5)";

      // Generate balloons
      for (let i = 0; i < 20; i++) {
        let balloon = document.createElement("div");
        balloon.classList.add("balloon");
        balloon.innerHTML = "🎈";
        balloon.style.left = Math.random() * window.innerWidth + "px";
        balloon.style.fontSize = (Math.random() * 2 + 2) + "em";
        balloon.style.animationDuration = (Math.random() * 4 + 4) + "s";
        document.body.appendChild(balloon);

      
        // Remove after floating (7 seconds)
        setTimeout(() => {
          balloon.remove();
        }, 7000);
      }
      
      // Reset background color after the animation is done (e.g., 7.5 seconds)
      setTimeout(() => {
          document.body.style.background = originalBackground;
      }, 7500); 
    }
  </script>

</body>
</html>