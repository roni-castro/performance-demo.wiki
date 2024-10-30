1. Does the new react-native solves the problem of long flatlist showing white spaces?

   Not yet, but it has improved by displaying less whitespace for a shorter duration. This test was conducted using the latest version of Expo SDK 0.52 preview with `newArchEnabled=true`, which also activates `Bridgeless mode` by default. I ran the app in release mode with npx expo start --no-dev --minify in both cases.
![expo newArchEnabled and Bridgeless mode activated](https://github.com/user-attachments/assets/5c69acea-9e91-4691-a9ef-d8545159312f)

Old Architecture - Expo app with `newArchEnabled=false` in app.config (bridge on)

https://github.com/user-attachments/assets/8be24c00-3630-40a1-baf2-066c9a5e4310

Observation: In dev mode we can see the bridge logs (not logged during the performance test).
![bridge logs when scrolling](https://github.com/user-attachments/assets/c7cbfafb-b98e-4869-992b-c970d2f27497)


New architecture - Expo app with `newArchEnabled=true` in app.config (bridgeless mode)

https://github.com/user-attachments/assets/8a9ffe41-ce6e-456d-ae43-f813f930628b


Observation: In dev mode we can no longer see any bridge logs. It shows 0 bridge logs for anything done in the app, like render, scroll, touch event...

![no bridge logs](https://github.com/user-attachments/assets/8721ac95-d5aa-46dc-8c83-3343ce557046)


----
You can see bridge logs by adding this code to the root app component:
```js
import MessageQueue from "react-native/Libraries/BatchedBridge/MessageQueue";

const spyFunction = (msg: {
  type: number;
  module?: string | undefined;
  method: string | number;
  args: any[];
}) => {
  if (msg.module !== "WebSocketModule") // this is to disable the many Chrome debug logs
    console.log({
      ...msg,
      type: msg.type === 0 ? "native -> javascript" : "javascript -> native",
    });
};

MessageQueue.spy(spyFunction);


export default function App() {
  ...
}
```





