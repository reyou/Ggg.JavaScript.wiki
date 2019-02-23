### Queue
```
public class MyQueue<T> {
    private static class QueueNode<T>{
        private T data;
        private QueueNode<T> next;
        public QueueNode(T data){
            this.data = data;
        }
    }
    private QueueNode<T> first;
    private QueueNode<T> last;
    public void Add(T item){
        QueueNode<T> t = new QueueNode<>(item);
        if(last != null){
            last.next = t;
        }
        last = t;
        if(first == null){
            first = last;
        }
    }
    public T Remove() throws Exception {
        if (first == null) throw  new Exception("Queue is empty.");
        T t = first.data;
        first = first.next;
        if(first == null){
            last = null;
        }
        return t;
    }
    public T Peek() throws Exception {
        if(first == null) throw  new Exception("Queue is empty");
        return first.data;
    }
    public boolean isEmpty(){
        return first == null;
    }
}
```
* * * 
### Stack
```
public class MyStack<T>{
     private static class StackNode<T>{
         private T data;
         private StackNode<T> next;
         public StackNode(T data){
             this.data = data;
         }
     }
     private StackNode<T> top;

     public T pop() throws Exception {
         if (top == null) throw new  Exception("Stack is empty.");
         T data = top.data;
         top = top.next;
         return data;
     }

     public void push(T item){
         StackNode<T> node = new StackNode<>(item);
         node.next = top;
         top = node;
     }
     public T peek() throws Exception {
         if(top == null) throw  new Exception("Stack is empty.");
         return top.data;
     }
     public boolean isEmpty(){
         return top == null;
     }
 }
```
* * * 
### Linked List
````
function buildLinkedList(n) {
  let node = {};
  var min = 0;
  var max = 9;
  let random = Math.floor(Math.random() * (+max - +min)) + +min;
  node.val = random;
  var currentNode = node;
  for (let i = 0; i < n; i++) {
    let nextNode = {};
    random = Math.floor(Math.random() * (+max - +min)) + +min;
    nextNode.val = random;
    currentNode.next = nextNode;
    currentNode = nextNode;
  }
  return node;
}
function print(head) {
  let builder = "";
  while (true) {
    builder += head.val + "-> ";
    let next = head.next;
    if (next == null) {
      break;
    }
    head = head.next;
  }
  console.log(builder);
}
let head = buildLinkedList(10);
print(head);

````
* * * 