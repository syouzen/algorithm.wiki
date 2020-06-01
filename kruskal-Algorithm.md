###  Kruskal Algorithm

* 가장 적은 비용으로 모든 노드를 연결한다.
* 즉 최소 비용 신장 트리를 만든다. (간선 개수는 [노드-1] 이다.)
* 구현 : 간선을 거리가 짧은 순서대로 연결한다. 단 사이클이 형성되지 않도록 한다.

```
// 부모노드를 찾는다.
void getParent(int parent[], int x) {
	if (parent[x] == x) return x;
	return parent[x] = getParent(parent, parent[x]); 
}

// 두 부모노드를 합친다.
void unionParent(int parent, int a, int b) {
	a = getParent(parent, a);
	b = getParent(parent, b);
	if (a < b) parent[b] = a;
	else parent[a] = b;
}

// 같은 부모를 갖는지 확인한다.
bool findParent(int parent[], int a, int b) {
	a = getParent(parent, a);
	b = getParent(parent, b);
	if (a == b) return true;
	return false;
}

class Edge {
public :
	int node[2];
	int distance;

public : 
	Edge(int a, int b, int distance) {
		this->node[0] = a;
		this->node[1] = b;
		this->distance = distance;
	}
	bool operator <(Edge& e) {
		return this->distance < e.distance;
	}
};

vector<Edge> v;

int main() {
	... // Graph 구성
	
	sort(v.begin(), v.end());
	
	int parent[N];
	for(int i = 0; i < N; i++) {
		parent[i] = i;
	}
	
	int sum = 0;
	for (int i =0, i < v.size(), i++) {
		// 사이클이 형성되지 않을 때
		if (!findParent(parent, v[i].node[0] - 1, v[i].node[1])) {
			sum += v[i].distance;
			unionParent(parent, v[i].node[0] - 1, v[i].node[1]);
		}
	}
}
```