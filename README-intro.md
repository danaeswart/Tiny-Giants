# Tiny Giants

Tiny Giants is a story-game app that helps young children (ages 4–5) learn to cope with big feelings. It has two sides:

- **Child view:** a calm, landscape storybook. In *The Big Wave*, a little hero called Cami moves through a forest, a beach and a big wave. Along the way the child drags, taps and breathes along with a paced breathing guide. Nothing in the game can be failed, and the buttons are large and easy to tap.
- **Grown-up view:** a portrait parent app behind a 4-digit PIN. Parents can create child profiles, choose which games each child sees, and view play history. A built-in **AI parent coach** suggests ways to play each game together and activities that build on it.

**Live demo:** https://tiny-giants-178da.web.app

## Built with

- **Expo (SDK 58)**, **React Native** and **React**, with **Expo Router** for navigation. One codebase runs on iOS, Android and the web.
- **React Native Reanimated**, **Gesture Handler** and **SVG** for animation and the touch games
- **expo-video** for the story clips
- **Firebase Authentication** and **Cloud Firestore** for accounts, child profiles and play sessions, protected by Firestore security rules
- **Firebase Hosting** for the web version
- **Cloudflare Workers** and the **Google Gemini API** for the parent coach. The Worker keeps the API key off the device and checks the parent's Firebase sign-in before answering.
- **Poppins**, **DM Mono** and **Talina** fonts
- **Jest** for tests
