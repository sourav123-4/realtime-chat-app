# ChatApp (React Native client)

A real-time chat app for Android and iOS, built with React Native CLI and TypeScript. It works with the [realtime-chat-backend](https://github.com/sourav123-4/realtime-chat-backend) API.

## Features

- Real-time one-to-one messaging over Socket.IO, with Pusher events
- Audio and video calling (Agora and WebRTC)
- Push notifications with Firebase Cloud Messaging and Notifee
- Google Sign-In
- Offline message storage in a local SQLite database (op-sqlite) and MMKV
- Image picking and cropping, video playback, file downloads
- Persisted Redux state

## Tech stack

React Native CLI · TypeScript · Redux Toolkit · Redux-Saga · Redux Persist · Socket.IO client · Pusher · Firebase Messaging · Notifee · Agora · WebRTC · op-sqlite · MMKV · React Navigation · Axios

## Project structure

```
src/
  screens/      Chat list, conversation, calls…
  store/        Redux Toolkit slices and sagas
  db/           Local SQLite storage
  components/ navigation/ themes/ types/ utils/
```

## Getting started

```bash
npm install
cd ios && bundle exec pod install && cd ..
npm start                # Metro
npm run android          # or: npm run ios
```

Set `BASE_URL` in `.env` to your running backend.

## Author

[Sourav Mahanty](https://github.com/sourav123-4) · React Native Developer
