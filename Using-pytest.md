> python code를 테스트 하기 위해서는 다양한 방법이 있습니다.  
> python에서 제공하는 _**unittest**_ 모듈도 있지만 _**pytest**_ 라는 쓰기 쉬운 패키지도 있습니다.  
> 이번 글에서는 _**pytest**_ 사용법에 대해서 알아보겠습니다.   
> 자세한 사용법은 [pytest.org](https://pytest.org/) 를 참고하세요

# install 
```
$ pip3 install pytest 
```
pip을 사용하여 바로 pytest 를 설치하시면 됩니다.  

# directory structure
> 예제 코드들은 [여기](https://github.com/ngh3053/travis_test)에 있습니다.  
```
/ travis_test
    / ngh_func
        __init__.py
        hello.py
        math.py
    / test
        test_hello.py
        test_math.py
    setup.py
```
`ngh_func` 패키지 안에 저희가 테스트할 모듈들(`hello.py`, `math.py`)이 있습니다.  
`setup.py`를 이용해 패키지를 설치하고 `test`코드에서 테스트할 모듈들을 사용하도록 합시다. 

# make module 
테스트를 진행하기 위해서 일단 테스트를 해볼 간단한 모듈을 만들어 봅시다.
```
# hello.py
def hello_ko():
	return "안녕"

def hello_en():
	return "Hello"

def hello_repeat(lang, rep):
	if lang == 'ko':
		hello_str = hello_ko()
	elif lang == 'en':
		hello_str = hello_en()
	else:
		return False

	return '_'.join(hello_str for _ in range(rep))
```
```
# math.py
def abs(x):
	return x if x >= 0 else -x

def inc(x):
	return x + 1

def abs_sum(*argv):
	return sum(abs(x) for x in argv)

def abs_inc_sum(*argv):
	return sum(inc(abs(x)) for x in argv)
```

# make test 
모듈이 작성되었으니 이제 테스트 코드를 만들어봅시다.  
```
# test_hello.py
import ngh_func.hello as h

def test_hello_en():
	assert h.hello_en() == 'Hello'

def test_hello_ko():
	assert h.hello_ko() == '안녕'

def test_hello_repeat():
	assert h.hello_repeat('en', 2) == 'Hello_Hello'
	assert h.hello_repeat('en', 1) == 'Hello'
	assert h.hello_repeat('ko', 3) == '안녕_안녕_안녕'
```
```
# test_math.py
import pytest
import ngh_func.math as m

@pytest.fixture
def num():
	return -10

@pytest.fixture
def num_list():
	return -1, -2, 3, 4

def test_abs(num):
	assert m.abs(num) == 10

def test_inc(num):
	assert m.inc(num) == -9

def test_sum1(num_list):
	assert m.abs_sum(*num_list) == 10

def test_sum2(num_list):
	assert m.abs_inc_sum(*num_list) == 14
```
각 테스트 파일의 이름은 `test_*.py` 혹은 `*_test.py`로 구성되어야 합니다.  
그리고 테스트 파일안의 함수는 `test_*`로 시작해야 합니다.  
테스트 코드를 작성할 때 위의 코드처럼 assert 문을 사용합니다. 모듈안에 함수가 원하는대로 작동하는지를 검사할 수 있습니다.    
한편 `math.py`를 보면 `@pytest.fixture` 이란 annotation이 있습니다.   
이를 정의하면 annotation 된 함수는 다른 테스트 함수의 파라미터로 사용됩니다.  
예를 들어 `num` 함수는 `test_abs`, `test_inc` 함수의 인자로, `num_list` 함수는 `test_sum1`, `test_sum2`의 인자로 사용됩니다. 


# hello pytest
예제가 일단 패키지 구조를 가지기에 먼저 설치를 진행해야 합니다. 
```
$ python3 setup.py install
```
이제 pytest 를 진행해봅시다.
```
$ pytest
```
그럼 pytest 가 현재 폴더내에 test 파일들을 찾아서 test를 수행합니다. 

```
================================== test session starts ===================================
platform linux -- Python 3.5.2, pytest-3.5.1, py-1.5.3, pluggy-0.6.0
rootdir: /mnt/c/Users/ngh30/Desktop/travis_test, inifile:
collected 7 items

test/test_hello.py ...                                                             [ 42%]
test/test_math.py ....                                                             [100%]

================================ 7 passed in 0.04 seconds ================================
```
그럼 이와 같이 테스트 결과가 나오는 것을 볼수 있습니다.  
저희가 정의한 테스트 함수가 7개이기 때문에 `collected 7 items`가 출력됩니다.  
그리고 그 7개의 테스트 함수에 대해 테스트를 진행하고 통과가 되면 위와 같이 출력됩니다. 
