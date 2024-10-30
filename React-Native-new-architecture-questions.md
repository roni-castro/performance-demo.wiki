# 1. Does the new react-native solves the problem of long flatlist showing white spaces?

   Not yet, but it has improved by displaying less whitespace for a shorter duration. This test was conducted using the latest version of Expo SDK 0.52 preview with `newArchEnabled=true`, which also activates `Bridgeless mode` by default. I ran the app in release mode with `npx expo start --no-dev --minify` in both cases.
![expo newArchEnabled and Bridgeless mode activated](https://github.com/user-attachments/assets/5c69acea-9e91-4691-a9ef-d8545159312f)

Old Architecture - Expo app with `newArchEnabled=false` in app.config (bridge on)

https://github.com/user-attachments/assets/8be24c00-3630-40a1-baf2-066c9a5e4310

New architecture - Expo app with `newArchEnabled=true` in app.config (bridgeless mode)

https://github.com/user-attachments/assets/8a9ffe41-ce6e-456d-ae43-f813f930628b

----

# 2. Has the new version of React Native completely eliminated the bridge initialization, and will Native Modules developed with the old architecture still be able to communicate effectively in this new setup?
Yes, it was completely disabled. In dev mode we can no longer see any bridge logs, it is probably still running the old bridge logic in [interop layer](https://github.com/reactwg/react-native-new-architecture/discussions/135) for modules not yet compatible, but it shows 0 bridge logs for anything done in the app, like render, scroll, touch event... 

This test was conducted using the latest version of Expo SDK 0.52 preview with `newArchEnabled=true`, which also activates `Bridgeless mode` by default, and `newArchEnabled=false`, which keeps the bridge activated.

Reference:
> With Bridgeless mode, we are moving everything else (i.e: the rest of the React Native runtime: error handling, global event emitters, timers, and more) off the bridge and **no longer initializing the bridge**.

> With the interlop layer, most legacy modules registered with React Native will be supported by the new native module system (TurboModules). 
[Source](https://github.com/reactwg/react-native-new-architecture/discussions/154)

To check the bridge logs, it was added this code to the root app component:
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

## New architecture - Expo app with `newArchEnabled=true` in app.config (bridgeless mode)

No bridge logs when calling a NativeModule [react-native-system-setting](https://github.com/c19354837/react-native-system-setting), scroll, touch the screen, set state, change the app background state...


https://github.com/user-attachments/assets/8ab67326-4134-45a0-97ec-4ba5d67eff42

Ignore the LogBox logs, they are not native.


## Old Architecture - Expo app with `newArchEnabled=false` in app.config (bridge on)

Bridge logs when calling a NativeModule [react-native-system-setting](https://github.com/c19354837/react-native-system-setting), scroll, touch the screen, set state, change the app background state...

https://github.com/user-attachments/assets/b11470f8-f587-4108-98c2-f8850851f5f2

![bridge logs when scrolling](https://github.com/user-attachments/assets/c7cbfafb-b98e-4869-992b-c970d2f27497)


----
### Observations:

I've tested some random legacy Native view module and for example [react-native-text-input-mask](https://github.com/react-native-text-input-mask/react-native-text-input-mask) did not work in the new architecture and it was working in the old one.

```js
import TextInputMask from "react-native-text-input-mask";

<TextInputMask
  onChangeText={(formatted, extracted) => {}}
  mask={"+1 ([000]) [000] [00] [00]"}
  keyboardType="numeric"
/>
```

### Old architecture this lib was working.

https://github.com/user-attachments/assets/c11e3172-e4d1-44cc-be75-cbdf9a8b3df9

### New architecture incompatibility of `react-native-text-input-mask` during runtime

<img width="400" src="https://github.com/user-attachments/assets/0e98410c-77bf-430a-b046-75e91db5f647" />

---

# 3. Does the new architecture improve the app size?

Yes, for this demo app it was reduced 34.6% o the Android app size to be submitted to the PlayStore.

It was used `eas build --platform android --local` to build the Android app in a production app bundle format (.aab).

Result:
`expo.newArchEnabled = true`
33MB

`expo.newArchEnabled = false`
50.5MB

![compare aab new and old architecture](https://github.com/user-attachments/assets/0e7803cf-68d6-406b-bd76-c54bc1184981)

Observation:
I didn't tested iOS. (I no longer pay US$99 for Apple every year, just to be able to build an iOS app)

# 4. Does the new architecture improve TTI (Time to Interactive)?

