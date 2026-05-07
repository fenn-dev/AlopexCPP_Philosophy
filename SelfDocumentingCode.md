# Self-Documenting Code

Comments are often the symptom of Ambiguous naming and abstract code. The need for comments are a sign to refactor

### 1. Expresive naming over annotations

Variables and functions must describe their purpose and data.
This means that you should avoid examples such as
```cpp
int d; // duration in ms
```
and instead should aim for either
```cpp
int duration_ms;
```
or the much more expressive and preffered option
```cpp
using ms = int;
ms duration;
```

---

### 2. The type system as documentation

Leverage C++ types to make the intent clear upon call and decleration.

* Booleans: Avoid "Boolean blindness."
    * Bad: 
        ```cpp
        void set_status(bool, bool);
        ```
    * Good: Use an `enum class` to make the call site readable:
        ```cpp
        set_status(Power::Active, Visibility::Hidden);
        ```
    * Exception: A single boolean is acceptible if the function name explicitly describes the toggle
        ```cpp
        enable_vsync(true);
        ```

* Constants and immutability: Use the compiler to document state.
    * Use `constexpr` for values that are fixed at compile-time. This tells the reader that teh value will never change during execution.
    * Use `const` for any variable that should not be modified after intialization. It documents the "Read-Only" nature of the data.

* Ownership & Lifetimes: Use Smart Pointers to document who "owns" the data.
    * `std::unique_ptr` tells the reader that it's the sole owner of this resource.
    * `std::shared_ptr` tells the reader that this resource has a shared dependency.
    * Raw pointers `*` are used only as "observers". They document that the function uses the data but is not responsible for its lifetime.

* Expressive Return Types: Document failiure directly in the signature
    * instead of returning a "magic number" (like `-1` for error), use `std::optional<T>` to document that a value might not exist, or `std:.expected<T, E>` to document exactly why a process might fail.

---

### 3. The "Why" Exception

Comments are permitted **only** when the "why" cannot be expressed through code:
*   Explaining complex mathematical algorithms.
*   Complex loops or non-obvious low-level calls.
*   Contextual "why"—explaining the reasoning behind a non-standard architectural choice.

---

### 4. Function and Class documentation

Functions and classes are permitted a comment above the declaration to act as documentation. 
*   Preferably use **Doxygen** to act as documentation for the declaration.
*   This ensures APIs and functions are easily understandable and safely documented for external use without requiring comments within the implementation itself.

---

[Back to README](README.md)