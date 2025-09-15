## Comments
```
|| This is a lined comment : it will end at the next line

|
  This is a multi line comment.
  It will end at the next "|" character or the file's end
|
```

## Primary types
* numbers: `5`; `-5`; `.25`; `0.85`; `15_256_268.20_68`
* strings: `"lorem ipsum"`; `'lorem ipsum'`; `"1 + 2 = &(1 + 2)"`
* arrays: `{}`; `{1, 6, 2 + 3, "hello"}`
* objects: `{:}`; `{property: true, foo: false, 15: 15}`
* booleans: `true`; `false`

## Define a variable
```
foo: true;
hello: -5;

|| Bellow is a constant
const:: hello;
```

## Define functions
```
|| Because there is only 1 instruction inside this function, this instruction is returned
fn my_func(arg1, arg2,
  arg1 - arg2
)

fn print(message,
  || This will return nothing because of the ending ";" character
  std.out.append(message);
)
```

## Access array/object properties
```
my_arr:: {
  || Bellow = anonymous functions that returns 0/1
  fn(0),
  fn(1)
};
std.out.append("printed argument #&(my_arr.0())");

my_obj:: {
  props: true,
  5: false,
};
std.out.append("props = &(my_obj.props) & 5 = &(my_obj.(2 + 3))");
```