konlp의 code rule은 기본적으로 [PEP 8](https://www.python.org/dev/peps/pep-0008/)을 따릅니다.  
이 문서에서는 konlp의 Code Rule중 중요하게 다루는 기본 규칙에 대해서 명시합니다.  
이 문서에 없는 규칙은 [PEP 8](https://www.python.org/dev/peps/pep-0008/), [PEP 8 on konlp](https://github.com/konltk/konlp/wiki/PEP-8-:-Style-Guide-for-Python-Code)에서 확인하시면 됩니다.  
  
# 외부 프로그램 실행 
konlp에서 권장하는 사항은 subprocess를 사용하는 것입니다.  
아래는 subprocess 를 사용하는 예제입니다. 
```python
p = subprocess.Popen(cmd, stdin=stdin, stdout=stdout, stderr=stderr)
(stdout, stderr) = p.communicate()
if p.returncode != 0:
    raise RuntimeError()
```

# pyjnius 
자바 라이브러리(jar)를 사용할 일이 있다면 pyjnius를 사용해주세요. 
pyjnius를 사용할 때 jnius_config로 classpath를 설정할텐데 konlp에서는 자동으로 jar를 탐색하여 classpath를 추가하기 때문에 따로 classpath를 설정할 필요가 없습니다.  
따라서 바로 jnius를 import 하여 쓸 수 있습니다.
```python
# 이 부분은 별도로 할 필요가 없습니다.
# import jnius_config
# jnius_config.add_classpath('some/jar/path')

# 바로 jnius를 import하여 사용하시면 됩니다. 
from jnius import autoclass
jstr = autoclass('java.lang.String')
```


  
# [Indentation](https://github.com/konltk/konlp/wiki/PEP-8-:-Style-Guide-for-Python-Code#indentation)
들여쓰기는 4개의 공백 문자(space)를 사용합니다. 탭 문자(\t)가 아닌 공백 문자(space)입니다.  
소괄호, 중괄호, 대괄호를 쓸 때는 여러 줄을 사용할 수 있습니다. 여러줄을 사용할 때에는 보기 편하게 들여쓰기를 맞춰야합니다.  
```python
# 함수 인자 시작을 기준으로 수직 정렬하세요.
foo = long_function_name(var_one, var_two,
                         var_three, var_four)

# 함수내용과 구분하기 위해 들여쓰기 단계를 추가하세요.
def long_function_name(
        var_one, var_two, var_three,
        var_four):
    print(var_one)

# Hanging indents 는 들여쓰기 단계를 추가해야 합니다. 
foo = long_function_name(
    var_one, var_two,
    var_three, var_four)
```

# [Naming Rule](https://github.com/konltk/konlp/wiki/PEP-8-:-Style-Guide-for-Python-Code#naming-conventions)
## Encoding
기본적으로 encoding은 `UTF8`로 사용합니다.  
  
## Names to Avoid
I, O, l과 혼동이 쉬운 한 글자 변수는 사용하지 않습니다.  
  
## Package and Module names
모듈은 모두 소문자로 된 짧은 이름이어야 합니다.  
가독성을 위해서 밑줄을 사용할 수 있습니다. 
C/C++ 확장 모듈은 밑줄(_)로 시작합니다.   
```
somepackage
    / module
        / foo.py
        / bar.py
    / some_long_name_module
        / foo.py
        / bar.py
        / baz.py
```

  
## Class Name
class는 CapWords(CamelCase)를 적용합니다.  
```python
class Operator:
    pass

class BaseClass:
    pass

class SomeClassByCamelCase(BaseClass):
    def __init__(self):
        pass

```
  
## Function and variable names
함수의 이름은 소문자이며, 단어들 사이에는 밑줄(_)을 사용하여 구분을 합니다.  
변수 이름은 함수 이름 규칙을 따릅니다.  
```python
def foo():
    print('foo function call')

def some_long_name_function(some_variable):
    another_variable = '<{}>'.format(str(some_variable))
    return another_variable

```
  

## Contants
상수는 대문자로 작성하고 단어들은 밑줄(_)로서 구분합니다.  
```python
MAX_HANGUL_STRING_LEN = 0xFFFF
HANGUL_JAUM_GIYEOK = 'ㄱ'
```

  

## Naming Style
변수명에서 밑줄(_)은 위치에 따라 의미가 다릅니다.  
```
_single_leading_underscore: 내부적으로 사용되는 변수
single_trailing_underscore_:파이썬 기본 키워드와 충돌을 피할 때
```
  
# [docstring](https://github.com/konltk/konlp/wiki/PEP-8-:-Style-Guide-for-Python-Code#documentation-strings)
KoNLTK에서는 docstring은 [google style](https://google.github.io/styleguide/pyguide.html#Comments)을 따릅니다. [(예제 코드)](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html)  
  
* docstring은 각 class와 function정의 밑에 써주시면 됩니다.
* 한 줄이든 여러 줄 주석은 모두 three double-quote(""")를 사용하여서 작성합니다.
## Funtions and Methods
함수에는 아래의 3가지 이유가 아니면 docstring을 작성해주셔야 합니다.
* 외부에서 볼 수 없는 함수
* 아주 짧은 함수
* 기능이 명확한 함수
  
docstring에는 함수에 대한 설명과 동시에 함수 인자와 반환값, raises에 대한 설명이 더 필요합니다.  
각 Args, Returns, Raises는 콜론(:)으로 구분을 합니다.  
### Args
```
Args: 
    <인자1 이름>: <설명>
    <인자2 이름> (<인자 타입>): <설명>
```
### Returns
만약 None을 반환하면 쓰실 필요가 없습니다.  
반환 값의 형식과 의미를 적으면 됩니다.  
만약 튜플이나 딕셔너리의 자료형이라면 예제나 혹은 자료 형식을 적어주시면 됩니다.  
### Raises
인터페이스와 관련된 모든 예외 목록을 쓰면 됩니다.  

## class
class와 관련된 내용을 docstring에 쓰고, 만약 class 멤버 변수가 있을시에는 위의 `Args`를 쓰는 방식으로 `Attributes` 섹션을 만들어서 적어주시면 됩니다.  
  
