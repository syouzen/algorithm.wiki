###  Breadth First Search (BFS)

* 너비를 우선으로 탐색하는 알고리즘
* Queue가 필요하다.

```
 int visited[N]
 vector<int> arr[N+1];
 
 void bfs(int start) {
 	queue<int> q;
	q.push(start);
	visited[start] = true;
	while (!q.empty()) {
		int x = q.front();
		q.pop();
		for (int i = 0; i < arr[x].size(); i++) {
			int y = arr[x][i];
			if (!visited[y]) {
				q.push(y);
				visited[y] = true;
			}
		}
	} 
 }
```