const express = require("express");
const app = express();

app.use(express.json());

// 🔹 Simple Sentiment Logic
function analyzeSentiment(text) {
    text = text.toLowerCase();

    const positiveWords = ["good", "great", "excellent", "happy", "love", "awesome"];
    const negativeWords = ["bad", "worst", "sad", "hate", "angry", "poor"];

    let score = 0;

    positiveWords.forEach(word => {
        if (text.includes(word)) score++;
    });

    negativeWords.forEach(word => {
        if (text.includes(word)) score--;
    });

    if (score > 0) return "😊 Positive";
    if (score < 0) return "😡 Negative";
    return "😐 Neutral";
}

// 🔹 API
app.post("/analyze", (req, res) => {
    const text = req.body.text;
    const result = analyzeSentiment(text);
    res.json({ sentiment: result });
});

// 🔹 FRONTEND + BACKEND (Single File)
app.get("/", (req, res) => {
    res.send(`
<!DOCTYPE html>
<html>
<head>
<title>Sentiment Analysis</title>
<style>
body {
    font-family: Arial;
    text-align: center;
    background: #f4f4f4;
}

.container {
    margin-top: 100px;
}

textarea {
    width: 300px;
    height: 100px;
    padding: 10px;
}

button {
    padding: 10px;
    background: green;
    color: white;
    border: none;
    cursor: pointer;
}

.result {
    margin-top: 20px;
    font-size: 20px;
    font-weight: bold;
}
</style>
</head>
<body>

<div class="container">
    <h1>🧠 Sentiment Analysis</h1>
    
    <textarea id="text" placeholder="Enter your text..."></textarea><br><br>
    
    <button onclick="analyze()">Analyze</button>

    <div class="result" id="result"></div>
</div>

<script>
async function analyze() {
    const text = document.getElementById("text").value;

    const res = await fetch('/analyze', {
        method: 'POST',
        headers: {'Content-Type': 'application/json'},
        body: JSON.stringify({text})
    });

    const data = await res.json();
    document.getElementById("result").innerText = data.sentiment;
}
</script>

</body>
</html>
`);
});

// 🔹 START SERVER
app.listen(3000, () => {
    console.log("🚀 Server running at http://localhost:3000");
});
