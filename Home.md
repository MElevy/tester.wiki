Welcome to the tester wiki!
Tester is a module that can test your scripts(not for errors though)
let's take a look at the class(es)/function(s)
`instanceName=test(testName)`
This creates an instance of the class test
>`instanceName.test(code,results)`
>Executes that code invisibly (without showing the results) and checks if the result is the same as the *results* parameter. Returns True if it is the same, if it isn't, it returns False.
>>also prints a bunch of info

>`instanceName.qtest(code, results)`

>returns True if the output of the code is the same as the *results* parameter, if it isn't, it returns False
