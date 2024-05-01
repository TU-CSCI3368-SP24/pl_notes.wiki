# Comparing Memory Management Across Languages: Rust, C++, and Python

My delve looks into an overview of memory managament techniques in Rust, C++, and Python, focusing on Rust's borrow checker and comparing it with the memory management strategies in C++ and Python.

## Rust's Borrow Checker

- **Overview**
  - Rust enforces memory safety using a **compile-time** feature known as the borrow checker.
  - Prevents bugs such as data races, buffer overflows, and use-after-free errors.

- **Key Concepts**
  - **Ownership**: Each value in Rust has a unique owner, who's scope controls the lifetime of the value.
  - **Borrowing**: References to data can either be mutable (`&mut`) or immutable (`&`), but not both at the same time.

- **Advantages**
  - Eliminates a wide range of errors common in other systems programming languages (c, c++).
  - Allows for safer concurrent programming without the overhead of runtime checks.

**Example:** Mutable and Immutable borrows conflict with each other
```rust
fn main() {
    let mut numbers = vec![1, 2, 3];

    let first = &numbers[0]; // Immutable borrow
    numbers.push(4); // Compile-time error trying to use mutable borrow to push onto numbers

    println!("First element: {}", first); // Error
}
```
**Corrected Example:** Scoping immutable borrow so they no longer conflict 
```rust
fn main() {
    let mut v = vec![1, 2, 3];

    {
        let r = &v[0];  // Immutable borrow
        println!("First element: {}", r);
    }

    v.push(4);  // Mutable borrow
    println!("Vector after pushing: {:?}", v);
}
```
[rust borrow checker resources](https://doc.rust-lang.org/1.8.0/book/references-and-borrowing.html)
## Memory Management in C++

- **Overview**
  - C++ allows for manual memory management, providing powerful control but requiring careful management to avoid errors.

- **Techniques**
  - **Dynamic Memory Allocation**: Using `new` and `delete` to manage memory manually.
  - **Smart Pointers**: Automated resource management using `std::unique_ptr`, `std::shared_ptr`, etc., which handle object lifetimes more safely.

- **Challenges**
  - Vulnerable to memory leaks, dangling pointers, and buffer overflows if not managed well.
  - Requires manual handling of resource destruction and error handling.

**Example:** Using raw pointers requiring manual memory cleanup
```c++
int main() {
    int* myInt = new int(10);  // Dynamically allocate an integer
    std::cout << "Value: " << *myInt << std::endl;  // Use the allocated integer
    delete myInt;  // Manually delete the allocated integer
    myInt = nullptr;  // Avoid dangling pointer by setting to nullptr
    return 0;
}
```
**Example:** Using smart pointers - gives up some control in exchange for simplicity 
```c++
int main() {
    std::unique_ptr<int> myInt = std::make_unique<int>(10);  // Use smart pointer
    std::cout << "Value: " << *myInt << std::endl;  // Dereference the value from the pointer
    // No need for manual deletion thanks to smarty pants pointer
    return 0;
}
```
[c++ supplementary resource, love this guy](https://www.youtube.com/watch?v=AmjoK55h68Y)

## Memory Management in Python

- **Overview**
  - Python abstracts memory management details from the user, using a garbage collector to manage memory automatically.

- **Features**
  - **Garbage Collection**: Automatically reclaims memory by tracking object references and clearing objects that are no longer in use.
  - **Reference Counting**: Python uses reference counting as a primary garbage collection mechanism to manage and remove unused objects.

- **Advantages**
  - Removes the load from developers, as they do not need to manually manage memory.
  - Minimizes common memory management errors seen in lower-level languages.

- **Limitations**
  - Performance overhead associated with garbage collection.
  - Less control over memory allocation and timing of memory reclamation can be a drawback in high-performance applications.

**Example:** Automatic garbage collection and destructor method implementation
```python
class Resource:
    def __init__(self, id):
        self.id = id
        print(f"Resource {self.id} created")

    def __del__(self):
        print(f"Resource {self.id} destroyed")

def main():
    resource = Resource(1)
    # automatically garbage collected, no need for developer to free memory
    # if implemented will call custom del function for more refined cleanup

if __name__ == "__main__":
    main()
```
[really interesting video if you're curious about python dunder methods and destructor](https://www.youtube.com/watch?v=IFjuQmlwXgU)
