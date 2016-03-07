4 scopes: function, file, block, prototype

function: label name, unique
file: global (outside any block)
block: function param + inside block
prototype: param in prototype

3 linkages: external, internal, none

static + file scope = internal

extern = file scope

### Functions
#### Func decl inside block
```C
int main() {
    int foo(int arg); // no assembly created
    return foo(0);
}
```

```C
int main() {
    int foo(int arg);
    int foo(float arg); // error: conflicting types for ‘foo’
    return foo(0);
}
```

```C
int main() {
    int foo(int arg);
    int foo(int arg); // okay
    return foo(0);
}
```

```C
int main() {
    extern int foo(int arg); // no extra assembly created
    return foo(0);
}
```

```C
int main() {
    int foo(int arg);
    {
        int foo(float arg); // error: conflicting types for ‘foo’
    }
    return foo(0);
}
```

```C
int bar() {
    int foo(float arg);
    return foo(3.0);
}

int main() {
    int foo(int arg); // error: conflicting types for ‘foo’
    return foo(0);
}
```

#### Func decl outside block
