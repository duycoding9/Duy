<div class="text-input">
    <div class="field-wrapper">
        <textarea class="from-text" placeholder="Masukkan teks..."></textarea>
        <div class="actions">
            <button class="action-btn" onclick="speakText('from')">🔊</button>
        </div>
    </div>
    <div class="field-wrapper">
        <textarea class="to-text" placeholder="Terjemahan..." readonly></textarea>
        <div class="actions">
            <button class="action-btn" onclick="speakText('to')">🔊</button>
            <button class="action-btn" id="copy-btn">📋 Salin</button>
        </div>
    </div>
</div>
// Fungsi Salin Teks
const copyBtn = document.querySelector("#copy-btn");
copyBtn.addEventListener("click", () => {
    if(toText.value) {
        navigator.clipboard.writeText(toText.value);
        alert("Teks berhasil disalin ke clipboard!");
    }
});

// Fungsi Suara (Text-to-Speech)
function speakText(type) {
    let text = "";
  
    let lang = "";

    if(type === 'from') {
        text = fromText.value;
        lang = selectTag[0].value;
    } else {
        text = toText.value;
        lang = selectTag[1].value;
    }

    if(text) {
        const utterance = new SpeechSynthesisUtterance(text);
        utterance.lang = lang; // Mengatur bahasa suara
        speechSynthesis.speak(utterance);
    }
}
.field-wrapper {
    position: relative;
    width: 100%;
}

.actions {
    position: absolute;
    bottom: 10px;
    right: 10px;
    display: flex;
    gap: 5px;
}

.action-btn {
    background: #f1f2f6;
    color: #2d3436;
    padding: 5px 10px;
    font-size: 12px;
    border: 1px solid #dfe6e9;
}

.action-btn:hover {
    background: #dfe6e9;
}
