# 🎤 heysaraa - Text-to-Speech Web App

![GitHub Repo Size](https://img.shields.io/github/repo-size/yashh972/heysaraa)  


A simple and responsive **web application** that converts text input into **spoken Hindi** using the browser’s **SpeechSynthesis API**.

---

## 🔹 Features

- Responsive design for **desktop and mobile**  
- Converts **text to speech in Hindi**  
- Alerts the user if the input field is empty  
- Clean, user-friendly interface  

---

## 💻 How It Works

The app uses the **SpeechSynthesis API**:

```javascript
function convertToSpeech() {
    let text = document.getElementById('textInput').value;
    if (text === "") {
        alert("Bolo Bolo");
        return;
    }
    let utterance = new SpeechSynthesisUtterance(text);
    utterance.lang = "hi-IN"; // Hindi
    window.speechSynthesis.speak(utterance);
}
```
## Technologies Used

HTML5 – Structure

CSS3 – Styling and responsiveness

JavaScript – Speech synthesis functionality
