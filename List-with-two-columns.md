### Performance test

What will be tested

A list of items displayed in a grid with two columns. The grid can contain any number of items. If the total number of items is odd, the last item should span across both columns, filling the entire width. Additionally, the height of items in each row must match, ensuring a consistent row height across both columns.
Examples:
#### odd number of items

![Screenshot 2024-10-23 at 12 42 52](https://github.com/user-attachments/assets/440698e3-0821-4ae2-bf1b-3a7715613892)

#### even number of items

![Screenshot 2024-10-23 at 12 44 56](https://github.com/user-attachments/assets/514f9e96-34a2-4bfb-b0fd-28cd4ea1d346)

### How the tests were done
An end-to-end (E2E) test was conducted where the app is opened, a button for each solution is tapped to start the performance test, and a list is scrolled 5 times. Each test is repeated 4 times.

https://github.com/user-attachments/assets/cc37e645-0060-4425-96cd-7fe9d3bf5607

The solutions tested are:

1. A grid with two columns using the FlatList component.
2. A grid with two columns using the FlashList component.
3. A custom grid with two columns using flexbox for layout.

```shell
# 1. A grid with two columns using the **Flat**List component.
flashlight test --bundleId com.ronicesarrc.performance.demo \
  --testCommand "maestro test e2e/listWithTwoColumns/flatListGrid.yaml" \
  --iterationCount 4 \
  --resultsFilePath flatlist.json \
  --resultsTitle "FlatList"

# 2. A grid with two columns using the **Flash**List component.
flashlight test --bundleId com.ronicesarrc.performance.demo \
  --testCommand "maestro test e2e/listWithTwoColumns/flashListGrid.yaml" \
  --iterationCount 4 \
  --resultsFilePath flashlist.json \
  --resultsTitle "Flashlist"

# 3. A custom grid with two columns using flexbox for layout.
flashlight test --bundleId com.ronicesarrc.performance.demo \
  --testCommand "maestro test e2e/listWithTwoColumns/customGrid.yaml" \
  --iterationCount 4 \
  --resultsFilePath custom-grid.json \
  --resultsTitle "Custom Grid"

# Run this command to see the reports generated and compare them.
flashlight report flatlist.json flashlist.json custom-grid.json 
```

## Results

### With dev mode off (npx expo start --no-dev --minify)
![maestro_dev_mode_off](https://github.com/user-attachments/assets/4de1c9c7-75ee-4732-b9c3-be1065ae27b6)


### With dev mode on and no cache (npx expo start --clear)
![maestro_dev_mode_on](https://github.com/user-attachments/assets/f2c72fc0-6b09-4879-93f4-87bec7b5b9e3)

When checking performance, always use `--no-dev --minify` to obtain realistic results. This is important because if logs or development tools are included in the build, they can lead to false positives in performance issues. By excluding development dependencies and minimizing the output, you can more accurately assess the application's performance in a production-like environment.
[Reference](https://reactnative.dev/docs/performance#running-in-development-mode-devtrue)

Example of logs that impact performance
![Screenshot 2024-10-23 at 23 16 38](https://github.com/user-attachments/assets/ab82b7c5-7ac2-42b2-b57c-aad82d8e95f6)

## Conclusion
The custom grid appears to offer a slight improvement.

### Flatlist
It generates the log below in debug mode. In release mode the performance is good.
```
VirtualizedList: You have a large list that is slow to update - make sure your renderItem function renders components that follow React performance best practices like PureComponent, shouldComponentUpdate, etc. {"contentLength": 17873.818359375, "dt": 1454, "prevDt": 3746}
```

### Flashlist
* Did not respect the styles to fit the available space on odd items of the last item, and also some items have different height.
According to the [docs](https://shopify.github.io/flash-list/docs/usage/#numcolumns) items should all be the same height-masonry layouts are not supported.

![Screenshot 2024-10-24 at 00 18 44](https://github.com/user-attachments/assets/1a9e0dea-f7db-4e1a-b161-3f3fabd95b0b)
* Had a problem of on end reached not triggering the first list in a random way, when both lists were from Flashlist.
* Had to fix this problem by using the code below https://github.com/Shopify/flash-list/issues/730
```js
  const productKeyExtractor = useCallback(
    (item: Product, i: number) => `${i}-${item.id}`,
    [],
  );
```
* It generates the log and would need to be fixed
```
FlashList's rendered size is not usable. Either the height or width is too small (<2px). Please make sure that the parent view of the list has a valid size. FlashList will match the size of the parent.
```
### Custom grid
Solve the problem, but it's a limited solution. Although it would work, spacing and alignment need to be controlled by the developer.
