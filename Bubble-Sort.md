###  Bubble Sort

* 옆에 있는 값과 비교 후, 큰 값을 뒤로 보낸다.
* Swap이 많기 때문에 선택정렬보다 느리다.
* O(n^2)

```
// 1, 10, 5, 2, 4, 6, 8, 7, 2, 9

for (int i = 0; i < 10; i++) {
	for (int j = 0; j < 9- i; j++) {
		if (arr[j] > arr[j+1]) {
			temp = arr[j];
			arr[j] = arr[j+1];
			arr[j+1] = temp;
		}
	}
}
```