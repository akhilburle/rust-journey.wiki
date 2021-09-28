Page to store notes from days when I've learned something. Don't feel pressured to write anything here. I'm clumsy, so it's fine if I learn and don't note anything down.

## 09/26/21 (Sunday)
* signed integers: i8, i16, i32, i64, i128 and isize (pointer size)
* unsigned integers: u8, u16, u32, u64, u128 and usize (pointer size)
* floating point: f32, f64
* char Unicode scalar values like 'a', 'α' and '∞' (4 bytes each)
* bool either true or false
* and the unit type (), whose only possible value is an empty tuple: ()

* > In Rust, the compiler guarantees that when you state that a value won’t change, it really won’t change. That means that when you’re reading 
  > and writing code, you don’t have to keep track of how and where a value might change. Your code is thus easier to reason through.

  > But mutability can be very useful. Variables are immutable only by default; as you did in Chapter 2, you can make them mutable by adding mut 
  >   in front of the variable name. In addition to allowing this value to change, mut conveys intent to future readers of the code by indicating 
  >   that other parts of the code will be changing this variable’s value.
* Mutable References:
  * You cannot make more than 1 mutable reference of a variable within the same scope
  * However, you can make as many immutable references as needed without a limit
  * You also cannot make a mutable reference when an immutable reference exists
    * ```Note that a reference’s scope starts from where it is introduced and continues through the last time that reference is used. For instance, this code will compile because the last usage of the immutable references occurs before the mutable reference is introduced```

## 09/27/21 (Monday)
*  To define a tuple struct, start with the struct keyword and the struct name followed by the types in the tuple. For example, here are definitions and usages of two tuple structs named Color and Point:
```
    struct Color(i32, i32, i32);
    struct Point(i32, i32, i32);

    let black = Color(0, 0, 0);
    let origin = Point(0, 0, 0);
```
Note that the black and origin values are different types, because they’re instances of different tuple structs. Each struct you define is its own type, even though the fields within the struct have the same types. For example, a function that takes a parameter of type Color cannot take a Point as an argument, even though both types are made up of three i32 values. Otherwise, tuple struct instances behave like tuples: you can destructure them into their individual pieces, you can use a . followed by the index to access an individual value, and so on.