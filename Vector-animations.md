## Performance Test for Vector Animation - Lottie

### Overview
This document presents performance tests conducted on vector animations using libraries like Lottie and Rive. The aim is to evaluate the impact on bundle size and memory usage.

### What Will Be Tested
- Vector animation using Lottie
- Vector animation using Rive

https://github.com/user-attachments/assets/a475719b-9138-44c5-9755-4569b2aa6bfd


### Test Methodology
An end-to-end (E2E) test was performed where the app is opened, and buttons for each solution are tapped to initiate the performance test. The animation runs automatically and restarts once.

### Tested Solutions
1. **Lottie Local Animation**
2. **Lottie Remote Animation**
3. **Rive Local Animation**
4. **Rive Remote Animation**

### Performance Testing Script
```shell
REPORTS_PATH="reports/animations/vector"
VECTOR_FOLDER_PATH="e2e/animations/vector"
mkdir -p $REPORTS_PATH

# Check performance of lottie local animations.
flashlight test --bundleId com.ronicesarrc.performance.demo \
  --testCommand "maestro test $VECTOR_FOLDER_PATH/lottie/lottieLocal.yaml" \
  --iterationCount 2 \
  --resultsFilePath $REPORTS_PATH/lottieLocal.json \
  --resultsTitle "LottieLocal"

# Check performance of lottie remote animations.
flashlight test --bundleId com.ronicesarrc.performance.demo \
  --testCommand "maestro test $VECTOR_FOLDER_PATH/lottie/lottieRemote.yaml" \
  --iterationCount 2 \
  --resultsFilePath $REPORTS_PATH/lottieRemote.json \
  --resultsTitle "LottieRemote"

# Check performance of rive local animations.
flashlight test --bundleId com.ronicesarrc.performance.demo \
  --testCommand "maestro test $VECTOR_FOLDER_PATH/rive/riveLocal.yaml" \
  --iterationCount 2 \
  --resultsFilePath $REPORTS_PATH/riveLocal.json \
  --resultsTitle "RiveLocal"

# Check performance of rive remote animations.
flashlight test --bundleId com.ronicesarrc.performance.demo \
  --testCommand "maestro test $VECTOR_FOLDER_PATH/rive/riveRemote.yaml" \
  --iterationCount 2 \
  --resultsFilePath $REPORTS_PATH/riveRemote.json \
  --resultsTitle "RiveRemote"

flashlight report $REPORTS_PATH --output-dir $REPORTS_PATH
```

## Results

### Performance Reports
![lottie and rive report comparison](https://github.com/user-attachments/assets/022f7678-c396-46ca-9f4a-b6e1ff49bf9a)


### Bundle Size for the libs in node_modules
| Animation Type            | Size in Bundle             | Image |
|---------------------------|------------------------|------------------------|
| Lottie                    | 5.3 KB                |![lottie_lib_node_module](https://github.com/user-attachments/assets/1066400c-5888-4f9d-b994-b93a974196fc)|
| Rive                      | 8.6 KB                |![rive_node_module](https://github.com/user-attachments/assets/413c59c1-6cb2-4f04-b72d-b731aa28d7e6)|

### File for the local animation file
| Animation Type            | Size in Bundle            |
|---------------------------|------------------------|
| Lottie     | 22.8 KB (js bundle)                |
| Rive     | 21 KB (native res)               |

## Local animation 
### RAM
| Animation Type            | Java            | Native          |Graph        |
|---------------------------|-----------------|-----------------|-----------------|
| Lottie                    | 22.8MB          | 80.8MB          |![lottie_local](https://github.com/user-attachments/assets/4cf85507-c1ba-497d-a2b9-9cf035919b48) |
| Rive                      | 22.3MB          | 85.4MB          |![rive_local](https://github.com/user-attachments/assets/18db3dc2-ecf9-4459-9768-601579b5f15c)|

### CPU
| Animation Type            | % Average CPU usage |
|---------------------------|-----------------|
| Lottie                    | 32.9%          |
| Rive                      | 42.1%          |

## Remote animation 
### RAM
| Animation Type            | Java            | Native          |Graph        |
|---------------------------|-----------------|-----------------|-----------------|
| Lottie                    | 22.6MB          | 81MB            |![lottie_remote](https://github.com/user-attachments/assets/0ac55854-fcf7-4d37-819f-1a397a48e344)|
| Rive                      | 24.1MB          | 85.4MB          | ![rive_remote](https://github.com/user-attachments/assets/5bd642ed-a0e5-4c10-bd63-1b1b87c03fab)|

### CPU
| Animation Type            | % average CPU usage |
|---------------------------|-----------------|
| Lottie                    | 37.4%          |
| Rive                      | 45.1%          |

### Conclusion
- Both have very similar performances nowadays, considering CPU and RAM, but Rive seems to use more CPU. 
- Both allow to load of remote animation.
- Both local files have similar sizes.
- Both FPS look similar.

The difference is probably in the tool itself. 
- Rive is more complicated to install and use, as it currently [does not support Expo managed workflow](https://github.com/rive-app/rive-react-native/issues/185) and had to install [expo-custom-assets](https://github.com/Malaa-tech/expo-custom-assets) for managing rive local asset. 
- Both do not support web by default and need to install another lib, but Rive is much more complicated, because it has a very different contract and had to create a `Rive` and `Rive.web` component, and still got some bugs.
- For remote, it requires an internet connection at least once to download the animation; otherwise, nothing displays.Both cache the animation, when fetched once.

  ![No Internet Shows No Animation](https://github.com/user-attachments/assets/08095a49-6457-44f9-9154-795e93e8f0e4)

