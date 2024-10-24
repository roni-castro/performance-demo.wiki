## Performance test for a long list using FlatList, FlashList and ScrollView

## What will be tested
A list of 5000 items of random fruits, with fixed size.

![fruits list](https://github.com/user-attachments/assets/325b7fa0-48cf-4215-980e-5d8c24ad2dc8)


### How the tests were done
An end-to-end (E2E) test was conducted where the app is opened, a button for each solution is tapped to start the performance test, and a list is scrolled 5 times and also a button to add a new item to the list. Each of the 3 tests are repeated 4 times.


https://github.com/user-attachments/assets/9cc0fb4a-a65a-43f7-9c7b-e75a9bccc6ae



The solutions tested are:

1. A long list using FlatList component.
2. A long list using FlashList component.
3. A long list using ScrollView component.

```shell
# 1. A long list using FlatList component.
flashlight test --bundleId com.ronicesarrc.performance.demo \
  --testCommand "maestro test e2e/longList/longListFlatList.yaml" \
  --iterationCount 1 \
  --resultsFilePath longListFlatList.json \
  --resultsTitle "Long List Using FlatList"

# 2. A long list using FlashList component.
flashlight test --bundleId com.ronicesarrc.performance.demo \
  --testCommand "maestro test e2e/longList/longListFlashList.yaml" \
  --iterationCount 1 \
  --resultsFilePath longListFlashList.json \
  --resultsTitle "Long List Using FlashList"

# 3. A long list using ScrollView.
flashlight test --bundleId com.ronicesarrc.performance.demo \
  --testCommand "maestro test e2e/longList/longListScrollView.yaml" \
  --iterationCount 1 \
  --resultsFilePath longListScrollView.json \
  --resultsTitle "Long List Using ScrollView"

# Run this command to see the reports generated and compare them.
flashlight report longListFlatList.json longListFlashList.json longListScrollView.json
```

## Results

### With dev mode off (npx expo start --no-dev --minify)
![long_list_performance_result_no_dev_mode](https://github.com/user-attachments/assets/b2cb1722-6c15-4713-96df-b76782ec12cc)


## Conclusion

FlatList and FlashList had very similar results, and as expected, ScrollView is not very efficient for handling long lists.