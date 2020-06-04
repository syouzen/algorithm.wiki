###  Floyd Warshall Algorithm

* 모든정점에서 모든정점으로의 최단경로를 구하는 알고리즘
* O(n^3)

```
int dist[N][N]

for (int k=0; k<N; k++) {
	for (int i=0; i<N; i++) {
		for (int j=0; j<N; j++) {
			if (dist[i][k] + dist[k][j] < dist[i][j])
				dist[i][j] = dist[i][k] + dist[k][j]
		}
	}
}
```