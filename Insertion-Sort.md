###  Insertion Sort

* 숫자를 적절한 위치에 삽입한다.
* O(n^2)
* O(n^2) 정렬 중에 가장 빠르다.

```
// 1, 10, 5, 2, 4, 6, 8, 7, 2, 9

for (int i = 0; i < 9; i++) {
	j = i;
	while (arr[j] > arr[j+1]) {
		temp = arr[j];
		arr[j] = arr[j+1];
		arr[j+1] = temp;
		j--;
	}
}
```