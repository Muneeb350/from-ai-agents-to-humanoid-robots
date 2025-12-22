---
title: "Chapter 1: Voice Command Processing with OpenAI Whisper"
description: "Using OpenAI Whisper for voice command processing in humanoid robots"
---

# Chapter 1: Voice Command Processing with OpenAI Whisper

## Learning Outcomes

By the end of this chapter, you will be able to:
- Understand Whisper architecture and speech recognition capabilities
- Implement real-time voice command recognition pipeline
- Process natural language voice commands for robot control
- Handle various accents, background noise, and speech variations
- Integrate voice processing with robot action systems

## Introduction to Voice Command Processing

Voice command processing enables natural human-robot interaction through spoken language. OpenAI Whisper provides state-of-the-art speech recognition capabilities that can be leveraged for humanoid robot control systems.

### Why Voice Processing for Humanoid Robots?

Humanoid robots benefit from voice interfaces because:
- Natural communication modality for humans
- Hands-free operation capability
- Intuitive command structure
- Accessibility for users with mobility limitations

### Overview of OpenAI Whisper

OpenAI Whisper is a general-purpose speech recognition model that:
- Demonstrates robust performance across multiple languages
- Handles various accents and background noise conditions
- Provides both speech recognition and speech translation capabilities
- Offers multiple model sizes for different computational requirements

## Whisper Architecture and Capabilities

### Model Architecture

Whisper is built on a transformer-based architecture that includes:
- An encoder that processes audio input
- A decoder that generates text output
- Attention mechanisms that enable robust recognition

### Available Model Sizes

Whisper provides multiple model sizes with different performance characteristics:

1. **Tiny**: Fastest processing, smallest model size, lower accuracy
2. **Base**: Good balance of speed and accuracy
3. **Small**: Better accuracy with moderate computational requirements
4. **Medium**: Higher accuracy for more complex recognition tasks
5. **Large**: Highest accuracy, best for challenging recognition scenarios

### Speech Recognition Pipeline

The typical Whisper speech recognition pipeline includes:

```
Audio Input → Preprocessing → Feature Extraction → Model Inference → Text Output
```

## Real-time Voice Processing Pipelines

### Audio Capture and Streaming

For real-time voice processing, we need to establish an audio capture pipeline:

```python
import pyaudio
import numpy as np
import threading
import queue

class AudioCapture:
    def __init__(self, sample_rate=16000, chunk_size=1024):
        self.sample_rate = sample_rate
        self.chunk_size = chunk_size
        self.audio_queue = queue.Queue()
        self.is_recording = False

    def start_capture(self):
        """Start audio capture in a separate thread"""
        self.is_recording = True
        audio_thread = threading.Thread(target=self._capture_audio)
        audio_thread.start()

    def _capture_audio(self):
        """Internal method to capture audio"""
        audio = pyaudio.PyAudio()

        stream = audio.open(
            format=pyaudio.paInt16,
            channels=1,
            rate=self.sample_rate,
            input=True,
            frames_per_buffer=self.chunk_size
        )

        while self.is_recording:
            data = stream.read(self.chunk_size)
            self.audio_queue.put(data)

        stream.stop_stream()
        stream.close()
        audio.terminate()

    def stop_capture(self):
        """Stop audio capture"""
        self.is_recording = False
```

### Audio Preprocessing

Audio preprocessing improves recognition accuracy:

```python
import webrtcvad
from scipy import signal

class AudioPreprocessor:
    def __init__(self):
        # Initialize WebRTC Voice Activity Detection
        self.vad = webrtcvad.Vad()
        self.vad.set_mode(1)  # Aggressiveness mode (0-3)

    def denoise_audio(self, audio_data):
        """Apply basic noise reduction"""
        # Convert to numpy array
        audio_array = np.frombuffer(audio_data, dtype=np.int16)

        # Apply simple noise reduction
        # (In practice, more sophisticated methods would be used)
        filtered_audio = signal.wiener(audio_array.astype(np.float64))

        return filtered_audio.astype(np.int16)

    def detect_voice_activity(self, audio_data, sample_rate=16000):
        """Detect if voice activity is present in audio chunk"""
        # WebRTC VAD requires specific frame sizes
        frame_duration = 30  # milliseconds
        frame_size = int(sample_rate * frame_duration / 1000) * 2  # 2 bytes per sample

        if len(audio_data) >= frame_size:
            # Check voice activity
            return self.vad.is_speech(audio_data[:frame_size], sample_rate)

        return False
```

### Whisper Integration

Integrating Whisper for real-time processing:

```python
import whisper
import torch
from transformers import pipeline

class WhisperProcessor:
    def __init__(self, model_size="base"):
        """Initialize Whisper model"""
        self.model_size = model_size
        self.model = whisper.load_model(model_size)

        # Check if CUDA is available
        if torch.cuda.is_available():
            self.model = self.model.cuda()

    def transcribe_audio(self, audio_data, language="en"):
        """Transcribe audio using Whisper"""
        # Convert audio to appropriate format
        audio_np = np.frombuffer(audio_data, dtype=np.int16).astype(np.float32) / 32768.0

        # Perform transcription
        result = self.model.transcribe(audio_np, language=language)

        return result["text"]

    def transcribe_with_timestamps(self, audio_data, language="en"):
        """Transcribe audio with word-level timestamps"""
        audio_np = np.frombuffer(audio_data, dtype=np.int16).astype(np.float32) / 32768.0

        # Use whisper's detailed transcription
        result = self.model.transcribe(audio_np, language=language, word_timestamps=True)

        return result
```

## Voice Command Classification

### Command Recognition System

To process voice commands effectively, we need a classification system:

```python
class VoiceCommandClassifier:
    def __init__(self):
        # Define known commands
        self.commands = {
            "move_forward": ["move forward", "go forward", "step forward", "forward"],
            "move_backward": ["move backward", "go backward", "step backward", "back"],
            "turn_left": ["turn left", "left", "rotate left"],
            "turn_right": ["turn right", "right", "rotate right"],
            "stop": ["stop", "halt", "freeze"],
            "speak": ["speak", "say", "tell me"],
            "help": ["help", "what can you do", "commands"]
        }

        # Create inverse mapping for faster lookup
        self.command_lookup = {}
        for command, phrases in self.commands.items():
            for phrase in phrases:
                self.command_lookup[phrase.lower()] = command

    def classify_command(self, text):
        """Classify voice command from transcribed text"""
        text_lower = text.lower().strip()

        # Direct match first
        if text_lower in self.command_lookup:
            return self.command_lookup[text_lower]

        # Fuzzy matching
        for command, phrases in self.commands.items():
            for phrase in phrases:
                if phrase in text_lower:
                    return command

        # If no match found, return None
        return None
```

### Intent Recognition

For more complex commands, we need intent recognition:

```python
class IntentRecognizer:
    def __init__(self):
        self.intent_patterns = {
            "navigation": {
                "patterns": [
                    r"go to (.+)",
                    r"move to (.+)",
                    r"navigate to (.+)",
                    r"go (.+)",
                    r"move (.+)"
                ]
            },
            "manipulation": {
                "patterns": [
                    r"pick up (.+)",
                    r"grab (.+)",
                    r"take (.+)",
                    r"hold (.+)"
                ]
            },
            "information": {
                "patterns": [
                    r"what is (.+)",
                    r"tell me about (.+)",
                    r"describe (.+)",
                    r"explain (.+)"
                ]
            }
        }

    def recognize_intent(self, text):
        """Recognize intent from text using pattern matching"""
        import re

        for intent, data in self.intent_patterns.items():
            for pattern in data["patterns"]:
                match = re.search(pattern, text.lower())
                if match:
                    return {
                        "intent": intent,
                        "parameters": match.groups(),
                        "confidence": 0.9  # High confidence for pattern matches
                    }

        return {
            "intent": "unknown",
            "parameters": [],
            "confidence": 0.0
        }
```

## Audio Preprocessing and Noise Reduction

### Noise Reduction Techniques

Audio preprocessing is crucial for accurate voice recognition:

```python
import librosa
from scipy import signal
import numpy as np

class AdvancedAudioPreprocessor:
    def __init__(self):
        pass

    def noise_reduction(self, audio_data, sr=16000):
        """Apply spectral noise reduction"""
        # Convert to numpy array if needed
        if isinstance(audio_data, bytes):
            audio_np = np.frombuffer(audio_data, dtype=np.int16).astype(np.float32)
        else:
            audio_np = audio_data.astype(np.float32)

        # Normalize audio
        audio_np = audio_np / np.max(np.abs(audio_np))

        # Apply spectral gating for noise reduction
        # This is a simplified version - in practice, more sophisticated methods would be used
        S = librosa.stft(audio_np)
        S_db = librosa.amplitude_to_db(np.abs(S))

        # Estimate noise floor
        noise_floor = np.mean(S_db[S_db < np.percentile(S_db, 25)])

        # Apply spectral gate
        S_reduced = S * (S_db > noise_floor + 10)

        # Reconstruct audio
        audio_denoised = librosa.istft(S_reduced)

        return audio_denoised

    def voice_activity_detection(self, audio_data, sr=16000):
        """Detect voice activity in audio"""
        # Use librosa for more sophisticated VAD
        # Calculate RMS energy
        rms = librosa.feature.rms(y=audio_data)[0]

        # Calculate zero crossing rate
        zcr = librosa.feature.zero_crossing_rate(audio_data)[0]

        # Voice activity threshold based on energy
        threshold = np.mean(rms) * 0.5  # Adjust as needed

        # Voice activity detected where energy is above threshold
        vad = rms > threshold

        return vad
```

### Echo Cancellation

For robot environments, echo cancellation may be needed:

```python
class EchoCancellation:
    def __init__(self, filter_length=2048):
        self.filter_length = filter_length
        self.filter_coeffs = np.zeros(filter_length)
        self.buffer = np.zeros(filter_length)

    def process(self, mic_signal, ref_signal, step_size=0.01):
        """Simple adaptive filter for echo cancellation"""
        # This is a simplified implementation
        # In practice, more sophisticated algorithms like NLMS would be used

        # Update buffer
        self.buffer = np.roll(self.buffer, -1)
        self.buffer[-1] = ref_signal

        # Estimate echo
        estimated_echo = np.dot(self.filter_coeffs, self.buffer)

        # Calculate error (clean signal)
        error = mic_signal - estimated_echo

        # Update filter coefficients using LMS algorithm
        self.filter_coeffs += step_size * error * self.buffer

        return error
```

## Integration with Robotic Systems

### Voice Command Handler

Integrating voice processing with robot control:

```python
class VoiceCommandHandler:
    def __init__(self):
        self.whisper_processor = WhisperProcessor("base")
        self.command_classifier = VoiceCommandClassifier()
        self.intent_recognizer = IntentRecognizer()
        self.preprocessor = AdvancedAudioPreprocessor()

        # Robot control interface (to be connected to actual robot)
        self.robot_interface = None

    def process_voice_command(self, audio_data):
        """Process complete voice command from audio to robot action"""
        try:
            # Preprocess audio
            processed_audio = self.preprocessor.noise_reduction(audio_data)

            # Transcribe using Whisper
            text = self.whisper_processor.transcribe_audio(processed_audio)

            # Classify command
            command = self.command_classifier.classify_command(text)

            if command:
                # Execute robot command
                self.execute_robot_command(command)
                return {"status": "success", "command": command, "text": text}
            else:
                # Try intent recognition for complex commands
                intent_result = self.intent_recognizer.recognize_intent(text)

                if intent_result["intent"] != "unknown":
                    self.execute_robot_intent(intent_result)
                    return {
                        "status": "success",
                        "intent": intent_result["intent"],
                        "parameters": intent_result["parameters"],
                        "text": text
                    }
                else:
                    return {"status": "unknown_command", "text": text}

        except Exception as e:
            return {"status": "error", "error": str(e)}

    def execute_robot_command(self, command):
        """Execute robot command based on classified voice command"""
        print(f"Executing robot command: {command}")

        # In a real implementation, this would send commands to the robot
        # For example:
        # if command == "move_forward":
        #     self.robot_interface.move_forward()
        # elif command == "turn_left":
        #     self.robot_interface.turn_left()

    def execute_robot_intent(self, intent_result):
        """Execute robot action based on recognized intent"""
        intent = intent_result["intent"]
        params = intent_result["parameters"]

        print(f"Executing robot intent: {intent} with params: {params}")

        # Execute intent-based actions
        # For example:
        # if intent == "navigation":
        #     location = params[0] if params else "unknown"
        #     self.robot_interface.navigate_to(location)
```

## Hands-on Exercises

### Exercise 1: Basic Whisper Setup

**Objective**: Set up OpenAI Whisper for voice recognition.

**Steps**:
1. Install required packages: `pip install openai-whisper torch`
2. Download a Whisper model: `whisper.load_model("base")`
3. Test with a sample audio file
4. Verify transcription accuracy

**Expected Outcome**: Working Whisper installation with basic transcription capability.

### Exercise 2: Real-time Audio Capture

**Objective**: Implement real-time audio capture and processing.

**Steps**:
1. Set up PyAudio for audio capture
2. Create audio streaming pipeline
3. Apply basic preprocessing
4. Test with live microphone input

**Expected Outcome**: Working real-time audio capture system.

### Exercise 3: Voice Command Recognition

**Objective**: Create a voice command recognition system.

**Steps**:
1. Implement voice command classifier
2. Add command recognition for robot actions
3. Test with various voice commands
4. Evaluate recognition accuracy

**Expected Outcome**: System that recognizes and classifies voice commands.

### Exercise 4: Integration with Robot Simulator

**Objective**: Integrate voice processing with a robot simulator.

**Steps**:
1. Create a simple robot simulator
2. Connect voice command handler to simulator
3. Test voice-controlled robot movement
4. Evaluate system responsiveness

**Expected Outcome**: Voice-controlled robot simulation system.

### Exercise 5: Advanced Voice Processing

**Objective**: Implement advanced audio preprocessing features.

**Steps**:
1. Add noise reduction capabilities
2. Implement voice activity detection
3. Add echo cancellation (if applicable)
4. Test in various acoustic environments

**Expected Outcome**: Robust voice processing system that works in different environments.

### Challenge Exercise: Multi-language Voice Commands

**Objective**: Extend system to support multiple languages.

**Steps**:
1. Implement language detection
2. Support multiple Whisper language models
3. Handle commands in different languages
4. Test with multilingual voice commands

**Expected Outcome**: Multi-language voice command processing system.