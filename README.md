# DATA STRUCTURES PRACTICALS

Pseudocode Algorithms and C Programs

Practical Nos. 1–6 and 9 | C Language

## 1. Stack Using Array

### Algorithm (Pseudocode)

```text
STACK: Set TOP = -1.
PUSH: If TOP = MAX-1, print Overflow; else TOP=TOP+1 and STACK[TOP]=ITEM.
POP: If TOP=-1, print Underflow; else print STACK[TOP] and TOP=TOP-1.
DISPLAY: Print elements from TOP down to 0. Stop.
```

### C Program

```c
#include <stdio.h>
#define MAX 5
int st[MAX], top=-1;
void push(int x){
    if(top==MAX-1) printf("Stack Overflow\n");
    else { st[++top]=x; printf("Inserted\n"); }
}
void pop(){
    if(top==-1) printf("Stack Underflow\n");
    else printf("Deleted: %d\n",st[top--]);
}
void display(){
    int i;
    if(top==-1) printf("Stack Empty\n");
    else { for(i=top;i>=0;i--) printf("%d ",st[i]); printf("\n"); }
}
int main(){
    int ch,x;
    do{
        printf("\n1.Push 2.Pop 3.Display 4.Exit: ");
        scanf("%d",&ch);
        switch(ch){
            case 1: printf("Value: "); scanf("%d",&x); push(x); break;
            case 2: pop(); break;
            case 3: display(); break;
        }
    }while(ch!=4);
    return 0;
}
```

## 2. Queue Using Array

### Algorithm (Pseudocode)

```text
Set FRONT=REAR=-1.
ENQUEUE: If REAR=MAX-1, Overflow; otherwise if FRONT=-1 set FRONT=0,
then increment REAR and insert ITEM.
DEQUEUE: If FRONT=-1, Underflow; otherwise delete QUEUE[FRONT] and
increment FRONT. If FRONT>REAR, reset FRONT=REAR=-1.
DISPLAY: Print elements from FRONT to REAR.
```

### C Program

```c
#include <stdio.h>
#define MAX 5
int q[MAX], front=-1, rear=-1;
void enqueue(int x){
    if(rear==MAX-1) printf("Queue Overflow\n");
    else{
        if(front==-1) front=0;
        q[++rear]=x; printf("Inserted\n");
    }
}
void dequeue(){
    if(front==-1) printf("Queue Underflow\n");
    else{
        printf("Deleted: %d\n",q[front++]);
        if(front>rear) front=rear=-1;
    }
}
void display(){
    int i;
    if(front==-1) printf("Queue Empty\n");
    else { for(i=front;i<=rear;i++) printf("%d ",q[i]); printf("\n"); }
}
int main(){
    int ch,x;
    do{
        printf("\n1.Enqueue 2.Dequeue 3.Display 4.Exit: ");
        scanf("%d",&ch);
        switch(ch){
            case 1: printf("Value: "); scanf("%d",&x); enqueue(x); break;
            case 2: dequeue(); break;
            case 3: display(); break;
        }
    }while(ch!=4);
    return 0;
}
```

## 3. Searching Techniques

### A. Linear Search – Algorithm

```text
For I=0 to N-1:
    If A[I]=KEY, print position I+1 and stop.
If no match is found, print Element Not Found.
```

### Linear Search – C Program

```c
#include <stdio.h>
int main(){
    int a[100],n,key,i,found=0;
    printf("Enter n: "); scanf("%d",&n);
    printf("Enter elements: ");
    for(i=0;i<n;i++) scanf("%d",&a[i]);
    printf("Enter key: "); scanf("%d",&key);
    for(i=0;i<n;i++){
        if(a[i]==key){
            printf("Found at position %d\n",i+1);
            found=1; break;
        }
    }
    if(!found) printf("Element not found\n");
    return 0;
}
```

### B. Binary Search – Algorithm

```text
Set LOW=0 and HIGH=N-1.
While LOW<=HIGH:
    MID=(LOW+HIGH)/2.
    If A[MID]=KEY, print position and stop.
    If KEY<A[MID], set HIGH=MID-1; otherwise set LOW=MID+1.
If not found, print Element Not Found.
```

### Binary Search – C Program

```c
#include <stdio.h>
int main(){
    int a[100],n,key,low,high,mid,i,found=0;
    printf("Enter n: "); scanf("%d",&n);
    printf("Enter sorted elements: ");
    for(i=0;i<n;i++) scanf("%d",&a[i]);
    printf("Enter key: "); scanf("%d",&key);
    low=0; high=n-1;
    while(low<=high){
        mid=(low+high)/2;
        if(a[mid]==key){
            printf("Found at position %d\n",mid+1);
            found=1; break;
        }else if(key<a[mid]) high=mid-1;
        else low=mid+1;
    }
    if(!found) printf("Element not found\n");
    return 0;
}
```

Note: Binary search requires the input array to be sorted.

## 4. Singly Linked List

### Algorithm (Pseudocode)

```text
INSERT at end: Create NEW node and read DATA. Set NEW->NEXT=NULL.
If HEAD=NULL, set HEAD=NEW; otherwise move TEMP to last node and link it.
DELETE first: If HEAD=NULL, report empty; otherwise TEMP=HEAD,
HEAD=HEAD->NEXT and free TEMP.
DISPLAY: Traverse from HEAD until NULL and print each DATA.
```

### C Program

```c
#include <stdio.h>
#include <stdlib.h>
struct Node{ int data; struct Node *next; };
struct Node *head=NULL;
void insert(){
    struct Node *p,*t;
    p=(struct Node*)malloc(sizeof(struct Node));
    if(p==NULL){ printf("Memory error\n"); return; }
    printf("Enter data: "); scanf("%d",&p->data);
    p->next=NULL;
    if(head==NULL) head=p;
    else{ t=head; while(t->next!=NULL) t=t->next; t->next=p; }
}
void deleteNode(){
    struct Node *t;
    if(head==NULL){ printf("List Empty\n"); return; }
    t=head; head=head->next;
    printf("Deleted: %d\n",t->data); free(t);
}
void display(){
    struct Node *t=head;
    if(t==NULL){ printf("List Empty\n"); return; }
    while(t!=NULL){ printf("%d -> ",t->data); t=t->next; }
    printf("NULL\n");
}
int main(){
    int ch;
    do{
        printf("\n1.Insert 2.Delete 3.Display 4.Exit: ");
        scanf("%d",&ch);
        if(ch==1) insert();
        else if(ch==2) deleteNode();
        else if(ch==3) display();
    }while(ch!=4);
    return 0;
}
```

## 5. Queue Using Singly Linked List

### Algorithm (Pseudocode)

```text
Set FRONT=REAR=NULL.
ENQUEUE: Create NEW node, set NEXT=NULL. If FRONT=NULL, FRONT=REAR=NEW;
otherwise REAR->NEXT=NEW and REAR=NEW.
DEQUEUE: If FRONT=NULL, Underflow; else TEMP=FRONT, move FRONT to NEXT.
If FRONT becomes NULL, set REAR=NULL. Free TEMP.
DISPLAY: Traverse from FRONT to NULL.
```

### C Program

```c
#include <stdio.h>
#include <stdlib.h>
struct Node{ int data; struct Node *next; };
struct Node *front=NULL,*rear=NULL;
void enqueue(){
    struct Node *p=(struct Node*)malloc(sizeof(struct Node));
    if(p==NULL){ printf("Memory error\n"); return; }
    printf("Enter data: "); scanf("%d",&p->data); p->next=NULL;
    if(front==NULL) front=rear=p;
    else{ rear->next=p; rear=p; }
}
void dequeue(){
    struct Node *t;
    if(front==NULL){ printf("Queue Underflow\n"); return; }
    t=front; printf("Deleted: %d\n",t->data);
    front=front->next;
    if(front==NULL) rear=NULL;
    free(t);
}
void display(){
    struct Node *t=front;
    if(t==NULL){ printf("Queue Empty\n"); return; }
    while(t!=NULL){ printf("%d ",t->data); t=t->next; }
    printf("\n");
}
int main(){
    int ch;
    do{
        printf("\n1.Enqueue 2.Dequeue 3.Display 4.Exit: ");
        scanf("%d",&ch);
        if(ch==1) enqueue();
        else if(ch==2) dequeue();
        else if(ch==3) display();
    }while(ch!=4);
    return 0;
}
```

## 6. Sorting Algorithms

### A. Quick Sort – Algorithm (Notebook-style Pseudocode)

```text
QUICKSORT(P,Q)
    if P<Q:
        J=PARTITION(A,P,Q+1)
        QUICKSORT(P,J-1)
        QUICKSORT(J+1,Q)

PARTITION(A,M,P)
    V=A[M]; I=M; J=P
    repeat:
        repeat I=I+1 until I>=P or A[I]>V
        repeat J=J-1 until A[J]<V
        if I<J then INTERCHANGE(A,I,J)
    until I>=J
    A[M]=A[J]; A[J]=V
    return J

INTERCHANGE(A,I,J)
    TEMP=A[I]; A[I]=A[J]; A[J]=TEMP
```

### Quick Sort – C Program

```c
#include <stdio.h>
void interchange(int a[],int i,int j){
    int t=a[i]; a[i]=a[j]; a[j]=t;
}
int partition(int a[],int m,int p){
    int v=a[m],i=m,j=p;
    do{
        do{ i++; }while(i<p && a[i]<=v);
        do{ j--; }while(a[j]>v);
        if(i<j) interchange(a,i,j);
    }while(i<j);
    interchange(a,m,j);
    return j;
}
void quickSort(int a[],int p,int q){
    int j;
    if(p<q){
        j=partition(a,p,q+1);
        quickSort(a,p,j-1);
        quickSort(a,j+1,q);
    }
}
int main(){
    int a[100],n,i;
    printf("Enter n: "); scanf("%d",&n);
    printf("Enter elements: ");
    for(i=0;i<n;i++) scanf("%d",&a[i]);
    quickSort(a,0,n-1);
    printf("Sorted array: ");
    for(i=0;i<n;i++) printf("%d ",a[i]);
    return 0;
}
```

### B. Merge Sort – Algorithm (Notebook-style Pseudocode)

```text
MERGESORT(LOW,HIGH)
    if LOW<HIGH:
        MID=(LOW+HIGH)/2
        MERGESORT(LOW,MID)
        MERGESORT(MID+1,HIGH)
        MERGE(LOW,MID,HIGH)

MERGE(LOW,MID,HIGH)
    B=LOW; I=LOW; J=MID+1
    while I<=MID and J<=HIGH:
        if A[I]<=A[J]: TEMP[B]=A[I]; B++; I++
        else: TEMP[B]=A[J]; B++; J++
    Copy remaining elements from either half into TEMP
    Copy TEMP[LOW..HIGH] back into A[LOW..HIGH]
```

### Merge Sort – C Program

```c
#include <stdio.h>
int a[100],temp[100];
void merge(int low,int mid,int high){
    int i=low,j=mid+1,k=low;
    while(i<=mid && j<=high){
        if(a[i]<=a[j]) temp[k++]=a[i++];
        else temp[k++]=a[j++];
    }
    while(i<=mid) temp[k++]=a[i++];
    while(j<=high) temp[k++]=a[j++];
    for(k=low;k<=high;k++) a[k]=temp[k];
}
void mergeSort(int low,int high){
    int mid;
    if(low<high){
        mid=(low+high)/2;
        mergeSort(low,mid);
        mergeSort(mid+1,high);
        merge(low,mid,high);
    }
}
int main(){
    int n,i;
    printf("Enter n: "); scanf("%d",&n);
    printf("Enter elements: ");
    for(i=0;i<n;i++) scanf("%d",&a[i]);
    mergeSort(0,n-1);
    printf("Sorted array: ");
    for(i=0;i<n;i++) printf("%d ",a[i]);
    return 0;
}
```

### C. Selection Sort – Algorithm

```text
For I=0 to N-2:
    MIN=I
    For J=I+1 to N-1:
        If A[J]<A[MIN], set MIN=J
    Swap A[I] and A[MIN].
Display sorted array.
```

### Selection Sort – C Program

```c
#include <stdio.h>
int main(){
    int a[100],n,i,j,min,t;
    printf("Enter n: "); scanf("%d",&n);
    printf("Enter elements: ");
    for(i=0;i<n;i++) scanf("%d",&a[i]);
    for(i=0;i<n-1;i++){
        min=i;
        for(j=i+1;j<n;j++)
            if(a[j]<a[min]) min=j;
        t=a[i]; a[i]=a[min]; a[min]=t;
    }
    printf("Sorted array: ");
    for(i=0;i<n;i++) printf("%d ",a[i]);
    return 0;
}
```

## 9. Tree and Graph Traversal

### A. Tree Traversal – Algorithms

```text
INORDER(ROOT): If ROOT!=NULL, traverse LEFT, print DATA, traverse RIGHT.
PREORDER(ROOT): If ROOT!=NULL, print DATA, traverse LEFT, traverse RIGHT.
POSTORDER(ROOT): If ROOT!=NULL, traverse LEFT, traverse RIGHT, print DATA.
```

### Tree Traversal – C Program

```c
#include <stdio.h>
#include <stdlib.h>
struct Node{ int data; struct Node *left,*right; };
struct Node* createNode(int x){
    struct Node *p=(struct Node*)malloc(sizeof(struct Node));
    p->data=x; p->left=p->right=NULL; return p;
}
void inorder(struct Node *r){
    if(r!=NULL){ inorder(r->left); printf("%d ",r->data); inorder(r->right); }
}
void preorder(struct Node *r){
    if(r!=NULL){ printf("%d ",r->data); preorder(r->left); preorder(r->right); }
}
void postorder(struct Node *r){
    if(r!=NULL){ postorder(r->left); postorder(r->right); printf("%d ",r->data); }
}
int main(){
    struct Node *root=createNode(1);
    root->left=createNode(2); root->right=createNode(3);
    root->left->left=createNode(4); root->left->right=createNode(5);
    printf("Inorder: "); inorder(root);
    printf("\nPreorder: "); preorder(root);
    printf("\nPostorder: "); postorder(root);
    return 0;
}
```

### B. Graph Traversal – BFS and DFS Algorithms

```text
BFS(G,START): Mark all unvisited; enqueue START and mark visited.
While queue not empty: remove V, print V; for every adjacent unvisited U,
mark U visited and enqueue U.

DFS(G,V): Mark V visited and print V. For each adjacent unvisited U,
call DFS(G,U).
```

### BFS and DFS – C Program

```c
#include <stdio.h>
#define MAX 20
int g[MAX][MAX],visited[MAX],q[MAX],n;
void bfs(int start){
    int f=0,r=0,i,v;
    for(i=0;i<n;i++) visited[i]=0;
    visited[start]=1; q[r++]=start;
    printf("BFS: ");
    while(f<r){
        v=q[f++]; printf("%d ",v);
        for(i=0;i<n;i++)
            if(g[v][i]==1 && !visited[i]){
                visited[i]=1; q[r++]=i;
            }
    }
}
void dfs(int v){
    int i;
    visited[v]=1; printf("%d ",v);
    for(i=0;i<n;i++)
        if(g[v][i]==1 && !visited[i]) dfs(i);
}
int main(){
    int i,j,start;
    printf("Enter number of vertices: "); scanf("%d",&n);
    printf("Enter adjacency matrix:\n");
    for(i=0;i<n;i++)
        for(j=0;j<n;j++) scanf("%d",&g[i][j]);
    printf("Enter start vertex (0 to %d): ",n-1); scanf("%d",&start);
    if(start<0 || start>=n){ printf("Invalid vertex"); return 0; }
    bfs(start);
    for(i=0;i<n;i++) visited[i]=0;
    printf("\nDFS: "); dfs(start);
    return 0;
}
```

Note: The graph program visits adjacent vertices in increasing index order and traverses the connected
component containing the selected start vertex.

## Quick Revision

Stack: LIFO; PUSH, POP.  
Queue: FIFO; ENQUEUE, DEQUEUE.  
Linear Search: checks elements one by one.  
Binary Search: works only on sorted data.  
Singly Linked List: nodes connected using pointers.  
Quick Sort: partition around a pivot.  
Merge Sort: divide, sort and merge.  
Selection Sort: repeatedly selects the minimum.  
BFS: uses a queue.  
DFS: uses recursion or a stack.  
Tree: Inorder, Preorder and Postorder.  

Note: The sorting programs use ascending order. The linked-list examples insert at the end and delete the first
node.
