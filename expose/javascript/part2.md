1. 3 because `var i` ignores block-level scope. The last change on the variable is 3.
2. 150 because the same reason as above. And the last change on the variable is 150.
3. 150 because the same reasone as above. And the last change on the variable is 150.
4. [50, 100, 150] since number is not the reference types. The value will be copied to the list.
5. `i` is not defined sine the block scope in `for` loop.
6. `discountedPrice` is not defined because the same reason as above.
7. 150 since it is in the block scope.
8. [50, 100, 150] since the variable `discounted` is in the block scope of function `discountPrices()`
9. `i` is not defined.
10. 3 becuase the length of the list `prices` is 3.
11. [50, 100, 150] since `discounted` just store a address of the object. No any error since the value(address) in stack is not changed.
12. A). student.name;
12. B). student['Grad Year'];
12. C). student.greeting();
12. D). student['Favorite Teacher'].name;
12. E). student.courseLoad[0];
13. A). '32' since the operation of `+` will play a role of concatenation and convert 2 to a string. Then '3' + '2' = '32'.
13. B). 1 since the `-` operator just a subtraction and it will convert `3` to a number. Then 3 - 2 = 1.
13. C). 3 since the operation will convert `null` to 0.
13. D). '3null' since the operation will convert `null` to string 'null'.
13. E). 4 since the operatoin will convert `true` to 1.
13. F). 0 since the operatoin will convert `false` to 0 and `null` to 0.
13. G). '3undefined' since the operation will convert `undefined` to string 'undefined'.
13. H). NaN since `undefined` is not a number.
14. A). ture since '2' will be converted to number 2.
14. B). false since if both are strings, comparing strings.
14. C). true since '2' will be converted to 2.
14. D). false since `===` operation will not convert any thing.
14. E). false since ture is 1.
14. F). ture since Boolean(2) will convert not 0 to true.
15. `==` comparing object with converting, and `===` comparing object without converting. For example `ture == 1` return ture, and `true === 1` return false.
16. 
17. [2, 4, 6]. After the modifyArray call, the address of `array` and `callback` will be passed to the function. Then the velues of array will store into a `stack ` as the arguments then call the `doSomething()` by the address. Just as how an assembly language works. 
18. 
19. 1, 4, 3, 2 on different line.