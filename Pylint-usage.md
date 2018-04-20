
> 이 문서는 [https://www.youtube.com/watch?v=fFY5103p5-c](https://www.youtube.com/watch?v=fFY5103p5-c) 의 내용을 기반으로 작성되었습니다. 

# What is Pylint?
`Pylint` 는 파이썬 언어를 위한 코드 품질 체크 프로그램 입니다.   
품질 체크를 위해 PEP 8 규정을 따르며, PEP 8 의 세부적인 내용은 [PEP 8 : Style Guide for Python Code](https://github.com/konltk/konltk/wiki/PEP-8-:-Style-Guide-for-Python-Code) 정리되어 있습니다. (PEP 8 문서를 번역한 문서입니다.)  

# install 
```
$ pip install pylint
```
위처럼 명령어를 입력해서 설치하시면 됩니다. 

# start pylint
```
ex) sample.py
#
# Pylint Tutorial 
#

class car:
    def __init__(self, color):
        self.color = color

my_car = car('blue')

def    crash(car1, car2) :
    car1.color = 'burnt'

crash(car('red'), my_car)

```
위와 같은 sample.py 가 있습니다. 이는 PEP 8 규정을 어긴 코드라 할 수 있습니다.  
이제 이 코드를 pylint를 이용하여 품질 검사를 해봅시다. 

```
$ pylint sample.py
No config file found, using default configuration
************* Module sample
C:  2, 0: Trailing whitespace (trailing-whitespace)
C: 11, 0: No space allowed before :
def    crash(car1, car2) :
                         ^ (bad-whitespace)
C: 15, 0: Trailing newlines (trailing-newlines)
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Class name "car" doesn't conform to PascalCase naming style (invalid-name)
C:  5, 0: Missing class docstring (missing-docstring)
C:  5, 0: Old-style class defined. (old-style-class)
R:  5, 0: Too few public methods (0/2) (too-few-public-methods)
C:  9, 0: Constant name "my_car" doesn't conform to UPPER_CASE naming style (invalid-name)
C: 11, 0: Missing function docstring (missing-docstring)
W: 11,19: Unused argument 'car2' (unused-argument)

--------------------------------------------------------------------
Your code has been rated at -5.71/10 (previous run: -5.71/10, +0.00)
```
위와 같이 실행하면, pylint가 sample.py 코드를 검사해서 문제 있는 부분들을 출력한 것을 볼 수 있습니다.  
결과 종류는 다음과 같이 분류됩니다. 

* (C) convention, for programming standard violation
* (R) refactor, for bad code smell
* (W) warning, for python specific problems
* (E) error, for much probably bugs in the code
* (F) fatal, if an error occurred which prevented pylint from doing further processing.

그럼 결과를 순서대로 분석해보겠습니다.  

```
code:
# Pylint Tutorial_

error:
C:  2, 0: Trailing whitespace (trailing-whitespace)
```
2행. [trailing-whitespace](https://github.com/konltk/konltk/wiki/PEP-8-:-Style-Guide-for-Python-Code#other-recommendations) 문제입니다.  
코드를 보면 주석 끝에 공백이 추가되어 있습니다. (공백을 가시적으로 표현하기 위해 밑줄로 표현했습니다.)
주석이어도 코드 끝 부분에는 공백을 추가하지 말아야 합니다. 

```
code:
def    crash(car1, car2) :

error:
C: 11, 0: No space allowed before :
def    crash(car1, car2) :
                         ^ (bad-whitespace)
```
11행. [bad-whitespace](https://github.com/konltk/konltk/wiki/PEP-8-:-Style-Guide-for-Python-Code#pet-peeves) 문제입니다.  
코드를 보면 함수 정의에서 콜론 앞에 공백이 추가되어 있습니다. PEP 8은 콤마, 세미콜론, 콜론 전에 공백을 넣지 않도록 규정해두었습니다.




```
code:


error:
C: 15, 0: Trailing newlines (trailing-newlines)
```
15행. trailing-newlines 문제입니다. 
파일 끝에 개행 문자는 하나여야 합니다. 



```
code:
1   #
5   class car:
11  def    crash(car1, car2) :

error:
C:  1, 0: Missing module docstring (missing-docstring)
C:  5, 0: Missing class docstring (missing-docstring)
C: 11, 0: Missing function docstring (missing-docstring)
```
1, 5, 11행. [missing-docstring](https://github.com/konltk/konltk/wiki/PEP-8-:-Style-Guide-for-Python-Code#documentation-strings) 문제입니다.  
docstring은 PEP 257에 규정되어 있습니다. docstring은 모듈이나 클래스, 메소드등에 정의되어야 합니다. 
> konltk 에서 이는 반드시 정의되어야 합니다!
> 이 docstring 을 바탕으로 문서화 작업이 이루어집니다.

```
code:
class car:

error:
C:  5, 0: Class name "car" doesn't conform to PascalCase naming style (invalid-name)
```
5행. [invalid-name](https://github.com/konltk/konltk/wiki/PEP-8-:-Style-Guide-for-Python-Code#class-names) 문제입니다.  
클래스의 이름은 CapWords (CamelCase) 방식으로 구성되어야 합니다. 







