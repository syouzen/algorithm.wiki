###  Depth First Search (DFS)

* 깊이를 우선으로 탐색하는 알고리즘
* Stack이 필요하지만 사용하지 않고 재귀함수만을 이용해 구현할 수 있다.

```
 int visited[N]
 vector<int> arr[N+1];
 
 void dfs(int start) {
 	if (visited[start]) return;
 	visited[start] = true;
	for (int i = 0; i < arr[start].size(); i++) {
		dfs(arr[start][i]);
	}
 }
```