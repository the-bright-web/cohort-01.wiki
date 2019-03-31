# ° . Table of Contents . °
* [_Why Go?_](https://github.com/the-bright-web/cohort-01/wiki/Intro-to-Programming-(Go)#why-go)
* [_Ladders to the Moon_](https://github.com/the-bright-web/cohort-01/wiki/Intro-to-Programming-(Go)#video-ladders-to-the-moon---ramsey-nasser--eyeo-2015-315---1312)
1. [Data types](https://github.com/the-bright-web/cohort-01/wiki/Intro-to-Programming-(Go)#1-data-types)
2. [Variables](https://github.com/the-bright-web/cohort-01/wiki/Intro-to-Programming-(Go)#2-variables)
3. [Boolean expressions](https://github.com/the-bright-web/cohort-01/wiki/Intro-to-Programming-(Go)#3-boolean-expressions)
4. [If statements](https://github.com/the-bright-web/cohort-01/wiki/Intro-to-Programming-(Go)#4-if-statements)

![](https://cdn-images-1.medium.com/max/1600/1*vHUiXvBE0p0fLRwFHZuAYw.gif)
[Source: [DeviantArt](https://www.deviantart.com/kirael-art/art/Go-lang-Mascot-458285682)]

# Why Go?

Go (or "Golang") is an open source programming language developed by Google that was first released in 2009. Since then it has been steadily growing in adoption. We decided to use Go for the backend of this project because it's faster, more stable, and has less syntax than other popular languages. 
> "Go will be the server language of the future." -Tobias Lütke, founder of Shopify

![](https://cdn-images-1.medium.com/max/1600/1*xbsHBQJReC5l_VO4XgNSIQ.png)
_Concurrency is the ability to run many processes at the same time._

![](https://cdn-images-1.medium.com/max/1600/1*nlpYI256BR71xMBWd1nlfg.png)
_Code readability vs. efficiency_
> Source: [Keval Patel, "Why should you learn Go?"](https://medium.com/@kevalpatel2106/why-should-you-learn-go-f607681fad65) (click to read more)

***
***

## Video: [Ladders to the Moon](https://vimeo.com/134734733) (3:15 - 13:12)
_Talk by Ramsey Nasser @ Eyeo 2015_

***
***

# 1. Data types
### All values in a programming language have a "type" - such as an *integer*, *Boolean*, or *string* - that dictates how the computer will interpret it. For example `7 + 5` is interpreted differently from `"7" + "5"`
![](https://s3.amazonaws.com/stufff/primitive.png)
### Primitive data types are the basic building blocks of data. They are universal across all programming languages (for the most part).

## TRY THIS:
* Open [https://goplay.space](https://goplay.space) to start writing Go!
  * Ephemeral "play space"
  * Customize settings
* Print "hello world"
* Print `7 + 5`
* Print `"7" + "5"`

[[View complete solution](https://goplay.space/#lgUAvEWbIj9)]

***
***

# 2. Variables
### A variable is a placeholder for a piece of information that can change over time. It's actually a reference to a specific location in memory where the value is stored/updated.

* CREATING A VARIABLE:

![](https://s3.amazonaws.com/stufff/go-var-create-600.png)

* UPDATING A VARIABLE:

![](https://s3.amazonaws.com/stufff/go-var-update1-600.png)

### Instead of reading `=` as "equals", we read it as "gets the value"

## TRY THIS:
* Create a variable called `score` that gets the value 0
* Print the value of `score`
* Update `score` to get its *current value* + 5
* Print the value of `score` again
* Update `score` to get its *current value* - 2
* Print the value of `score` again

[[View complete solution](https://goplay.space/#YvjdIc4zQ8n)]

***
***

# 3. Boolean expressions
* [Worksheet](https://docs.google.com/document/d/1jc3oNeB2Y19Y1fz9rQJ10JavfBnXfgHeXTxlU-w_YIk/edit?usp=sharing)

***
***

# 4. If statements

### Let's write a program that tells us whether a number is odd or even.

### In order to do this, we'll need the modulo operator (%)
* `num % 2` returns the **remainder** after dividing `num` by `2`
* If it returns `0`, we know `num` is an even number

### Possible solutions:
* [Using "if" only](https://goplay.space/#3uAnjjPOTjz)
* [Using "if" & "else"](https://goplay.space/#YvjdIc4zQ8n)