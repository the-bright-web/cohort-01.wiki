# Fizz Buzz!
- [Intro video](https://www.youtube.com/watch?v=QPZ0pIK_wsc)

## For loop
```
// prints numbers from 0 to 100

for i := 0; i < 101; i++ {
  fmt.Println(i)
}
```

### The for loop is designed to make it easy to repeat a section of code using a counter variable, `i`.

It combines the following into a single statement:
- creation of a variable (`i := 0`)
- a boolean condition that determines if the loop will run again (`i < 101`)
- an update to the variable after each run (`i++` means increase `i` by `1`)
- the code to repeat, inside `{ }`

## Modulo operator (aka MOD or %)

### `10 MOD 3` returns the ***remainder*** after dividing 10 by 3

### `10 MOD 3 == 1`

In Go (and most programming languages), we use the percent sign for modulo: `%`

`24 % 5 == 4`

It’s great for answering the question: is `x` divisible by `y`???

---

[Finished code](https://repl.it/@eemshi/fizzbuzz)