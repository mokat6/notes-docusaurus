```rust
fn string_test(
    a: String,
    b: &String,
    c: &str
) {}

//  Callsite    
   string_test(
        // String::from("red"), 
        "red".to_string(),
        
        &String::from("green"), 

        // "blue",
        String::from("blue").as_str()
    );


```

String, ref to string, string slice

## When to use which?
String - need to grow. Need ownership.  
&String  - rarely!
&str - use like read only string. Also if you want to slice a string owned by something else.


