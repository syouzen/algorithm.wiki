###  Dijkstra Algorithm

* 최단 경로 탐색 알고리즘
* O(nlogn) : Heap 이용

```
vector<pair<int, int>> a[N+1];
int dist[N+1];

void dijkstra(int start) {
	dist[start] = 0;
	priority_queue<pair<int, int>> pq;
	
	while(!pq.empty()) {
		int current = pq.top().first;
		int distance = -pq.top().second;
		pq.pop();
		if (dist[current] < distance) continue;
		for (int i=0; i<a[current].size(); i++) {
			int next = a[current][i].first;
			int next_distance = distance + a[current][i].second;
			if (next_distance < dist[next]) {
				dist[next] = next_distance;
				pq.push(make_pair(next, -next_distance));
			}
		}
	}
}
```