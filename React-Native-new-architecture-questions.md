
# 1. Does the new react-native solves the problem of long flatlist showing white spaces?

   Not yet, but it has improved by displaying less whitespace for a shorter duration. This test was conducted using the latest version of Expo SDK 0.52 preview with `newArchEnabled=true`, which also activates `Bridgeless mode` by default. I ran the app in release mode with `npx expo start --no-dev --minify` in both cases.
![expo newArchEnabled and Bridgeless mode activated](https://github.com/user-attachments/assets/5c69acea-9e91-4691-a9ef-d8545159312f)

Old Architecture - Expo app with `newArchEnabled=false` in app.config (bridge on)

https://github.com/user-attachments/assets/8be24c00-3630-40a1-baf2-066c9a5e4310

New architecture - Expo app with `newArchEnabled=true` in app.config (bridgeless mode)

https://github.com/user-attachments/assets/8a9ffe41-ce6e-456d-ae43-f813f930628b

----

# 2. Does the new react-native really removed the whole bridge and even Native Modules that uses the old architecture will not communicate using the bridge?
Yes, it was completely disabled. In dev mode we can no longer see any bridge logs, it is probably still running the old bridge logic in [interop layer](https://github.com/reactwg/react-native-new-architecture/discussions/135) for modules not yet compatible, but it shows 0 bridge logs for anything done in the app, like render, scroll, touch event... 

This test was conducted using the latest version of Expo SDK 0.52 preview with `newArchEnabled=true`, which also activates `Bridgeless mode` by default, and `newArchEnabled=false`, which keeps the bridge activated.

Reference:
> With Bridgeless mode, we are moving everything else (i.e: the rest of the React Native runtime: error handling, global event emitters, timers, and more) off the bridge and **no longer initializing the bridge**.

> With the interlop layer, most legacy modules registered with React Native will be supported by the new native module system (TurboModules). 
[Source](https://github.com/reactwg/react-native-new-architecture/discussions/154)

## New architecture - Expo app with `newArchEnabled=true` in app.config (bridgeless mode)

No bridge logs when calling a NativeModule [react-native-system-setting](https://github.com/c19354837/react-native-system-setting), scroll, touch the screen, set state, change the app background state...


https://github.com/user-attachments/assets/8ab67326-4134-45a0-97ec-4ba5d67eff42

Ignore the LogBox logs, they are not native.


## Old Architecture - Expo app with `newArchEnabled=false` in app.config (bridge on)

Bridge logs when calling a NativeModule [react-native-system-setting](https://github.com/c19354837/react-native-system-setting), scroll, touch the screen, set state, change the app background state...

https://github.com/user-attachments/assets/b11470f8-f587-4108-98c2-f8850851f5f2

![bridge logs when scrolling](https://github.com/user-attachments/assets/c7cbfafb-b98e-4869-992b-c970d2f27497)


----
It was possible to see the bridge logs by adding this code to the root app component:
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




