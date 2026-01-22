# Birhday
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday, [Her Name]! 🎂</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #ffeaa7, #fab1a0);
            color: #2d3436;
            text-align: center;
            margin: 0;
            padding: 20px;
            overflow-x: hidden;
        }
        h1 {
            color: #e17055;
            font-size: 3.5em;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
            animation: bounce 2s infinite;
        }
        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% { transform: translateY(0); }
            40% { transform: translateY(-10px); }
            60% { transform: translateY(-5px); }
        }
        .message {
            font-size: 1.8em;
            margin: 30px 0;
            line-height: 1.6;
        }
        .countdown {
            font-size: 1.5em;
            margin: 20px 0;
            color: #0984e3;
        }
        .gallery {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 15px;
            margin: 30px 0;
        }
        img {
            width: 250px;
            height: auto;
            border-radius: 15px;
            box-shadow: 0 6px 12px rgba(0,0,0,0.2);
            transition: transform 0.3s;
        }
        img:hover {
            transform: scale(1.05);
        }
        .surprise {
            margin: 30px 0;
        }
        button {
            background: #e17055;
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 1.2em;
            border-radius: 25px;
            cursor: pointer;
            transition: background 0.3s;
        }
        button:hover {
            background: #d63031;
        }
        #hidden-message {
            display: none;
            font-size: 1.5em;
            margin-top: 20px;
            color: #6c5ce7;
        }
        footer {
            margin-top: 50px;
            font-size: 1em;
            color: #636e72;
        }
    </style>
</head>
<body>
    <h1>Happy Birthday, [Her Name]! 🎉</h1>
    <div class="message">
        <p>To my incredible girlfriend, [Her Name], you light up my world every day. This is just a small way to celebrate how amazing you are. I love you more than words can say! Here's to another year of laughter, adventures, and unforgettable memories. 🎂❤️</p>
    </div>
    <div class="countdown" id="countdown">Counting down to your next birthday...</div>
    <div class="gallery">
        <!-- Replace with your actual image URLs (e.g., from Imgur or your photos) -->
        <img src="https://via.placeholder.com/250x250?text=Our+First+Date" alt="Memory 1">
        <img src="https://via.placeholder.com/250x250?text=Beach+Trip" alt="Memory 2">
        <img src="https://via.placeholder.com/250x250?text=Your+Smile" alt="Memory 3">
        <img src="https://via.placeholder.com/250x250?text=Adventure+Time" alt="Memory 4">
    </div>
    <div class="surprise">
        <button onclick="revealSurprise()">Click for a Special Surprise!</button>
        <div id="hidden-message">
            <p>You're the best thing that's ever happened to me. Can't wait for our future together! 💕</p>
            <!-- Optional: Embed a video or playlist here, e.g., <iframe src="https://www.youtube.com/embed/YOUR_VIDEO_ID" width="560" height="315"></iframe> -->
        </div>
    </div>
    <footer>
        <p>Created with all my love, [Your Name]. Happy Birthday! 🌟</p>
    </footer>

    <script>
        // Simple countdown to next birthday (adjust date)
        const nextBirthday = new Date('2025-01-01T00:00:00'); // Replace with her actual birthday year
        function updateCountdown() {
            const now = new Date();
            const diff = nextBirthday - now;
            if (diff > 0) {
                const days = Math.floor(diff / (1000 * 60 * 60 * 24));
                const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
                document.getElementById('countdown').innerText = `${days} days and ${hours} hours until your next birthday!`;
            } else {
                document.getElementById('countdown').innerText = "It's your birthday today! 🎈";
            }
        }
        updateCountdown();
        setInterval(updateCountdown, 1000 * 60 * 60); // Update hourly

        function revealSurprise() {
            document.getElementById('hidden-message').style.display = 'block';
        }
    </script>
</body>
</html>
