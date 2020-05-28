###  Merge Sort

* 일단 반으로 나누고 나중에 합치며 정렬한다.
* O(nlogn), 퀵정렬과 달리 O(nlogn)을 보장한다.
* 기존 데이터를 담은 공간이 필요해 어느정도 메모리 낭비가 있다.

```
// 1, 10, 5, 2, 4, 6, 8, 7, 2, 9

sorted[]

void merge (arr[], m, middle, n) {
	int i = m;
	int j = middle + 1;
	int k = m;
	
	// 작은 순서대로 배열에 삽입한다.
	while (i <= middle && j <= n) {
		if(a[i] <= a[j]) {
			sorted[k] = a[i];
			i++;
		} else {
			sorted[k] = a[j];
			j++;
		}
		k++;
	}
	
	// 남은 데이터를 삽입한다.
	if (i > middle) {
		for (int t = j; t <= n; t++) {
			sorted[k] = a[t];
			k++;
		}
	} else  {
		for (int t = i; t <= middle; t++) {
			sorted[k] = a[t];
			k++;
		}
	}
	
	// 정렬된 배열을 삽입한다.
	for (int t = m; t <= n; t++)
		a[t] = sorted[t];
}

void mergeSort(a[], m, n) {
	if (m < n) {
		int middle = (m+n) / 2;
		mergeSort(a, m, middle);
		mergeSort(a, middle+1, n);
		merge(a, m, middle, n);
	}
}
```