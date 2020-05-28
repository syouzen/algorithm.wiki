###  Index Sort

* 데이터를 크기에 맞게 정렬한다. 
* 데이터의 크기가 한정되어 있을 때 사용한다.
* O(n)

```
arr[30]
count[5]

for (int i =0; i < 30; i++) {
	count[arr[i] - 1]++;
}

```