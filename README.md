# HyprLabs
HyprLabs

HyprLabs is a high-speed, interactive microlearning platform designed for students in Grades 1 through 12. Built for clarity, deep conceptual understanding, and mobile-first responsiveness, HyprLabs breaks complex subjects down into bite-sized, foundational lessons.

Download & Install (Android)

You can download the latest Android APK directly from the Releases section of this repository.
1. Open the Releases page on your Android device.
2. Under the latest release, expand Assets and download HyprLabs-vX.X.X.apk.
3. Tap the downloaded file and allow Install from Unknown Sources if prompted by your browser or file manager.
4. Launch HyprLabs and start learning.

Key Features

• Core Principles & Axioms First: Every chapter and unit begins with a dedicated Core Principles & Axioms lesson so students master the fundamental rules before tackling advanced problems.
• Structured Curriculum (Grades 1–12): Tailored learning paths across Mathematics, Science, Social Science, and Languages.
• AI-Powered Learning & Quizzes: Dynamic concept explanations and adaptive practice quizzes generated on demand to test comprehension and reinforce weak areas.
• Modern, Tactile UI: Clean, distraction-free interface featuring rounded surfaces, smooth transitions, and full Light & Dark mode support.
• Mobile-First Performance: Lightweight architecture built to run smoothly on low-to-mid-range Android devices as well as the web.

Tech Stack

• Frontend: React + Vite
• Mobile Packaging: Capacitor / WebView APK Wrapper
• Styling: Tailwind CSS & shadcn/ui
• Backend & Database: Firebase (Authentication & Cloud Firestore)
• AI Integration: Google Gemini API (with multi-model fallback and smart quota caching)

Building from Source


Prerequisites

• Node.js (v18 or higher)
• A Firebase project (for Auth and Firestore)
• A Google AI Studio API key

Local Setup

1. Clone the repository:bash
git clone https://github.com/your-username/hyprlabs.git
cd hyprlabs
Use code with caution.
2. Install dependencies:bash
npm install
Use code with caution.
3. Configure environment variables:
Create a .env file in the root directory and add your credentials:env
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_GEMINI_API_KEY=your_google_ai_studio_key
Use code with caution.
4. Run the development server:bash
npm run dev
Use code with caution.

License

This project is open-source and available under the MIT License.
