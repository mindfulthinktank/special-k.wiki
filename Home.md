# Hello World

## Complete form
    program
      print "hello world"
    end program

## Short hand
    print "hello world"
    // program is implied

# C-Style Elements
The following are adopted verbatim from Java
* Comments
* Identifiers (there are more allowances in Special K)
* Expressions
* Literals

# Types
* All standard Java built in types plus
* Collection types: list, set, array, linked list, single linked list, double linked list, stack, queue, priority queue

For example

    s is a stack
    s is a stack of numbers
    s is a array stack of numbers

And operations are some of what's expected:
    push 10 on s
    pop s
    top of s
    s[2]
    second element of s

# Variable Declaration
    x is a number
    x and y are numbers
    x, y are numbers
    x, y, and z are numbers

## Variable initialization
    x is a number initialized to 10
    initialize x to 10
    change x to 11

## String Formatting and Printing to Console
    x is a number initialized to 10
    s is a string initialized to "{x:name} is {x:value}"
    print s
    print x
    print "{x:name} is {x:value} is the same as {s} or {s:value}"
    print "{x:value:long}" // default is %d or integer

## Classes, Methods, Routines, Functions

    a stack is an abstract generic class
    a stack encapsulates the following
      items, a generic array
      count, a number
      default capacity, a constant number initialized to 1024

    a stack can be used in the following ways
      create the stack
        initialize count to 0
        initialize items to a new generic array of size default capacity

      double the capacity of the stack
        copy is a new generic array of size 2*size of items
        COPY ARRAY items to copy
        change items to copy

      clear the stack
        change count to 0

      push on the stack
        item, a generic object
        if count is equal to size of array then
          double the capacity of the stack
        change items[count] to item
        increase count by 1

      pop off the stack
        item, a generic object, return value
        if count is equal to 0 then
          fail "there is nothing to pop"
          return null

        change item to items[count-1]
        decrease count by 1
        return item

    s is a stack of numbers
    push 0 on s
    clear s
    push 1 on s
    push 2 on s
    pop s
    pop n off the stack