# Code styling
On this page, you can see, how to code in JCSP

## Comments
**One line**

`//This is a comment`
or
`#This is a comment`

**More lines**
`/* This comment can be more than one line long */`

## Semicolons
It's not required to write semicolons at the end of a line. But it's also not an error.
Two examples to clearify this:

**Method 1**
`var number = 2.3`

**Method 2**
`var number = 2.3;`

We recommend to write the code in a consistent way, otherwise it is not so easy to read.

## Curly brackets
You can use curly brackets to define a block. But you can also write your code in Python style with tabs.

Two examles:
```
for (var i in 2...5)
    thirdNumber = add(i, secondNumber as Int)
    secondNumber = add(thirdNumber, 0.3) as Double
```
```
for (var i in 2...5)
{
    thirdNumber = add(i, secondNumber as Int)
    secondNumber = add(thirdNumber, 0.3) as Double
}
```

## Variable definition
There are two possibilities to declare variables.
- C-Style
  `Int foo = 42;`
- Swift Style
  `var foo : Int = 42`