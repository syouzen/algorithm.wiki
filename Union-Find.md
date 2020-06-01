###  Union Find

* Union : 노드 간 합침을 의미한다. 일반적으로 작은 숫자의 노드가 부모가 된다.
* Find : 노드 간 부모를 비교한다.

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
```