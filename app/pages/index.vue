<template>
  <div class="container">
    <h1>🎤 Speech System</h1>

    <!-- TEXT INPUT -->
    <textarea 
      v-model="text" 
      placeholder="Type here or use microphone..."
    ></textarea>

    <!-- BUTTONS -->
    <div class="buttons">
      <button @click="speak">🔊 Text to Speech</button>
      <button @click="listen">🎤 Speech to Text</button>
      <button @click="stop">⛔ Stop</button>
    </div>

    <!-- OUTPUT -->
    <div class="output">
      <h3>Recognized Speech:</h3>
      <p>{{ transcript }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const text = ref('')
const transcript = ref('')
let recognition = null

// 🔊 TEXT TO SPEECH
const speak = () => {
  if (!process.client) return

  if (!text.value) return

  const speech = new SpeechSynthesisUtterance(text.value)
  speech.lang = 'en-US'

  window.speechSynthesis.cancel()
  window.speechSynthesis.speak(speech)
}

// 🎤 SPEECH TO TEXT (STABLE VERSION)
const listen = () => {
  if (!process.client) return

  const SpeechRecognition =
    window.SpeechRecognition || window.webkitSpeechRecognition

  if (!SpeechRecognition) {
    alert('❌ Use Google Chrome only')
    return
  }

  // stop old instance
  if (recognition) {
    recognition.stop()
    recognition = null
  }

  recognition = new SpeechRecognition()

  // ✅ IMPORTANT SETTINGS (NO ERROR)
  recognition.lang = 'en-US'
  recognition.continuous = false       // 🔥 FIX
  recognition.interimResults = false   // 🔥 FIX

  recognition.onstart = () => {
    console.log('🎤 Listening...')
  }

  recognition.onresult = (event) => {
    const result = event.results[0][0].transcript

    transcript.value = result
    text.value = result
  }

  recognition.onerror = (event) => {
    console.error('❌ Error:', event.error)

    if (event.error === 'not-allowed') {
      alert('⚠️ Allow microphone access')
    } else if (event.error === 'audio-capture') {
      alert('⚠️ No microphone detected')
    } else {
      console.log('Other error:', event.error)
    }
  }

  recognition.onend = () => {
    console.log('🛑 Finished (no auto-restart)')
  }

  recognition.start()
}

// ⛔ STOP
const stop = () => {
  if (!process.client) return

  window.speechSynthesis.cancel()

  if (recognition) {
    recognition.stop()
    recognition = null
  }

  console.log('🛑 Stopped')
}
</script>

<style>
.container {
  max-width: 500px;
  margin: auto;
  text-align: center;
  font-family: Arial;
}

textarea {
  width: 100%;
  height: 120px;
  margin-bottom: 10px;
  padding: 10px;
}

.buttons button {
  margin: 5px;
  padding: 10px 15px;
  cursor: pointer;
}

.output {
  margin-top: 20px;
}
</style>