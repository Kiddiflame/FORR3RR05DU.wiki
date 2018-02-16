1.9)
`def hanoi(n, source, helper, target):`
    `if n > 0:`
        `hanoi(n - 1, source, target, helper)`
        `if source:`
            `target.append(source.pop())`
        `hanoi(n - 1, helper, source, target)`
        
`source = [4,3,2,1]`
`target = []`
`helper = []`
`hanoi(len(source),source,helper,target)`

`print source, helper, target`

1.10) 

`-Verk 14`

`def program(num):`
    `if num > 1:`
        `print(num)`
        `if num %2 == 0:`
            `return program(num/2)`

        `else:`
            `return program(3*num +1)`

    `else:`
        `print(num)`
        `return num`


`program(13)`


`-Verk 15`
`def calculate(x,y):`
    `path = 0`
    `if x < 10:`
        `path += calculate(x+1,y)`
    `if y < 10:`
        `path += calculate(x, y+1)`
    `else:`
        `return 1`

    `return path`

`print(calculate(0,0))`