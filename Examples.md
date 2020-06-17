These examples are taken directly from the test suite.
When the language has matured, I will add more usable examples.

test/runnable/undefined.kan:
```
// Outputs:
// 1 mystruct
// 2 other struct
import "io";

type MyStruct struct {
    id: i32,
    name: string
}

def main() {
    let ms: MyStruct = undefined;
    init(&ms);

    io.printf("%d %s\n", ms.id, ms.name);
    ms = init_ret(undefined);
    io.printf("%d %s\n", ms.id, ms.name);
}

def init(ms: *MyStruct) {
    ms.id = 1;
    ms.name = "mystruct";
}

def init_ret(ms: MyStruct): MyStruct {
    ms = MyStruct { id: 2, name: "other struct" };
    return ms;
}
```
test/runnable/bintree.kan:
```
// Outputs:
// Felix is 20 years old
// Jan is 22 years old
// Robin is 23 years old
import "io";

type Person struct {
    name: string,
    age: i32
}

type Node struct {
    data: Person,
    left: *Node,
    right: *Node
}

type Tree struct {
    root: *Node
}

def insert(tree: *Tree, person: Person): void {
    if tree.root == null {
        tree.root = new_node(person);
        return;
    } 

    insert_node(tree.root, person);
}

def new_node(person: Person): *Node {
    return new Node { data: person, left: null, right: null };
}

def insert_node(node: *Node, person: Person): void {
    if person.age < node.data.age {
        if node.left == null {
            node.left = new_node(person);
        } else {
            insert_node(node.left, person);
        }
    } else if person.age > node.data.age {
        if node.right == null {
            node.right = new_node(person);
        } else {
            insert_node(node.right, person);
        }
    }
}

def traverse(tree: *Tree): void {
    if tree.root == null {
        return;
    }

    traverse_node(tree.root);
}

def traverse_node(node: *Node): void {
    if node == null {
        return;
    }

    traverse_node(node.left);
    io.printf("%s is %d years old\n", node.data.name, node.data.age);
    traverse_node(node.right);
}

def delete_tree(tree: *Tree): void {
    if tree.root != null {
        delete_node(tree.root);
    }
}

def delete_node(node: *Node): void {
    if node == null {
        return;
    }

    delete_node(node.left);
    delete_node(node.right);
    delete node;
}

def main(): void {
    let tree = new Tree { root: null };
    insert(tree, Person { name: "Jan", age: 22 });
    insert(tree, Person { name: "Felix", age: 20 });
    insert(tree, Person { name: "Robin", age: 23 });

    traverse(tree);

    delete_tree(tree);
    delete tree;
}
```
test/runnable/float-add.kan:
```
// Outputs:
// 2.00
import "io";

def main(): void {
    let s = "asdf";
    let f = 1.5 + 0.5;
    io.printf("%.2f\n", f);
}
```
test/runnable/chars.kan:
```
// Outputs:
// h
// a
import "io";

def main(): void {
    let s = "hello";
    let c = *s;

    io.printf("%c\n", c );
    let c: char = 'A';
    io.printf("%c\n", c + ' ');
}
```
test/runnable/simple-malloc.kan:
```
// Outputs:
// Another Street
import "io";

type Address struct {
    street: string
}

type Person struct {
    age: i32,
    address: *Address
}

extern def malloc(size: i32): *Address;
extern def free(ptr: *Address): void;

def main(): void {
    let a = malloc(8);
    a.street = "One Street";

    let p = Person { age: 20, address: a };
    p.address.street = "Another Street";

    io.printf("%s\n", p.address.street);

    free(a);
}
```
test/runnable/void-ptr-cast.kan:
```
// Outputs:
// 42
import "io";

type Person struct {
    age: i32
}

def main(): void {
    let p = Person { age: 42 };
    print_as_int(&p as *void);
}

def print_as_int(ptr: *void): void {
    io.printf("%d\n", *(ptr as *i32));
}
```
test/runnable/string-format.kan:
```
// Outputs:
// My name is: Felix
import "io";

extern def snprintf(fmt: string, size: i32, ...): i32;
extern def malloc(size: i32): string;

def main(): void {
    let s = malloc(100);
    let n = snprintf(s, 100, "My name is: %s", "Felix");

    if n >= 0 && n < 100 {
        io.printf("%s\n", s);
    }

    delete s;
}
```
test/runnable/enums.kan:
```
// Outputs:
// 1
// 1
// 0
// 1
// 1
// 1
import "io";

type MyEnum enum {
    First, Second, Third
}

def main() {
    let x = MyEnum.First;
    let y: MyEnum = MyEnum.Second;

    if x == y {
        io.printf("failed\n");
    }

    y = MyEnum.First;
    io.printf("%d\n", x == y);
    io.printf("%d\n", x == MyEnum.First);
    io.printf("%d\n", x < MyEnum.First);
    io.printf("%d\n", x <= MyEnum.Second);
    io.printf("%d\n", x <= MyEnum.Third);
    io.printf("%d\n", x != MyEnum.Third);
}
```
test/runnable/simple-array.kan:
```
// Outputs:
// 1
// 2
// 3
import "io";

extern def malloc(size: i32): *i32;
extern def free(arr: *i32): void;

def main(): void {
    let arr = malloc(3 * sizeof i32);
    *arr = 1;
    *(arr + 1) = 2;
    *(arr + 2) = 3;

    let i = 0;
    while i < 3 {
        io.printf("%d\n", *(arr + i));
        i = i + 1;
    }

    free(arr);
}
```
test/runnable/void-ptr2ptr-deref.kan:
```
// Outputs:
// 1
import "io";

extern def calloc(num: i32, size: i32): *void;

def main(): void {
    let p: **void = calloc(1, sizeof *void) as **void;
    io.printf("%d\n", *p == null);

    delete p;
}
```
test/runnable/float-cmp.kan:
```
// Outputs:
// 11001
import "io";

def main(): void {
    io.printf("%d", 1.0 > 0.0);
    io.printf("%d", 1.0 >= 0.0);
    io.printf("%d", 1.0 < 0.0);
    io.printf("%d", 1.0 <= 0.0);
    io.printf("%d\n", 1.0 == 1.0);
}
```
test/runnable/char-sub.kan:
```
// Outputs:
// 9
// 0
import "io";

def main() {
    let num = '9' - '0';
    io.printf("%d\n", num);

    let num: i32 = '0' - '0';
    io.printf("%d\n", num);
}
```
test/runnable/empty-struct.kan:
```
// Outputs:

type Struct struct {
}

def main(): void {
    Struct { };

    let empty = Struct { };
}
```
test/runnable/assign-assign.kan:
```
// Outputs:
// 4 4
import "io";

def main(): void {
    let i = 0;
    let j = 0;
    i = j = 4;
    io.printf("%d %d\n", i, j);
}
```
test/runnable/if-statements.kan:
```
// Outputs:
// correct
// correct
// correct
import "io";

def f(i: i32): i32 {
    let x = 20;
    let x = x + 2;
    let x = x + 20 + 2;
    let z = x;
    let v = -i;
    return z + v;
}

def main(): i32 {
    let s = "correct";
    let x = 0;
    if f(2) == 44 {
        s = "Hello World";
        let x = 5;
    } else if f(2) == 43 {
        s = "Wrong result";
    }
    io.puts(s);

    if f(3) == 41 {
        s = "correct";
        let x = 42;
    } else {
        s = "test";
        let x = "test";
    }
    let y = x;
    while x < 2 {
        io.puts(s);
        x = x + 1;
    }
    return 0;
}
```
test/runnable/ptr-arith.kan:
```
// Outputs:
// Hello
// World
import "io";

def main(): void {
    let s = new "World Hello";
    let s2 = "Hello World";

    let str = 6 + *s;
    io.printf("%s\n", str);

    str = 7 + s2;
    str = str - 1;
    io.printf("%s\n", str);

    delete s;
}
```
test/runnable/for-loop.kan:
```
// Outputs:
// 123
// 321
// 100
import "io";

def main(): void {
    let i = 100;
    for let i = 0; i < 3; i = i + 1 {
        io.printf("%d", i+1);
    }
    io.printf("\n");
    for let i = 3; i > 0; i = i - 1 {
        io.printf("%d", i);
    }
    io.printf("\n");
    for ;i < 101; {
        io.printf("%d\n", i);
        i = i + 1;
    }
}
```
test/runnable/linked-list.kan:
```
// Outputs:
// 1
// 2
// 3
import "io";

type Node struct {
    data: i32,
    next: *Node
}

def make_node(data: i32, next: *Node): *Node {
    return new Node { data: data, next: next };
}

def traverse(node: *Node): void {
    let n = node;
    while n != null {
        io.printf("%d\n", n.data);
        n = n.next;
    }
}

def main(): void {
    let third = make_node(42, null);
    let second = make_node(0, third);
    let first = make_node(1, second);

    // overwrite 42 with 3
    *second.next = Node { data: 3, next: null };
    *second = Node { data: 2, next: second.next };

    traverse(first);

    delete first.next.next;
    delete second;
    delete first;
}
```
test/runnable/inner-struct-assign.kan:
```
// Outputs:
// Peter, lives in Berlin in house number 100
// Hans, lives in Neuss in house number 200
import "io";

type Person struct {
    name: string,
    age: i32,
    address: Address
}

type Address struct {
    city: City,
    hnr: string // number of the house
}

type City struct {
    name: string
}

def make_peter(age: i32): Person {
    return Person { 
        name: "Peter", 
        age: age, 
        address: Address {
            city: City { name: "Berlin" },
            hnr: "100"
        } 
    };
}

def main(): i32 {
    let p = make_peter(20);
    let hans = p;
    hans.address.city.name = "Neuss";
    hans.address.hnr = "200";
    hans.name = "Hans";
    io.printf(
        "%s, lives in %s in house number %s\n", 
        p.name, p.address.city, p.address.hnr
    );
    io.printf(
        "%s, lives in %s in house number %s\n", 
        hans.name, hans.address.city, hans.address.hnr
    );
    p.age = 0;
    return p.age;
}
```
test/runnable/ref-op-operator.kan:
```
// Outputs:
// 42
import "io";

type Int struct {
    value: i32
}

def f(ptr: *i32): void {
    *ptr = 42;
}

def main(): void {
    let i = Int { value: 0 };
    f(&i.value);
    io.printf("%d\n", i);
}
```
test/runnable/pointer_param.kan:
```
// Outputs:

def test(ptr: **i32): void {

}

def main(): void {

}
```
test/runnable/deref-call-return.kan:
```
// Outputs:
// 5
import "io";

def main(): void {
    let i = 5;
    io.printf("%i\n", *test(&i));
}

def test(i: *i32): *i32 {
    return i;
}
```
test/runnable/helloworld.kan:
```
// Outputs:
// Hello World
import "io";

def main(): void {
    io.printf("Hello World\n");
}
```
test/runnable/short-circuit.kan:
```
// Outputs:
// first
// second
// third
// all
// first
// first
// second
// first
// at least one
// first
// second
// third
// at least one
// first
// second
// third
// 1
import "io";

def first(ret: bool): bool {
    io.printf("first\n");
    return ret;
}

def second(ret: bool): bool {
    io.printf("second\n");
    return ret;
}

def third(ret: bool): bool {
    io.printf("third\n");
    return ret;
}

def main() {
    if first(true) && second(true) && third(true) {
        io.printf("all\n");
    }

    if first(false) && second(true) && third(true) {
        io.printf("all\n");
    }

    if first(true) && second(false) && third(true) {
        io.printf("all\n");
    }

    if first(true) || second(false) || third(true) {
        io.printf("at least one\n");
    }

    if first(false) || second(false) || third(true) {
        io.printf("at least one\n");
    }

    let b = first(true) && (second(false) || third(true));
    io.printf("%d\n", b);
}
```
test/runnable/escape-seq.kan:
```
// Outputs:
// \\\
// 0
// abc
// 	t	t"
import "io";

def main(): void {
    // "\\"
    // "\\0"
    // "\\n"
    // "\\r"
    // "\\t"
    let n = "\0";
    io.printf("\\\\\\\n");
    io.printf("%d\n", *n);
    io.printf("abc\n");
    io.printf("\tt");
    io.printf("\tt\"\n");
}
```
test/runnable/fib.kan:
```
// Outputs:
// 144
import "io";

def fib(n: i32): i32 {
    if n <= 1 {
        return n;
    }

    return fib(n - 2) + fib(n - 1);
}

def main() {
    io.printf("%d\n", fib(12));
}
```
test/runnable/param-assign.kan:
```
// Outputs:
// 42
// 2
import "io";

def f(i: i32): void {
    i = 42;
    io.printf("%d\n", i);
}

def main(): void {
    let i = 2;
    f(i);
    io.printf("%d\n", i);
}
```



