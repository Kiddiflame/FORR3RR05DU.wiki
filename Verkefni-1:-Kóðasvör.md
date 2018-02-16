1.10) 

-Verk 14

_def program(num):_
    _if num > 1:_
        _print(num)_
        _if num %2 == 0:_
            _return program(num/2)_

        _else:_
            _return program(3*num +1)_

    _else:_
        _print(num)_
        _return num_


_program(13)_


-Verk 15
_def calculate(x,y):_
    _path = 0_
    _if x < 10:_
        _path += calculate(x+1,y)_
    _if y < 10:_
        _path += calculate(x, y+1)_
    _else:_
        _return 1_

    _return path_

_print(calculate(0,0))_