<template>
  <div class="app-container">
    <!-- Header -->
    <header class="app-header">
      <div class="logo">
        <span class="status-indicator"></span>
        <h1>VisionAI</h1>
      </div>
      <div class="telemetry">
        <span class="stat-badge">{{ fps }} FPS</span>
        <span class="stat-badge">{{ latency }} ms</span>
      </div>
    </header>

    <!-- Main Viewfinder -->
    <div class="viewfinder-container">
      <!-- Loading Overlay -->
      <div class="loading-overlay" v-if="isLoading">
        <div class="spinner"></div>
        <h3>Carregant model d'IA...</h3>
        <p>Inferència local 100% offline.</p>
        <div class="progress-container">
          <div class="progress-bar" :style="{ width: loadingProgress + '%' }"></div>
        </div>
      </div>

      <!-- Video & Canvas Overlay -->
      <div class="video-wrapper">
        <video 
          ref="videoElement"
          autoplay 
          playsinline 
          muted 
          class="video-feed"
        ></video>
        <canvas 
          ref="canvasOverlay"
          class="canvas-overlay"
        ></canvas>
      </div>
    </div>

    <!-- Controls Panel -->
    <div class="controls-panel">
      <!-- Horizontal Controls Row -->
      <div class="controls-row">
        <!-- Text to Speech -->
        <button 
          :class="['control-btn', { active: ttsEnabled }]"
          @click="toggleTts"
        >
          <svg viewBox="0 0 24 24" class="icon">
            <path v-if="ttsEnabled" fill="currentColor" d="M14,3.23V5.29C16.89,6.15 19,8.83 19,12C19,15.17 16.89,17.85 14,18.71V20.77C18,19.86 21,16.28 21,12C21,7.72 18,4.14 14,3.23M16.5,12C16.5,10.23 15.5,8.71 14,7.97V16C15.5,15.29 16.5,13.77 16.5,12M3,9V15H7L12,20V4L7,9H3Z" />
            <path v-else fill="currentColor" d="M12,4L9.91,6.09L12,8.18M4.27,3L3,4.27L7.73,9H3V15H7L12,20V13.27L16.25,17.53C15.58,18.04 14.83,18.44 14,18.71V20.77C15.38,20.44 16.63,19.79 17.7,18.97L19.73,21L21,19.73L4.27,3M19,12C19,12.94 18.8,13.82 18.46,14.64L19.97,16.15C20.62,14.91 21,13.5 21,12C21,7.72 18,4.14 14,3.23V5.29C16.89,6.15 19,8.83 19,12M16.5,12C16.5,10.23 15.5,8.71 14,7.97V10.18L16.45,12.63C16.48,12.43 16.5,12.22 16.5,12Z" />
          </svg>
          <span class="btn-text">{{ ttsEnabled ? 'Veu' : 'Mútic' }}</span>
        </button>

        <select v-model="ttsLanguage" class="language-select" :disabled="!ttsEnabled">
          <option value="ca-ES">CAT</option>
          <option value="es-ES">ESP</option>
          <option value="en-US">ENG</option>
        </select>

        <!-- Action Button -->
        <button class="action-btn" @click="captureScan" :disabled="isLoading">
          <svg viewBox="0 0 24 24" class="icon">
            <path fill="currentColor" d="M4,4H7L9,2H15L17,4H20A2,2 0 0,1 22,6V18A2,2 0 0,1 20,20H4A2,2 0 0,1 2,18V6A2,2 0 0,1 4,4M12,7A5,5 0 0,0 7,12A5,5 0 0,0 12,17A5,5 0 0,0 17,12A5,5 0 0,0 12,7M12,9A3,3 0 0,1 15,12A3,3 0 0,1 12,15A3,3 0 0,1 9,12A3,3 0 0,1 12,9Z" />
          </svg>
          <span>Capturar</span>
        </button>
      </div>

      <!-- Snapshots Gallery -->
      <div class="snapshots-section" v-if="snapshots.length > 0">
        <div class="snapshots-scroll">
          <div v-for="snap in snapshots" :key="snap.id" class="snapshot-item">
            <img :src="snap.image" class="snapshot-img" />
            <span class="snapshot-time">{{ snap.time }}</span>
            <button class="delete-btn" @click="deleteSnapshot(snap.id)">×</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref, onMounted, onUnmounted } from 'vue';
import * as tf from '@tensorflow/tfjs';
import * as cocoSsd from '@tensorflow-models/coco-ssd';

interface DetectionResult {
  label: string;
  confidence: number;
}

interface Snapshot {
  id: number;
  image: string;
  time: string;
}

// References
const videoElement = ref<HTMLVideoElement | null>(null);
const canvasOverlay = ref<HTMLCanvasElement | null>(null);

// Telemetry & State
const fps = ref(0);
const latency = ref(0);
const detections = ref<DetectionResult[]>([]);
const snapshots = ref<Snapshot[]>([]);

// Loader
const isLoading = ref(true);
const loadingProgress = ref(0);

// Text-to-Speech
const ttsEnabled = ref(true);
const ttsLanguage = ref('ca-ES');
let lastSpokenItem = '';
let lastSpokenTime = 0;

// Model
let model: cocoSsd.ObjectDetection | null = null;
let animationFrameId: number | null = null;
let stream: MediaStream | null = null;

// FPS calculations
let fpsLastTime = performance.now();
let fpsFrames = 0;

// Catalan Translation Map for common objects
const translationMap: Record<string, string> = {
  'person': 'persona',
  'bicycle': 'bicicleta',
  'car': 'cotxe',
  'motorcycle': 'moto',
  'airplane': 'avió',
  'bus': 'autobús',
  'train': 'tren',
  'truck': 'camió',
  'boat': 'vaixell',
  'traffic light': 'semàfor',
  'fire hydrant': 'boca d\'incendis',
  'stop sign': 'senyal de stop',
  'parking meter': 'parquímetre',
  'bench': 'banc',
  'bird': 'ocell',
  'cat': 'gat',
  'dog': 'gos',
  'horse': 'cavall',
  'sheep': 'ovella',
  'cow': 'vaca',
  'elephant': 'elefant',
  'bear': 'os',
  'zebra': 'zebra',
  'giraffe': 'girafa',
  'backpack': 'motxilla',
  'umbrella': 'paragua',
  'handbag': 'bossa de mà',
  'tie': 'corbata',
  'suitcase': 'maleta',
  'frisbee': 'frisbee',
  'skis': 'esquís',
  'snowboard': 'snowboard',
  'sports ball': 'pilota',
  'kite': 'estel',
  'baseball bat': 'bat de beisbol',
  'baseball glove': 'guant de beisbol',
  'skateboard': 'monopatí',
  'surfboard': 'taula de surf',
  'tennis racket': 'raqueta de tennis',
  'bottle': 'ampolla',
  'wine glass': 'copa de vi',
  'cup': 'tassa',
  'fork': 'forquilla',
  'knife': 'ganivet',
  'spoon': 'cullera',
  'bowl': 'bol',
  'banana': 'plàtan',
  'apple': 'poma',
  'sandwich': 'entrepà',
  'orange': 'taronja',
  'broccoli': 'bròquil',
  'carrot': 'pastanaga',
  'hot dog': 'hot dog',
  'pizza': 'pizza',
  'donut': 'dònut',
  'cake': 'pastís',
  'chair': 'cadira',
  'couch': 'sofà',
  'potted plant': 'planta',
  'bed': 'llit',
  'dining table': 'taula de menjador',
  'toilet': 'lavabo',
  'tv': 'televisor',
  'laptop': 'ordinador portàtil',
  'mouse': 'ratolí',
  'remote': 'comandament',
  'keyboard': 'teclat',
  'cell phone': 'telèfon mòbil',
  'microwave': 'microones',
  'oven': 'forn',
  'toaster': 'tostadora',
  'sink': 'aigüera',
  'refrigerator': 'nevera',
  'book': 'llibre',
  'clock': 'rellotge',
  'vase': 'florera',
  'scissors': 'tisores',
  'teddy bear': 'osset de peluix',
  'hair drier': 'assecador de cabells',
  'toothbrush': 'cepell de dents'
};

const translateLabel = (label: string): string => {
  return translationMap[label] || label;
};

// Start inference loop
const startInferenceLoop = () => {
  const detectFrame = async () => {
    if (!videoElement.value || !canvasOverlay.value || !model || isLoading.value) {
      animationFrameId = requestAnimationFrame(detectFrame);
      return;
    }

    const video = videoElement.value;
    const canvas = canvasOverlay.value;

    if (video.readyState === video.HAVE_ENOUGH_DATA) {
      // Sync sizes
      if (canvas.width !== video.videoWidth || canvas.height !== video.videoHeight) {
        canvas.width = video.videoWidth;
        canvas.height = video.videoHeight;
      }

      const ctx = canvas.getContext('2d');
      if (ctx) {
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        const startTime = performance.now();
        
        try {
          const predictions = await model.detect(video, 4, 0.55);
          latency.value = Math.round(performance.now() - startTime);

          const list: DetectionResult[] = [];

          predictions.forEach(p => {
            const [x, y, w, h] = p.bbox;
            list.push({ label: p.class, confidence: p.score });

            // Beautiful minimal bounding box
            ctx.strokeStyle = '#38bdf8'; // Soft light blue
            ctx.lineWidth = 3;
            ctx.strokeRect(x, y, w, h);

            // Label background
            ctx.fillStyle = 'rgba(56, 189, 248, 0.85)';
            ctx.font = '500 13px system-ui, sans-serif';
            const translated = translateLabel(p.class).toUpperCase();
            const text = `${translated} ${(p.score * 100).toFixed(0)}%`;
            const textWidth = ctx.measureText(text).width;
            
            ctx.fillRect(x, y - 22, textWidth + 10, 22);

            // Label Text
            ctx.fillStyle = '#0f172a';
            ctx.fillText(text, x + 5, y - 6);
          });

          detections.value = list;

          // Speak detected item
          if (ttsEnabled.value && list.length > 0) {
            const top = list[0];
            const now = performance.now();
            if (top.confidence > 0.65 && (top.label !== lastSpokenItem || now - lastSpokenTime > 3500)) {
              speakItem(top.label, top.confidence);
            }
          }

        } catch (err) {
          console.error(err);
        }

        // FPS
        const nowTime = performance.now();
        fpsFrames++;
        if (nowTime > fpsLastTime + 1000) {
          fps.value = Math.round((fpsFrames * 1000) / (nowTime - fpsLastTime));
          fpsFrames = 0;
          fpsLastTime = nowTime;
        }
      }
    }

    animationFrameId = requestAnimationFrame(detectFrame);
  };

  detectFrame();
};

// TTS Speech
const speakItem = (label: string, score: number) => {
  if (!window.speechSynthesis) return;

  window.speechSynthesis.cancel();
  const name = translateLabel(label);
  const percent = Math.round(score * 100);

  let text = '';
  if (ttsLanguage.value === 'ca-ES') {
    text = `He detectat ${name}`;
  } else if (ttsLanguage.value === 'es-ES') {
    text = `He detectado ${name}`;
  } else {
    text = `Detected ${name}`;
  }

  const utterance = new SpeechSynthesisUtterance(text);
  utterance.lang = ttsLanguage.value;

  const voices = window.speechSynthesis.getVoices();
  const selectedVoice = voices.find(v => v.lang.startsWith(ttsLanguage.value.split('-')[0]));
  if (selectedVoice) utterance.voice = selectedVoice;

  window.speechSynthesis.speak(utterance);

  lastSpokenItem = label;
  lastSpokenTime = performance.now();
};

const toggleTts = () => {
  ttsEnabled.value = !ttsEnabled.value;
  if (!ttsEnabled.value && window.speechSynthesis) {
    window.speechSynthesis.cancel();
  }
};

// Camera Setup
const initCamera = async () => {
  isLoading.value = true;
  loadingProgress.value = 10;

  try {
    if (stream) {
      stream.getTracks().forEach(t => t.stop());
    }

    stream = await navigator.mediaDevices.getUserMedia({
      video: {
        facingMode: 'environment',
        width: { ideal: 640 },
        height: { ideal: 480 }
      },
      audio: false
    });

    loadingProgress.value = 40;

    if (videoElement.value) {
      videoElement.value.srcObject = stream;
      videoElement.value.onloadedmetadata = async () => {
        videoElement.value?.play();
        
        // Load model
        loadingProgress.value = 60;
        model = await cocoSsd.load({ base: 'lite_mobilenet_v2' });
        loadingProgress.value = 100;
        
        setTimeout(() => {
          isLoading.value = false;
          startInferenceLoop();
        }, 500);
      };
    }
  } catch (err) {
    console.error(err);
    alert('Permís de càmera denegat o error de maquinari.');
    isLoading.value = false;
  }
};

// Capture snapshot
const captureScan = () => {
  if (!videoElement.value || !canvasOverlay.value) return;

  const video = videoElement.value;
  const overlay = canvasOverlay.value;

  const canvas = document.createElement('canvas');
  canvas.width = video.videoWidth;
  canvas.height = video.videoHeight;

  const ctx = canvas.getContext('2d');
  if (ctx) {
    ctx.drawImage(video, 0, 0);
    ctx.drawImage(overlay, 0, 0);

    const dataUrl = canvas.toDataURL('image/jpeg');
    const newSnap: Snapshot = {
      id: Date.now(),
      image: dataUrl,
      time: new Date().toLocaleTimeString().slice(0, 5)
    };

    snapshots.value.unshift(newSnap);
    if (snapshots.value.length > 5) snapshots.value.pop();

    localStorage.setItem('snapshots_simple_v2', JSON.stringify(snapshots.value));
  }
};

const deleteSnapshot = (id: number) => {
  snapshots.value = snapshots.value.filter(s => s.id !== id);
  localStorage.setItem('snapshots_simple_v2', JSON.stringify(snapshots.value));
};

const loadSnapshots = () => {
  const data = localStorage.getItem('snapshots_simple_v2');
  if (data) {
    try {
      snapshots.value = JSON.parse(data);
    } catch (e) {
      localStorage.removeItem('snapshots_simple_v2');
    }
  }
};

onMounted(() => {
  loadSnapshots();
  
  if (window.speechSynthesis) {
    window.speechSynthesis.getVoices();
  }

  tf.setBackend('webgl').then(() => {
    initCamera();
  }).catch(() => {
    tf.setBackend('cpu').then(() => initCamera());
  });

  onUnmounted(() => {
    if (animationFrameId) cancelAnimationFrame(animationFrameId);
    if (stream) {
      stream.getTracks().forEach(t => t.stop());
    }
    if (window.speechSynthesis) {
      window.speechSynthesis.cancel();
    }
  });
});
</script>

<style scoped>
.app-container {
  background-color: #0f172a; /* Slate 900 */
  color: #f1f5f9;
  height: 100vh;
  max-height: 100vh;
  display: flex;
  flex-direction: column;
  font-family: system-ui, -apple-system, sans-serif;
  box-sizing: border-box;
  padding: 10px;
  overflow: hidden; /* Avoid all scrolling */
}

/* Header */
.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
  flex-shrink: 0;
  height: 32px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 6px;
}

.status-indicator {
  width: 8px;
  height: 8px;
  background-color: #10b981; /* Emerald 500 */
  border-radius: 50%;
  box-shadow: 0 0 6px #10b981;
}

.logo h1 {
  font-size: 1.1rem;
  font-weight: 700;
  margin: 0;
}

.telemetry {
  display: flex;
  gap: 6px;
}

.stat-badge {
  background-color: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.1);
  padding: 3px 6px;
  border-radius: 4px;
  font-size: 0.7rem;
  font-weight: 600;
  color: #94a3b8;
}

/* Viewfinder */
.viewfinder-container {
  position: relative;
  background-color: #020617;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.4);
  flex-grow: 1; /* Occupy remaining space dynamically */
  flex-shrink: 1; /* Shrink to prevent scrolling */
  margin-bottom: 8px;
  border: 1px solid rgba(255, 255, 255, 0.05);
  display: flex;
  align-items: center;
  justify-content: center;
}

.video-wrapper {
  position: relative;
  width: 100%;
  height: 100%;
}

.video-feed {
  width: 100%;
  height: 100%;
  object-fit: contain;
  display: block;
}

.canvas-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  object-fit: contain;
}



/* Loading Overlay */
.loading-overlay {
  position: absolute;
  inset: 0;
  background-color: rgba(15, 23, 42, 0.95);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  z-index: 10;
  padding: 16px;
  text-align: center;
}

.spinner {
  width: 32px;
  height: 32px;
  border: 3px solid rgba(56, 189, 248, 0.2);
  border-top-color: #38bdf8;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin-bottom: 12px;
}

.loading-overlay h3 {
  font-size: 1rem;
  margin: 0 0 4px 0;
}

.loading-overlay p {
  font-size: 0.8rem;
  color: #94a3b8;
  margin: 0 0 12px 0;
}

.progress-container {
  width: 150px;
  height: 4px;
  background-color: rgba(255, 255, 255, 0.1);
  border-radius: 2px;
  overflow: hidden;
}

.progress-bar {
  height: 100%;
  background-color: #38bdf8;
  width: 0%;
  transition: width 0.2s ease;
}

/* Controls Panel */
.controls-panel {
  background-color: rgba(30, 41, 59, 0.3);
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 12px;
  padding: 10px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex-shrink: 0; /* Never allow scroll container to grow out */
}

.controls-row {
  display: flex;
  gap: 8px;
  align-items: center;
}

.control-btn {
  flex: 1;
  background-color: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  color: #f1f5f9;
  border-radius: 8px;
  padding: 8px;
  font-family: inherit;
  font-size: 0.8rem;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  transition: all 0.2s ease;
  height: 38px;
  box-sizing: border-box;
}

.control-btn.active {
  background-color: rgba(16, 185, 129, 0.15);
  border-color: #10b981;
  color: #10b981;
}

.btn-text {
  white-space: nowrap;
}

.icon {
  width: 16px;
  height: 16px;
  flex-shrink: 0;
}

.language-select {
  background-color: #1e293b;
  border: 1px solid rgba(255, 255, 255, 0.1);
  color: #f1f5f9;
  border-radius: 8px;
  padding: 8px;
  font-family: inherit;
  font-size: 0.8rem;
  outline: none;
  cursor: pointer;
  height: 38px;
  box-sizing: border-box;
  text-align: center;
}

.action-btn {
  flex: 1.5;
  background-color: #38bdf8;
  color: #0f172a;
  border: none;
  border-radius: 8px;
  padding: 8px;
  font-family: inherit;
  font-size: 0.85rem;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  transition: opacity 0.2s ease;
  height: 38px;
  box-sizing: border-box;
}

.action-btn:active {
  opacity: 0.85;
}

/* Snapshots Section */
.snapshots-section {
  flex-shrink: 0;
}

.snapshots-scroll {
  display: flex;
  gap: 8px;
  overflow-x: auto;
  padding-bottom: 2px;
}

.snapshot-item {
  position: relative;
  flex-shrink: 0;
  width: 52px;
  height: 52px;
  border-radius: 6px;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.snapshot-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.snapshot-time {
  position: absolute;
  bottom: 1px;
  left: 1px;
  right: 1px;
  background-color: rgba(0, 0, 0, 0.7);
  color: #fff;
  font-size: 0.55rem;
  text-align: center;
  border-radius: 3px;
  padding: 0.5px 0;
}

.delete-btn {
  position: absolute;
  top: 1px;
  right: 1px;
  background-color: rgba(239, 68, 68, 0.85); /* Red 500 */
  color: white;
  border: none;
  border-radius: 50%;
  width: 14px;
  height: 14px;
  font-size: 9px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
</style>
