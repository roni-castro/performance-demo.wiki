## Performance test for Vector animation - Lottie

### What will be tested
A animation using vector libs, like Lottie and Rive

### How the tests were done
An end-to-end (E2E) test was conducted where the app is opened, a button for each solution is tapped to start the performance test, and the animation is run automatically, and restarted once.



The solutions tested are:

1. Vector animation using lottie local file
2. Vector animation using lottie remote file

```shell
REPORTS_PATH="reports/animations"
mkdir -p $REPORTS_PATH

# Check performance of lottie local animations.
flashlight test --bundleId com.ronicesarrc.performance.demo \
  --testCommand "maestro test e2e/animations/vector/lottieLocal.yaml" \
  --iterationCount 1 \
  --resultsFilePath $REPORTS_PATH/lottieLocal.json \
  --resultsTitle "LottieLocal"

# Check performance of lottie remote animations.
flashlight test --bundleId com.ronicesarrc.performance.demo \
  --testCommand "maestro test e2e/animations/vector/lottieRemote.yaml" \
  --iterationCount 1 \
  --resultsFilePath $REPORTS_PATH/lottieRemote.json \
  --resultsTitle "LottieRemote"

flashlight report $REPORTS_PATH --output-dir $REPORTS_PATH
```

## Results

### With dev mode off (npx expo start --no-dev --minify)
![lottie_report](https://github.com/user-attachments/assets/1fe24d82-9309-4937-8bdf-86cebeca9c95)

## Conclusion
* Lottie
  * The lib adds 12.1KB in dev mode or 5.3KB in release mode to the bundle.
    ![expo atlas lottie in dev mode](https://github.com/user-attachments/assets/0c4b276a-a0ad-4b4a-934c-192f21082e57)
    ![expo atlas lottie in release mode](https://github.com/user-attachments/assets/d8282dbd-2ae4-4227-ac77-047809b284e7)

  * The remote animation file consumes more RAM memory, but it does not increase the bundle size (Using Expo Atlas).
  * The remote animation needs internet connection at least once to download the animation, otherwise it would show nothing.

    ![no internet does not show animation](https://github.com/user-attachments/assets/08095a49-6457-44f9-9154-795e93e8f0e4)
  * The local animation file increases the bundle size by 27.4KB in development mode or 22.8KB in release mode.

    Without lottie local animation (dev mode)
    ![without lottie animation file](https://github.com/user-attachments/assets/7d48fa28-fc10-4fd5-a967-85644baeeb37)

    With lottie local animation (dev mode)
    ![with lottie file](https://github.com/user-attachments/assets/16ebeac1-3449-4847-9c37-d3f0cee8a0ff)
