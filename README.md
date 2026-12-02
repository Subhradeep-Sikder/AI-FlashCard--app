# AI Flashcard App

An AI-powered mobile application designed to generate custom study flashcard decks from handwritten notes or textbook pages using image-to-text API parsing.


---

## UI Showcase

![App UI Showcase](./assets/images/ui.png)

---

## User Workflow

1. **Take a photo:** Snap a picture of your study notes or upload an image from your gallery.
2. **Choose your level:** Select your preferred study depth from Simple, Detailed, or Exam Level.
3. **Generate decks:** Let the AI analyze the image and generate customized flashcards in seconds.
4. **Study and track:** Flip cards to test your memory, rate your recall, and view your score.

---

## Technical Stack

* **Framework & Navigation:** React Native, Expo Router
* **Language:** TypeScript
* **State Management:** Zustand
* **Local Storage:** AsyncStorage
* **Styling:** NativeWind (Tailwind CSS)
* **AI API Integration:** Gemini API (via Axios)


---



## Local Setup

Follow these instructions to configure and run the development environment locally:

### Prerequisites

* **Node.js** (v18 or higher recommended)
* **npm** (bundled with Node.js)
* **Git** command line interface
* **Expo Go** application installed on a physical mobile device (iOS/Android)

### Installation & Run Instructions

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/Subhradeep-Sikder/AI-FlashCard-app.git
   cd AI-FlashCard-app
   ```

2. **Install Dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   Create a `.env` file in the root directory:
   ```env
   EXPO_PUBLIC_GEMINI_API_KEY="YOUR_GEMINI_API_KEY_HERE"
   ```
   *(Obtain a free key from [Google AI Studio](https://aistudio.google.com/))*

4. **Launch Development Server:**
   ```bash
   npx expo start -c
   ```

5. **Run the Application:**
   * **Physical Device:** Scan the QR code displayed in your terminal using your phone's camera app (iOS) or via the scanner in the Expo Go app (Android).
   * **Emulators:** Press `i` to launch on the iOS Simulator or `a` to launch on the Android Emulator (requires local simulator environments to be configured).

---

## Future Roadmap

* **User Authentication.** 
* **Cloud Syncing.** 
* **Multi-Page Support.** 
* **Text-to-Speech.** 
* **Updated UI/UX.** 

---

*Build by [Subhradeep Sikder](https://github.com/Subhradeep-Sikder)*

