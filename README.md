Project Summary: ShakeAI (Zara)
ShakeAI is a high-performance, context-aware voice agent named Zara, designed to provide a completely hands-free WhatsApp experience. Unlike traditional assistants that require a button press for every command, ShakeAI uses a unique Volume + Double Shake gesture to initiate a persistent AI session.
Key Innovations:
•
Persistent Agent Architecture: Shake only once. Zara enters an "Always-On" mode, listening continuously for commands until you say "Stop."
•
Hybrid Implementation: Combines a ForegroundService for the UI, an invisible Activity for 100% microphone reliability on Android 14, and an AccessibilityService for deep control inside WhatsApp.
•
Performance Engine: Features in-memory contact caching and background command parsing, reducing execution time from seconds to milliseconds.
•
Contextual Intelligence: Zara remembers who you are talking to. You can say "Zara, message Aravind" followed by "Type I am here" and "Send" without ever repeating the name.
# ShakeAI - Zara Voice Agent 🧠🎙️

ShakeAI is a next-generation, context-aware voice assistant for Android that allows you to control your phone—specifically WhatsApp—entirely through natural voice commands. Triggered by a unique physical gesture, Zara (the AI persona) provides a seamless, hands-free experience.

## 🚀 Features

- **Gesture Activation**: Instant trigger using `Volume Button + Double Shake`.
- **Always-On Listening**: No need to re-trigger. Zara stays active and listens for follow-up commands automatically.
- **Strict Wake-Word Detection**: Responsive to "Zara", "Hey Zara", or "Shake AI".
- **Contextual Memory**: remembers the current contact and app state for fluid conversations.
- **Deep WhatsApp Automation**:
    - Open specific chats: *"Zara, chat with Manikandan"*
    - Voice Drafting: *"Type I'll be there in 10 minutes"*
    - Accurate Sending: *"Zara, send the message"*
    - Navigation: *"Zara, go back"* or *"Scroll down"*
- **Performance Optimized**: Under 300ms from speech recognition to action execution using in-memory caching.
- **Android 14 Ready**: Fully compatible with the latest Google security and foreground service restrictions.

## 🛠️ Architecture

ShakeAI uses a sophisticated multi-component architecture:
1. **Foreground Service**: Manages the persistent floating AI Orb overlay.
2. **Invisible Speech Activity**: A transparent host that ensures stable `SpeechRecognizer` performance.
3. **Accessibility Service**: The "Hands" of Zara, allowing her to interact with UI elements inside WhatsApp.
4. **Agent Session Manager**: Tracks variables like `currentContact` and `draftMessage` to provide context awareness.

## 📱 Permissions Required

To function correctly, the app requires:
- **Microphone**: For voice recognition.
- **Contacts**: To search your phonebook for names.
- **Display Over Other Apps**: To show the floating AI Orb.
- **Accessibility Service**: To automate actions inside WhatsApp (typing/clicking).
- **Phone**: For the "Call him" functionality.

## 📥 Installation & Setup

1. Clone the repository.
2. Build and install the APK on an Android device (API 26+).
3. Open the app and grant all requested permissions (Microphone, Contacts, Overlay).
4. **Crucial**: Go to `Settings > Accessibility` and enable **ShakeAI WhatsApp Agent**.
5. Shake your phone to meet Zara!

## 🗣️ Example Commands

- *"Zara, open WhatsApp"*
- *"Hey Zara, message Akash"*
- *"Type I'm busy right now, call you later"*
- *"Zara, send message"*
- *"Call him"*
- *"Zara, scroll down"*
- *"Stop / Goodbye"*

## 👨‍💻 Technologies Used

- **Java**: Primary programming language.
- **WindowManager**: For the system-wide floating overlay.
- **Android Speech API**: For real-time recognition.
- **AccessibilityNodeInfo**: For deep UI automation.
- **ExecutorService**: For high-speed background processing.

---
Developed with ❤️ for a hands-free future.
