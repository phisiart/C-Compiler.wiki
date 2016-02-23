## Integral constants

```
integral constant
  : int-const
  | enum-const
  | char-const
  | (integral-type) arith-const
  | sizeof expr
```

### Example
```
// global
int a;
int b = (int)&a;
```
`gcc`: okay

`clang`:
```
error: initializer element is not a compile-time constant
```

### Example
```
// global
struct some_struct {
    int a;
    int b;
} inst1, inst2;
int a = &inst1.a - &inst1.b; // This means we need to be able to do some address calculation in compile-time.
```

## Arithmetic constants

```
arith-const
  : int-const
  | float-const
  | enum-const
  | char-const
  | sizeof expr
  | (arith-type) arith-const
```

## Address constants
> An address constant is a pointer to an lvalue designating an object of static storage duration, or to a function designator; it shall be created explicitly, using the unary `&` operator, or implicitly, by the use of an expression of array or function type. The array-subscript `[]` and member-access `.` and `->` operators, the address `&` and indirection `*` unary operators, and pointer casts may be used in the creation an address constant, but the value of an object shall not be accessed by use of these operators.

```
addr-const
  : &(static-lvalue)
  | func-designator
  | 
```

### Example

```
// global
int a[10];
int *b = &a[1];
```
