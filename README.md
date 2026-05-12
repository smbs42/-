#include 
#include 
// 定义链表节点结构
typedef struct Node {
int data;          // 数据域（存储元素）
struct Node next; // 指针域（指向下一个节点）
} Node, LinkList;
// 初始化链表（创建头节点）
void InitList(LinkList L) {
L = (Node)malloc(sizeof(Node));  // 头节点（不存储数据）
if (!L) {
printf("内存分配失败!\n");
exit(1);
}
(L)->next = NULL;  // 头节点的next初始化为NULL
}
// 创建链表（尾插法，输入元素）
void CreateList(LinkList L) {
int n;
printf("请输入链表元素个数：");
scanf("%d", &n);
if (n data = val;
newNode->next = NULL;
tail->next = newNode;  // 尾节点的next指向新节点
tail = newNode;        // 尾指针移动到新节点
}
}
// 链表查找（按值查找）
Node LinkSearch(LinkList L, int target) {
Node p = L->next;  // 从第一个节点（头节点的下一个）开始遍历
while (p != NULL) {
if (p->data == target) {
return p;  // 找到，返回节点指针
}
p = p->next;
}
return NULL;  // 未找到
}
int main() {
LinkList L;
int target;
Node result;
// 1. 初始化链表
InitList(&L);
// 2. 创建链表（输入元素）
CreateList(L);
// 3. 输入要查找的目标值
printf("请输入要查找的整数：");
scanf("%d", &target);
// 4. 执行查找
result = LinkSearch(L, target);
// 5. 输出结果
if (result != NULL) {
    printf("查找成功!目标值%d位于链表的节点（地址：%p）。\n", target, result);
    // 若需获取节点位置（如第几个节点），可添加计数器（此处省略）
} else {
    printf("查找失败!目标值%d不在链表中。\n", target);
}

// 释放链表内存（避免内存泄漏）
Node p = L->next;
while (p != NULL) {
    Node q = p->next;
    free(p);
    p = q;
}
free(L);  // 释放头节点

return 0;
}
