### Print out address of something
Reference: https://stackoverflow.com/a/27852760/425533
```rust
fn main() {
    let x = 33;
    println!("{:p}", &x); // Note the {:p} placeholder.
}
```
### Borrowing (functions)
Reference: https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#ownership-and-functions
```rust
fn println_with_suffix(word: String) {
    println!("{} the best!", word);
}

fn main() {
    let name = String::from("Boots");

    println_with_suffix(name);

    println!("{}", name); // Compiler error: name is no longer valid here.
}
```
### Referencing (as the opposite of borrowing)
Reference: https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html#references-and-borrowing
```rust
fn println_with_suffix(word: &String) {
    println!("{} the best!", word);
}

fn main() {
    let name = String::from("Boots");

    println_with_suffix(&name);

    println!("{}", name);  // name is available because it is referenced,
                           // ownership is not transferred.
}
```
### Borrowing and mutating in the context of loops
```rust
use std::collections::HashMap;

type Foo = (Box<u8>, Box<i64>);

let mut mapples = HashMap::<String, Foo>::new();

for (_, t) in (0..10).enumerate() {
    &mapples.insert(format!("blah {}", t), (Box::from(b'a'), Box::from(t)));
}

for (_, thing) in mapples.iter_mut() {
    let (_, count) = thing;
    let x: i64 = **count;
    let b = x + 1;
     *count = Box::from(b);
}

println!("{}", mapples.len());

```