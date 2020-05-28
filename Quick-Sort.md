###  Insertion Sort

* 피봇을 기준으로 큰숫자와 작은숫자를 나눈다.
* O(nlogn)
* 최악(이미 정렬되어 있는)의 경우 O(N^2)

```
// 1, 10, 5, 2, 4, 6, 8, 7, 2, 9

void quickSort(arr[], start, end) {
	// 원소가 1개
	if (start >= end)
		return;
	
	ink key = start;
	int i = start +1;
	int j = end;
	int temp;
	
	/./ 엇갈릴 때까지 반복
	while (i <= j)  {
		// key 값보다 큰값을 만날 때까지 이동
		while (arr[i] <= arr[key]) {
			i++;
		}
		
		// key 값보다 작은 값을 만날 때까지 이동
		while (arr[j] >= arr[key] && j > start) {
			j--;
		}
		
		// 엇갈리면 작은값과 key 값을 교체한다.
		if (i > j) {
			temp = arr[j];
			arr[j] = arr[key];
			arr[key] = temp;
		}
		// 엇갈리지 않으면 큰값과 작은값을 교체한다.
		else {
			temp = arr[j];
			arr[j] = arr[j];
			arr[i] = temp;
		}
	}
	
	quickSort(arr, start, j-1);
	quickSort(arr, j+1, end);
}
```