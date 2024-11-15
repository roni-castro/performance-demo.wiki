# 1. Does the new react-native solve the problem of a long flatlist showing white spaces during fast scroll?

   Not yet, but it has improved by displaying less whitespace for a shorter duration. This test was conducted using the latest version of Expo SDK 52 preview with `newArchEnabled=true`, which also activates `Bridgeless mode` by default. I ran the app in release mode with `npx expo start --no-dev --minify` in both cases.
![expo newArchEnabled and Bridgeless mode activated](https://github.com/user-attachments/assets/5c69acea-9e91-4691-a9ef-d8545159312f)

New architecture - Expo app with `newArchEnabled=true` in app.config (bridgeless mode)

https://github.com/user-attachments/assets/732b46c0-9292-4515-8209-a9e74056c052


Old Architecture - Expo app with `newArchEnabled=false` in app.config (bridge on)

https://github.com/user-attachments/assets/8be24c00-3630-40a1-baf2-066c9a5e4310


Flashlight downgraded performance in react native 0.76

![list with two columns performance test](https://github.com/user-attachments/assets/d7181257-4382-408b-a89f-053114c89be6)

----

# 2. Has the new version of React Native completely eliminated the bridge initialization, and will Native Modules developed with the old architecture still be able to communicate effectively in this new setup?
Yes, it was completely disabled. In dev mode we can no longer see any bridge logs, it is probably still running the old bridge logic in [interop layer](https://github.com/reactwg/react-native-new-architecture/discussions/135) for modules not yet compatible, but it shows 0 bridge logs for anything done in the app, like render, scroll, touch event... 

This test was conducted using the latest version of Expo SDK 52 preview with `newArchEnabled=true`, which also activates `Bridgeless mode` by default, and `newArchEnabled=false`, which keeps the bridge activated.

Reference:
> With Bridgeless mode, we are moving everything else (i.e.: the rest of the React Native runtime: error handling, global event emitters, timers, and more) off the bridge and **no longer initializing the bridge**.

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

There are no bridge logs when calling a NativeModule [react-native-system-setting](https://github.com/c19354837/react-native-system-setting), scrolling, touching the screen, setting the state, or changing the app background state.

https://github.com/user-attachments/assets/3bc9b0f3-209e-4f11-b6b5-34518c25df63

Ignore the LogBox logs, they are not native.


## Old Architecture - Expo app with `newArchEnabled=false` in app.config (bridge on)

Bridge logs when calling a NativeModule [react-native-system-setting](https://github.com/c19354837/react-native-system-setting), scrolling, touching the screen, set state, changing the app background state...

https://github.com/user-attachments/assets/b11470f8-f587-4108-98c2-f8850851f5f2

![bridge logs when scrolling](https://github.com/user-attachments/assets/c7cbfafb-b98e-4869-992b-c970d2f27497)


----
### Observations:

I've tested some random legacy Native view modules and for example [react-native-text-input-mask](https://github.com/react-native-text-input-mask/react-native-text-input-mask) did not work in the new architecture and it was working in the old one.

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

Yes, this demo app was reduced to 34.6% of the Android app size to be submitted to the PlayStore.

`eas build—-platform android—-local` was used to build the Android app in a production app bundle format (.aab).

Result:

* New architecture with bridgless mode (`expo.newArchEnabled = true`):

  .aab size: 33MB

* Old architecture with bridge (`expo.newArchEnabled = false`):

  .aab size: 50.5MB

![compare aab new and old architecture](https://github.com/user-attachments/assets/0e7803cf-68d6-406b-bd76-c54bc1184981)

This reduction of the app size in Android is probably because of this [change in libreactnative.so](https://reactnative.dev/blog/2024/10/23/release-0.76-new-architecture#android-apps-are-38mb-smaller-thanks-to-native-library-merging), not actually because of the new architecture.

There's no difference in the JS bundle size (4.1MB) for both Android and iOS.

![compare_js_bundle_size](https://github.com/user-attachments/assets/dd649d22-552a-48dc-ba6a-632c85752360)

Observation:
I didn't test iOS. (I no longer pay US$99 for Apple every year, just to be able to build an iOS app 😄)

---

# 4. Does the new architecture improve TTI?

Sentry was used to measuring the performance impact, with two releases generated: one with `expo.newArchEnabled = true` and another with `expo.newArchEnabled = false` using Expo SDK 52. 
The result was a 5.4% reduction in Time to Interactive (TTI), but probably for the same reason of [change in libreactnative.so](https://reactnative.dev/blog/2024/10/23/release-0.76-new-architecture#android-apps-are-38mb-smaller-thanks-to-native-library-merging), not because of the new arch.

![TTI comparison new RN architecture](https://github.com/user-attachments/assets/c4be726a-8990-4313-bd60-8a4eacc534ed)



