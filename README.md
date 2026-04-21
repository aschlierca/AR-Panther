# AR-Panther

AR-Panther is a mobile assistive navigation system designed to support visually impaired students navigating through BMCC. The system uses computer vision with OpenCV in C++ to identify crosswalks, water fountains, and obstacles and inform with audio and haptic feedback.

---

### Environment

#### Expo (React Native)

- **Expo SDK**: `~54.0.33`
- **React Native**: `0.81.5`
- **React**: `19.1.0`
- **TypeScript**: `~5.9.2`

Installation description:

```bash
cd app
npm install
npx expo start
```

> **Testing:** iPhone only via Expo Go. Scan the QR code from `expo start` with the Expo Go app.

#### OpenCV (C++)

- Installed OpenCV for C++ to handle camera input and image processing
- Used for identifying crosswalks, water fountains, and obstacles via computer vision
