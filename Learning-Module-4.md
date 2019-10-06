## Repetitive Structures
Repetitive structures are a method for forcing a program to re-run lines of code rather than repeating the code in sequence. Benefits of repetitive structures include:
- shorter, simpler code
- less likelihood for mistakes
- greater ease in implementing widespread changes

Examples of repetitive structures include `while` loops and `for` loops, discussed on this page below.

***


### `while` loops
The most simple repetitive structure is a `while` loop. These loops have two components: a condition which they test for, and a statement they execute on a loop. Because `while` loops check whether a condition is true or false before running, they are known as **pre-test loops**.

A `while` loop will only end if a condition changes within its statement which causes its run condition to become false. If no such condition exists, the loop will never stop, and it will become an **infinite loop**.
#### Examples of `while` loops

###### This loop will print 1, 2, 3, then stop:
```
num = 1

while (num <= 3):
  print(num)
  num = num + 1
=========================================
1
2
3
```
  
###### This loop won't print anything:
``` 
num = 4

while (num <= 3):
  print(num)
  num = num + 1
=========================================
```

###### This loop will run infinitely:
```
num = 1

while (num <= 3):
  print(num)
=========================================
1
1
1
...
```

***

### `for` loops
Also known as **count-controlled loops** `for` loops have more options for control than simple `while` loops. They are designed to work with data sequences, and use a **target variable** to reference each item in a sequence as the loop iterates.

```
for variable in [val_1, val_2, val_3]:
  statement executes
```
In the example above, **variable** is the target variable which is referenced in each iteration as the loop moves through the data sequence (**val_1, val_2, val_3**).

```
print('This program prints the first 5 prime numbers:')
for num in [2, 3, 5, 7, 11]:
  print(num)
=======================================================
This program prints the first 5 prime numbers:
2
3
5
7
11
```

#### The `range` function

This function returns an **iterable object**, or an object with a sequence of values that can be iterated over. For example, 5 can be interated from 0 to 5 as 0, 1, 2, 3, 4.

Remember than when using range, the iterable object is considered the ending limit. That is to say, as in the above example, we stop iterating *before* 5, not *at* 5. It is non-inclusive to 5.

There are several characteristics to `range` functions. One argument will be interpreted as the ending limit (non-inclusive). Two arguments will be interpreted as a starting value (inclusive) and an ending limit (non-inclusive). Three arguments will be interpreted as an additional step value.

###### Begins at 1, goes up to 10, changes by 2:
```
for num in range (1, 10, 2):
  print(num)
=========================================
1
3
5
7
9
```
