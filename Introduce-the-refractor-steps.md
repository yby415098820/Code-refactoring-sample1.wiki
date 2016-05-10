Welcome to the Code-refactoring-sample1 wiki!

goal: 
1. designer can update the opening time,the activity config much more easily than before.
2. programmers can add another or update one activity in 10 minutes , now it needs to modify many places in the socking code!
3. make code more abstractly and clearly.and make config more flexible.

steps
********1. add the origin file ********
client code
ActivityLayer.ts
ActivityUtil.ts
Util.ts

2.for safe, do not delete the over detailed codes, replace them by codes which can refactor,
(将过于具体的代码,先不删除,先用便于重构的代码替换掉, 为了安全)
ActivityLayer.ts









