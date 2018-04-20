> PEP 8 : Style Guide for Python Code  
> https://www.python.org/dev/peps/pep-0008/ 내용을 정리하여 번역했습니다.   
  
# Code lay-out
## Indentation
들여쓰기는 4개의 공백 문자(space)를 사용합니다.  
파이썬에서는 소괄호, 중괄호, 대괄호를 이용하거나 **hanging indent**를 사용하여 여러 라인에 걸쳐서 코드를 작성할수 있습니다. hanging indent를 사용하는 경우 첫째라인에는 인자가 없어야 하고 연속된 라인 임을 구분하기 위해 들여쓰기 단계가 추가되어야 합니다.
```
Yes:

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
  
```
No: 

# 수직 정렬을 사용하지 않으면 첫 라인에 인자를 작성하지 마세요.
foo = long_function_name(var_one, var_two,
    var_three, var_four)

# 이와 같이 들여쓰기를 하면 함수 내용과 인자들이 구분이 되지 않습니다. 
def long_function_name(
    var_one, var_two, var_three,
    var_four):
    print(var_one)
```

```
Optional:

# Hanging indents의 들여쓰기는 공백문자의 개수를 4개와 다르게 할수도 있습니다.
foo = long_function_name(
  var_one, var_two,
  var_three, var_four)
```
  
만약 if문의 조건절이 여러 라인을 걸쳐서 작성할 정도로 길이가 길다면, if 문자에 하나의 공백을 추가하고 왼괄호를 추가하여 조건절을 여러라인에 걸쳐서 작성하세요. 첫째 라인을 제외한 나머지 라인의 조건절은 들여쓰기가 되어야 합니다.  
이렇게 되면 if 문의 조건절과 내부 코드가 같은 단계의 들여쓰기를 하여 시각적인 충돌이 있습니다. 하지만 이 PEP은 시각적으로 코드들을 구분할 명시적인 내용을 기술하지 않습니다. 
```
# 추가적인 들여쓰기 단계가 없는 경우. 
if (this_is_one_thing and
    that_is_another_thing):
    do_something()

# 아래와 같이 주석을 중간에 추가하면 syntax highlight를 지원하는 에디터가 
# 조건절과 내부 코드를 구별할 수 있습니다. 
if (this_is_one_thing and
    that_is_another_thing):
    # Since both conditions are true, we can frobnicate.
    do_something()

# 연속적인 조건절에 들여쓰기 단계를 추가하는 경우. 
if (this_is_one_thing
        and that_is_another_thing):
    do_something()
```
  
여러 라인로 이루어진 구조에서 닫는 괄호가 아래와 같이 마지막 라인에서 수직정렬 되거나 
```
my_list = [
    1, 2, 3,
    4, 5, 6,
    ]
result = some_function_that_takes_arguments(
    'a', 'b', 'c',
    'd', 'e', 'f',
    )
```
  
마지막 라인의 첫부분에 올수 있습니다.
```
my_list = [
    1, 2, 3,
    4, 5, 6,
]
result = some_function_that_takes_arguments(
    'a', 'b', 'c',
    'd', 'e', 'f',
)
```
  

## Tabs or Spaces?
공백 문자는 들여쓰기 방법으로 추천합니다.  
탭 문자는 이미 탭으로 들여쓰기가 되어있는 상황에서 사용합니다.  
파이썬 2는 공백과 탭 문자의 혼용이 가능했지만 파이썬 3에서는 불가능합니다.  
파이썬 2에서 -t 옵션을 사용하면 두 문자의 혼용에 대해 경고를 출력하고, -tt 옵션을 사용하면 이 경고들을 에러로 변환합니다.  
  
  
## Maximum Line Length 
라인의 최대 길이는 79글자로 제한합니다. 
주석이나 docstring 같은 경우는 길이를 72문자로 제한 합니다. 
  
라인의 길이를 제한하는 좋은 방법은 괄호 문자를 이용하여 하나의 긴 라인을 연속적인 라인로 만드는것입니다. 가능하다면 백슬래시를 사용하는 것보다 우선시 하는것이 좋습니다. 하지만 백슬래시를 사용하는 방법도 적절한 방법입니다. 예를 들어 with문 안에 문장들은 암시적인 줄바꿈이 허용되지 않습니다. 이 같은 경우 백슬래시를 사용할 수 있습니다.  

```
with open('/path/to/some/file/you/want/to/read') as file_1, \
     open('/path/to/some/file/being/written', 'w') as file_2:
    file_2.write(file_1.read())
```
  
또다른 경우는 assert 문 입니다. 이 경우는 적절하게 들여쓰기를 하면 됩니다.  
  
  
## Should a line break before or after a binary operator?
그동안은 이항 연산자의 뒤에 줄바꿈을 하는 것을 추천했습니다. 하지만 이 방법은 2가지 이유로 가독성을 떨어트립니다. 
1. 연산자는 화면의 다른 열에 분산됩니다. 
2. 각 연산자들은 피연산자에서 벗어나 이전줄로 이동합니다.  
아래 예시에서는 우리 눈이 어떤 항목을 더하고 빼는지를 이해할 별도의 작업이 필요함을 보여줍니다. 

```
# No: 연산자들이 피연산자들로 부터 떨어져 있습니다. 
income = (gross_wages +
          taxable_interest +
          (dividends - qualified_dividends) -
          ira_deduction -
          student_loan_interest)
```
  
이러한 가독성 문제를 해결하기 위해, 수학자들이나 게시자들은 상반되는 규칙을 따릅니다. 
```
# Yes: 각 연산자들이 피연산자와 매치됩니다. 
income = (gross_wages
          + taxable_interest
          + (dividends - qualified_dividends)
          - ira_deduction
          - student_loan_interest)
```
  
## Blank Lines
최상위 함수와 클래스 정의는 두 줄을 띄어서 구분합니다.  
클래스안의 메소드들은 한줄을 띄어서 구분합니다.  
관련함수들의 구분을 위해 빈 줄을 추가할 수 있고, 한 줄 짜리 코드들의 모음에서는 생략 할 수 있습니다.
  
## Source File Encoding
파이썬 코드의 인코딩은 항상 UTF-8로 작성되어야 합니다. (파이썬 2에서는 ASCII 입니다.)
ASCII(파이썬 2) 또는 UTF-8(파이썬 3) 을 사용하는 파일은 인코딩 선언이 없어야 합니다. 
표준 라이브러리에서 기본이 아닌 인코딩은 테스트 목적으로 사용하거나 주석 또는 docstring에 비 ASCII 문자가 포함 된 작성자 이름을 언급해야하는 경우에만 사용해야합니다. 그렇지 않으면 \x, \u, \U 또는 \N 이스케이프를 사용하여 비 ASCII 데이터를 문자열 리터럴에 포함시키는 것이 좋습니다.
  
파이썬 3.0 이상에서 표준 라이브러리에 대해 다음 정책이 규정됩니다. (PEP 3131)
파이썬 표준 라이브러리의 모든 식별자는 ASCII 전용 식별자를 사용해야하며 가능한 경우 항상 영어 단어를 사용해야합니다.
또한 문자열 리터럴 및 주석도 ASCII 형식이어야합니다.
유일한 예외는 (a) 비 ASCII 기능을 테스트하는 사례 및 (b) 저자 이름입니다.
이름이 라틴 알파벳 (latin-1, ISO / IEC 8859-1 문자 집합)을 기반으로 하지 않는 저작자는 이 문자 집합에서 변환하여 사용해야 합니다.
전 세계 고객을 가진 오픈소스 프로젝트는 유사한 정책을 따르는 것이 좋습니다. 


## Imports
* import 는 한라인에 하나씩만 하는것이 좋습니다.
```
Yes: 
    import os
    import sys

No:
    import os, sys
```
  
아래와 같은 경우는 상관 없습니다. 
```
from subprocess import Popen, PIPE
```

* import 는 항상 파일의 최상위에 있어야 합니다. 구체적으로는 모듈의 주석이나 docstring, import, 전역 변수나 상수 순서로 작성하는 것이 좋습니다. 
  
import 순서는 다음을 따르는 것이 좋습니다.
1. standard library imports
2. related third party imports
3. local application/library specific imports
  
각 연관된 그룹을 구분하기 위해 빈 라인을 집어넣는것이 좋습니다.

* 절대 경로로 import 하는 것을 추천합니다. 이는 보통 가독성이 좋고 더 나은 에러 메시지를 출력할수 있기 때문입니다. 
```
import mypkg.sibling 
from mypkg import sibling
from mypkg.sibling import example
```

하지만 명시적인 상대 경로 import 도 절대경로의 대안이 될 수 있습니다.  
특히 복잡한 패키지 구조를 다룰 때 절대 경로를 사용하는 것이 더 불필요 할 수 있습니다.
```
from . import sibling
from .sibling import example
```
암시적인 상대경로를 import 하는것은 절대로 사용해서는 안됩니다. 
  
* 클래스를 가진 모듈에서 클래스를 import 할 때는 아래와 같이 작성하면 좋습니다. 
```
from myclass import MyClass
from foo.bar.yourclass import YourClass
```
만약 local name과 충돌한다면 

```
import myclass
import foo.bar.yourclass
```
그리고 "myclass.MyClass", "foo.bar.yourclass.YourClass" 같이 사용하면 됩니다. 
  
* wildcard import(from <module> import *)는 피해야만 합니다. 이는 namespace 에 있는 이름이 명확하지 않으므로 읽는 사람과 자동화 도구를 혼동스럽게 합니다.  

## Module level dunder names
dunder(이름에 밑줄 2개가 양 끝에 붙는 것)는 모듈의 docstring과 import문들 사이에 존재합니다. (future import 제외)  
파이썬은 future import 가 docstring 을 제외한 다른 코드들 보다 먼저 나타나야 한다고 요구합니다. 
```
"""This is the example module.

This module does stuff.
"""

from __future__ import barry_as_FLUFL

__all__ = ['a', 'b', 'c']
__version__ = '0.1'
__author__ = 'Cardinal Biggles'

import os
import sys
```

# String Quotes
파이썬에서 단일 따옴표 스트링과 이중 따옴표 스트링은 같습니다. 이 PEP에서는 이에 대한 추천은 없습니다. 하지만 스트링안에서 따옴표가 나타날 경우, 백슬래시를 사용해 표현하는 것보다 다른 따옴표를 사용하는것이 가독성면에서 좋습니다.  
삼중 따옴표 스트링은 항상 이중 따옴표를 사용하여 PEP 257의 docstring 규칙과 일관되도록 작성합니다. 

# Whitespace in Expressions and Statements
## Pet Peeves
아래와 같은 상황의 추가적인 공백문자는 피해야 합니다.  
* 소괄호, 중괄호, 대괄호 후에 바로 코드를 작성하세요.
```
Yes: spam(ham[1], {eggs: 2})
No:  spam( ham[ 1 ], { eggs: 2 } )
```
* 이어지는 콤마에 이어서 닫는 괄호를 작성하세요.
```
Yes: foo = (0,)
No:  bar = (0, )
```
* 콤마, 세미콜론, 콜론 전에 공백을 넣지 마세요.
```
Yes: if x == 4: print x, y; x, y = y, x
No:  if x == 4 : print x , y ; x , y = y , x
```
* 하지만 슬라이스에서 콜론은 이항 연산자처럼 동작합니다. 이 때는 콜론 양쪽에 동일한 개수의 공백을 넣어 주세요. 예외적으로, 슬라이스의 매개변수를 생략하면 공백이 생략됩니다. 
```
Yes:

ham[1:9], ham[1:9:3], ham[:9:3], ham[1::3], ham[1:9:]
ham[lower:upper], ham[lower:upper:], ham[lower::step]
ham[lower+offset : upper+offset]
ham[: upper_fn(x) : step_fn(x)], ham[:: step_fn(x)]
ham[lower + offset : upper + offset]
No:

ham[lower + offset:upper + offset]
ham[1: 9], ham[1 :9], ham[1:9 :3]
ham[lower : : upper]
ham[ : upper]
``` 
* 함수 호출시, 함수 이름에 바로 이어서 여는 괄호를 작성하세요.
```
Yes: spam(1)
No:  spam (1)
```
* 인덱싱, 슬라이싱을 할 때, 변수 이름에 바로 이어서 여는 괄호를 작성하세요.
```
Yes: dct['key'] = lst[index]
No:  dct ['key'] = lst [index]
```
* 대입 연산자(혹은 다른 연산자) 앞뒤로 한개의 공백을 추가하세요.
```
Yes: 

x = 1
y = 2
long_variable = 3

No:

x             = 1
y             = 2
long_variable = 3
```
## Other Recommendations
* 코드 끝에 공백을 추가하는 것은 피하는 것이 좋습니다. 왜냐하면 공백은 보이지 않기 때문에 혼란을 유발할수 있기 때문입니다. 예를 들어 공백이나 개행이 뒤따르는 백슬래시 문자는 줄계속 문자로 간주되지 않습니다. 
  
* 항상 이항 연산자는 양쪽에 하나의 공백을 둡니다.
```
예: 대입(=), 증가 대입(+=, -=, ...), 비교(==, <, >, !=, <>, <=, >=, in, not in, is, is not), 불린(and, or, not)
```
* 만약 우선순위가 다른 연산자들을 사용한다면, 낮은 우선순위를 가진 연산자들 주변에 공백을 추가하세요. 이것은 개발자의 판단에 맡깁니다. 하지만 절대로 하나 이상의 공백을 추가하지는 마세요. 그리고 이항 연산자 양 옆에 공백을 작성합니다. 
```
Yes:

i = i + 1
submitted += 1
x = x*2 - 1
hypot2 = x*x + y*y
c = (a+b) * (a-b)

No:

i=i+1
submitted +=1
x = x * 2 - 1
hypot2 = x * x + y * y
c = (a + b) * (a - b)
```
* 함수 인자의 기본값을 가리킬 때 사용하는 대입 연산자는 공백을 추가하지 않습니다. 
```
Yes:

def complex(real, imag=0.0):
    return magic(r=real, i=imag)

No:

def complex(real, imag = 0.0):
    return magic(r = real, i = imag)
```
* function annotation 은 콜론에 대한 일반적인 규칙을 사용하고 화살표 양 옆에 공백을 추가합니다. (이는 아래의 function annotation 항목에 자세히 서술되어 있습니다.)
```
Yes:

def munge(input: AnyStr): ...
def munge() -> AnyStr: ...

No:

def munge(input:AnyStr): ...
def munge()->PosInt: ...
```
* 기본값을 가진 argument annotation 의 경우, 대입 연산자 양 옆에 공백을 추가합니다. 
```
Yes:

def munge(sep: AnyStr = None): ...
def munge(input: AnyStr, sep: AnyStr = None, limit=1000): ...

No:

def munge(input: AnyStr=None): ...
def munge(input: AnyStr, limit = 1000): ...
```
* Compound statements (같은 라인에 여러 statement가 있는 경우)는 일반적으로 권장되지 않습니다. 
```
Yes:

if foo == 'blah':
    do_blah_thing()
do_one()
do_two()
do_three()

Rather not:

if foo == 'blah': do_blah_thing()
do_one(); do_two(); do_three()
```
* if, for, while 안의 내부 문장들의 크기가 적다면 같은 라인에 작성해도 괜찮습니다. 하지만 절대로 multi-clause 문 (다중절)에 대해선는 하지 마세요. 그리고 여러 라인을 접는것도 하지 않는것이 좋습니다. 
```
Rather not:

if foo == 'blah': do_blah_thing()
for x in lst: total += x
while t < 10: t = delay()

Definitely not:

if foo == 'blah': do_blah_thing()
else: do_non_blah_thing()

try: something()
finally: cleanup()

do_one(); do_two(); do_three(long, argument,
                             list, like, this)

if foo == 'blah': one(); two(); three()
```

# When to use trailing commas
후행 쉼표는 하나의 요소를 튜플로 만들 때 필수적이라는 점을 제외하고 선택적입니다. 명확성을 위해 괄호로 묶는 것이 좋습니다. 
```
Yes:

FILES = ('setup.cfg',)

OK, but confusing:

FILES = 'setup.cfg',
```
후행 쉼표를 사용하면 버전 관리 시스템을 사용할 때 종종 유용합니다. 왜냐하면 값들이나 인자 혹은 import 하는 아이템들의 리스트가 시간이 지남에 따라 확장될 수 있기 때문입니다. 보통은 각 값을 한 라인에 쓰고, 그 뒤에 쉼표를 추가하는 방식으로 작성합니다. 그리고 닫는 괄호는 다음 라인에 작성합니다. 하지만 닫는 괄호와 같은 줄에 후행 쉼표를 사용하지는 않습니다. 
```
Yes:

FILES = [
    'setup.cfg',
    'tox.ini',
    ]
initialize(FILES,
           error=True,
           )

No:

FILES = ['setup.cfg', 'tox.ini',]
initialize(FILES, error=True,)
```

# Comments
코드와 반대되는 주석은 주석이 없는것 보다 낫습니다. 코드를 변경할 때 항상 주석도 같이 변경해주어야 합니다!  
주석은 완전한 문장으로 작성해야 합니다. 첫번째 단어는 소문자로 시작하는 식별자가 아닌 경우, 항상 대문자로 시작해야 합니다. (식별자의 대소문자를 바꾸지 마세요.)  
블록 주석은 완전한 문장으로 이루어진 하나 이상의 단락으로 구성됩니다.  
여러 문장에서 마지막 문장을 제외하고 마침표 뒤에 두 개의 공백을 추가합니다.  
영어를 사용하지 않는 국가의 개발자들은 여러분의 언어를 사용하지 않는 사람들이 여러분의 코드를 읽지 않으리라는 확신이 120% 있지 않는 한, 영어로 주석을 작성하는 것이 좋습니다.  

## Block Comments
블록 주석은 일반적으로 코드들과 같은 단계의 들여쓰기를 합니다. 각 주석은 #으로 시작하고 하나의 공백을 추가하여 작성합니다. 
블록 주석안의 문단은 여러 라인으로 분할하여 작성합니다. 

## Inline Comments
inline comment 는 아껴서 사용하세요. 이 주석은 코드와 같은 라인에 있는 주석입니다. 이 주석은 코드에서 적어도 두 개의 공백으로 구분해야 합니다. 이는 일반 주석과 마찬가지로 #으로 시작하고 공백 하나는 추가해 작성합니다.  

```
Don't do this:
x = x + 1                 # Increment x

But sometimes, this is useful:
x = x + 1                 # Compensate for border
```

## Documentation Strings
docstring 으로 잘 알려진 이 규칙은 PEP 257에 자세히 기술되어 있습니다. 
* 모든 공개 모듈, 함수, 클래스, 메소드들은 docstring 을 작성하세요. docstring은 비공개 메소드에서는 필요하지 않지만 메소드가 수행하는 작업을 설명하는 주석이 있어야 합니다. 이 주석은 def 라인 뒤에 나타나야 합니다.  
* PEP 257 은 docstring을 작성하는 규칙이 자세히 기술되어 있습니다. 중요한 것은 docstring 을 끝마치는 삼중 따옴표 자체가 하나의 라인으로 되어야 합니다. 
```
"""Return a foobang

Optional plotz says to frobnicate the bizbaz first.
"""
```
* 한 라인의 docstring 의 경우, 같은 줄에 삼중 따옴표를 유지 하세요.

# Naming Conventions
파이썬 라이브러리의 이름 규칙은 다소 혼란스럽기 때문에 완전히 일관성을 유지할 수는 없습니다. 그럼에도 불구하고 현재 권장되는 이름 규칙이 존재합니다. 기존의 라이브러리들은 기존 코드의 일관성을 맞추지만, 새로운 모듈이나 패키지는 이 표준에 맞춰서 작성하는 것이 좋습니다. 

## Overriding Principle

## Descriptive: Naming Styles
일반적으로 아래와 같이 이름 규칙들이 있습니다. 
* b (single lowercase letter)
* B (single uppercase letter)
* lowercase
* lower_case_with_underscore
* UPPERCASE
* UPPER_CASE_WITH_UNDERSCORE
* CapitalizedWords (CapWords, CamelCase 라고도 불립니다.)
약자 같은 경우는 모두 대문자로 하는 것이 좋습니다. HttpServerError 보다는 HTTPServerError이 낫죠.
  
* mixedCase (CapitalizedWords 와 비교해보면 첫글자가 대문자이냐 소문자이냐의 차이입니다.)
* Capitalized_Words_With_Underscores (나쁜 예제이죠.)
  
또한 관련 이름을 함께 그룹화하기 위해 짧은 고유한 접두어를 사용하는 스타일도 있습니다. 이것은 파이썬에서 많이 사용되지는 않지만, 완전성을 위해 언급되어 있습니다.  
- os.stat() 함수는 st_mode, st_size, st_mtime 이름을 가진 변수들의 튜플을 반환합니다.  
- X11 라이브러리는 모든 public 함수들에 대해 접두사 X를 사용합니다.  

파이썬에서는 속성과 메소드 이름의 접두사가 객체이고 함수의 접두사가 모듈 이름이기 때문에 이 스타일은 일반적으로 불필요한 것으로 간주됩니다.  
  
덧붙여서 밑줄(underscore)를 사용하는 특수한 경우가 있습니다. 
* _single_leading_underscore : 내부적으로 사용함을 약하게 가리킵니다. 예를 들어, from M import \* 를 하면 이 경우에 해당하는 경우들은 import 하지 않습니다. 
* single_trailing_underscore_ : 파이썬 키워드와의 충돌을 피하기 위해 관행적으로 사용합니다. 
```
Tkinter.Toplevel(master, class_='ClassName')
``` 
* __double_leading_underscore : 클래스 속성(attribute)의 이름을 지을 때 사용합니다. 이렇게하면 자동적으로 name mangling이 적용됩니다. 예를 들어 class Foobar 안에 __boo 는 자동적으로 _FooBar__boo로 변경 됩니다.

* \_\_double_leading_and_trailing_underscore\_\_ : 사용자가 관리하는 네임스페이스 내에 있는 "마법(magic)" 객체 또는 속성입니다. \_\_init\_\_, \_\_import\_\_, \_\_file\_\_ 등이 그 예입니다. 이러한 이름을 정의해 서 사용하면 안 되며, 이미 문서화되어 있는 항목들만 사용해야 합니다. 

## Prescriptive: Naming Conventions
## Names to Avoid 
l, O, I 같은 한 글자로 이루어진 변수 이름을 작성하지 않습니다. 

## ASCII Compatibility
표준 라이브러리에서 사용되는 식별자는 PEP 3131의 정책대로 ASCII 호환가능해야 합니다. 

## Package and Module Names
모듈을 모두 소문자로 된 짧은 이름이어야 합니다. 가독성을 높이려면 모듈 이름에 밑줄을 사용할 수 있습니다. 파이썬 패키지는 모두 짧은 소문자 이름을 가져야 합니다. 패키지는 밑줄의 사용을 권장하지 않습니다. 
  
C, C++로 작성된 확장 모듈이 상위 레벨의 인터페이스를 제공하는 파이썬 모듈을 가지고 있다면, C,C++ 모듈은 밑줄을 앞에 붙입니다. (e.g. _socket) 

## Class Names
Class 이름은 일반적으로 CapWords 규칙을 사용합니다.  
인터페이스가 문서화되고 호출 가능하도록 사용되는 경우 함수에 대한 이름 규칙을 대신 사용할수도 있습니다. 
내장 이름(builtin)에 대한 별도의 규칙이 있음에 주의하세요. 대부분 내장 이름은 단일 단어(또는 두 단어)이며 예외 이름 및 내장 상수에만 사용되는 CapWords 규칙이 있습니다.  

## Type variable names
PEP 484 에 소개된 Type variable의 이름들은 짧은 단어의 CapWords를 사용합니다.(T, AnyStr, Num)  
같이 변함을 정의하기 위해 사용하는 변수들은 접미사 _co, _contra를 붙이는 것을 추천합니다.

```
from typing import TypeVar

VT_co = TypeVar('VT_co', covariant=True)
KT_contra = TypeVar('KT_contra', contravariant=True)
```

## Exception Names 
예외는 클래스여야 하므로, 클래스 이름 규칙을 적용합니다. 그런데 예외 이름에 접미사 "Error"를 붙이는 것이 좋습니다. 

## Global Variable Names
(이 변수들이 하나의 모듈안에서만 사용되기를 바랍니다.)  
규칙은 함수에 대한 규칙과 거의 같습니다.  

"from M import *" 에서 사용할 모듈들은 \_\_all\_\_ 을 사용하여 전체를 export 하지 않도록 해야 합니다. 혹은 접두사로 밑줄을 사용하세요.

## Function and variable names
함수 이름은 소문자이여야 하며, 가독성을 높이기 위해서 단어들은 밑줄로 구분해야 합니다.  
변수 이름은 함수 이름과 동일한 규칙을 따릅니다.  
mixedCase 는 이미 존재하는 스타일 문맥에 대해서만 사용하세요.  

## Function and method arguments
메소드의 첫번쨰 인자의 이름은 항상 
- instance method 의 경우, self 여야 합니다. 
- class method 의 경우, cls 여야 합니다. 
함수의 인자가 키워드와 충돌될 경우, 인자의 뒤에 밑줄을 붙여서 작성합니다. (동의어를 사용해서 충돌을 피하는 방법이 더 낫습니다.)
  
## Method Names and Instance Variables
함수의 이름 규칙을 사용합니다. 
비공개(non-public) 메소드나 변수에만 밑줄을 앞에 붙여서 작성합니다.  
하위 클래스와의 이름 충돌을 피하려면, 밑줄을 앞에 2개 사용하여 이름 변환 규칙을 호출할 수 있습니다. 


## Constants
상수는 보통 모듈 수준에서 정의되며, 대문자로 작성하고 단어들은 밑줄로 구분합니다.  (e.g. TOTAL, MAX_OVERFLOW)
  

## Designing for Inheritance
클래스 안의 메소드들이나 변수들(속성)들이 public인지 non-public 인지 결정합니다. 애매한 경우에는 non-public을 선택하는 것이 좋습니다. public 속성을 non-public으로 만드는 것보다 반대의 경우가 더 편하기 때문입니다.   
  
... 작성중 ...

## Public and internal interfaces
... 작성중 ... 

# Programming Recommendations
* PyPy, Jython, IronPython, Cython, Psyco 등의 다른 파이썬 구현에 불리하지 않는 방향으로 코드를 작성해야 합니다.  
예를 들어 CPython의 내부 string concatenation (a += b, a = a + b)에 의존하지 마세요. 이 최적화는 CPython에서 취약하고, refcounting을 사용하지 않는 구현체에서는 존재하지 않습니다. 성능에 민감한 경우에는 ''.join() 을 사용하세요. 이 함수는 호출 할 때 선형시간을 보장해줍니다. 

* None 같은 싱글톤을 비교할 때 `==`, `!=` 연산자가 아닌 `is`, `is not` 연산자를 사용하세요.  
또한 실제로 `if x is not None`의 의미로 `if x`를 사용할 때 주의하세요. 예를 들면 기본값이 `None`

## Function Annotations
## Variable Annotations 


