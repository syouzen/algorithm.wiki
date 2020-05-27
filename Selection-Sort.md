###  Selection Sort

* 가장 작은 것을 앞으로 보내는 정렬 알고리즘
* O(n^2)

```
// 1, 10, 5, 2, 4, 6, 8, 7, 2, 9

for (int i = 0; i < 10; i++) {
	min = INT_MAX;
	for (int j = i; j < 10; j++) {
		if (arr[j] < min) {
			min = arr[j];
			index = j;
		}
	}
	
	temp = arr[i];
	arr[i] = arr[index];
	arr[index] = temp;
}
```