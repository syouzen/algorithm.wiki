###  Heap Sort

* 최대, 최소 Heap을 이용하여 정렬한다.
* O(n) : 힙구조를 만드는 시간복잡도
* O(logn) : Heapify 시간복잡도
* O(nlogn) : Heap Sort의 전체 시간복잡도

```
heap[9]

for (int i=1; i < 9; i++) {
	int c = i;
	do {
		int root = (c - 1) / 2;
		if (heap[root] < heap[c]) {
			int temp = heap[root];
			heap[root] = heap[c];
			heap[c] = temp;
		}
		
		c = root;
	} while ( c != 0);

	for (int i = 9 - 1; i >= 0; i--) {
		int temp = heap[0];
		heap[0] = heap[i];
		heap[i] = temp;
		int root = 0;
		int c = 1;
		do {
			c = 2 * root +1;
			// 자식 중 더 큰값을 찾는다.
			if (heap[c] < heap[c+1] && c < i - 1) {
				c++;
			}
			
			// root보다 자식이 더 클 경우 교체한다.
			if (heap[root] < heap[c] && c < i) {
				int temp = heap[root];
				heap[root] = heap[c];
				heap[c] = temp;
			}
			
			root = c;
		} while (c < i);
	}

}
```