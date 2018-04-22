# konlp structure
```
konlp
    |setup.py            패키지를 설치하기위한 설정 파일(In order to install package setting)
    |konlp               konlp 폴더
        |app             
        |ccg
        |chat            chat-bot
        |chunk           chunker
        |classify        
        |cluster         
        |corpus         
        |draw
        |inference
        |kma             Korean morphological analyzer
        |metrics
        |misc
        |parse           parser
        |sem             
        |sentiment
        |stem            stemming
        |tag             tagger
        |tbl
        |test
        |tokenize        tokenizer
        |translate
```
konlp는 위의 구조처럼 최상위에 `setup.py`와 konlp 폴더를 가집니다.  

## setup.py

`setup.py`는 konlp를 설치하기 위한 설정파일입니다.  

## konlp packages

konlp 폴더 안에는 한국어 자연어 처리 도구들을 구분하기 위한 package 들이 있습니다.  
한국어 형태소 분석기를 가지는 패키지는 `kma`, 파서를 가지는 패키지는 `parser`, `tokenize`, `tag`, `chunk`와 같은 Korean Natural Language Processing을 위한 다양한 package 등으로 구성되어 있습니다.

# The basic structure per package
```
<package>
    | modules
         | sample_module1
            | data
               | config
                   | config_file.txt              
               | data.txt
               | dictionary.txt 
            | lib
               | 32bit.so
               | lib64
                   | 64bit.so
            | src #(optional. if you use another language except for python, You must use this directory to separate)
               | each_source_files 
            | requirements.txt  # each module's dependent python library
            | LICENSE.txt   # each module's Lincense
            | REAMDE.md  # each module's recap
            | some.py
         | sample_module2
            | data
               | config
                   | config_file.txt              
               | data.txt
               | dictionary.txt 
            | lib
               | 32bit.so
               | lib64
                   | 64bit.so
            | src #(optional. if you use another language except for python, You must use this directory to separate)
               | each_source_files 
            | requirements.txt
            | LICENSE.txt
            | REAMDE.md
            | some.py            
    | api.py
    | sample_module1.py
    | sample_module2.py
    ....
````
각 package들의 구조는 위와 같습니다. `api.py`, `modules` directory, sample_module1.py와 같이 사용자들에게 제공할 user interface부분으로 각 package들은 구성되어 있습니다. 그리고 각각 modules의 Dependency를 위해서 data, lib, src의 세개의 폴더로 구성되었습니다.  

## api.py
```
ex) kma/api.py

class KmaI:
    @abstractmethod
    def analyze(self, string):
        raise NotImplementedError()
    
    ...
```
Package directory 안에는 `api.py` 파일이 있습니다. 이 파일에는 각 module에서 user 들에게 기본적으로 제공해야 하는 공통 interface class가 존재합니다. `api.py`가 존재하는 pacakge의 module들은 이 class interface를 상속하여 필수로 구현해야 하는 method들이 존재합니다. 이는 method위에 abstractmethod로 annotation 되어있습니다. 즉, 이 `api.py`와 연관 된 모듈은 `api.py` 파일안의 interface를 상속하셔서 각자의 프로그램을 구현해주셔야 합니다. 그 이외 다양한 interface들도 추가 하실 수 있습니다. 

**하지만** 이 `api.py` 파일안에 구현된 interface 내용과 상관 없는 module은 상속을 하지 않아도 됩니다. 

## sample_module.py

`api.py` 안의 interface를 상속하여 구현한 python file로 이것이 각각 module들이 user에게 제공할 interface 역할을 합니다.

이 파일의 이름은 modules directory 아래에 있는 각각의 module 이름과 같이 동일합니다.  

예를 들어, `kma`에 `klt.py` module를 구현한다고 하면 user들은 아래와 같이 사용합니다. 

```
from konlp.kma import klt

klt.nouns()
```
즉 sample_module.py는 python user들이 사용하는 각 모듈의 기능을 담당합니다.  

- **requirements.txt** : 만약 모듈을 실행 할 때 따로 설치를 해야하는 파이썬 라이브러리가 있으면 `data/klt(module)/config/requirements.txt`파일를 만들어주세요. 이 파일은 한라인에 하나씩 필요한 라이브러리 파일들을 아래 예시와 같이 기술하시면 됩니다. 
 
```
pylint>=1.1.0
numpy>=1.8.0
scipy>=0.13.2
matplotlib>=1.3.1
scikit-learn>=0.14.1
python-crfsuite>=0.8.2
gensim>=0.11.1
pyparsing>=2.0.3
twython>=3.2.0
six>=1.10.0
```

## module's dependency 

각 module들의 dependency 위해서 각 package의 Modules directory 아래에는 세개의 폴더(data, lib, src)이 기본적으로 존재합니다.  
예를 들어, `kma` package 안에서 `klt` 모듈을 구현을 한다고 한다면, 먼저 modules directory 아래에 `klt` directory 아래에 `data`, `src`, `lib`의 directory에 각 module dependencies가 있는 파일을 위치시킵니다. 

`klt` 모듈을 예를 들어 설명을 한다면 

```
 | kma # package name 
    | modules
         | klt  # module name
            | data
               | config
                   | config_file.txt              
               | data.txt
               | dictionary.txt 
            | lib
               | 32bit.so
               | lib64
                   | 64bit.so
            | src #(optional. if you use another language except for python, You must use this directory to separate)
               | each_source_files 
            | requirements.txt
            | LICENSE.txt
            | REAMDE.md
            | some.py
    | api.py
    | klt.py  # interface to communicate with user 
..
```

### data

`data` 폴더는 각 module의 데이터(configuration file, data) 혹은 기타 필요한 자원들을 저장하는 폴더입니다. 각 모듈별 환경 설정 파일이 있다면 ` config` directory를 만들고 data와 구분합니다. 

'klt' module를 예를 들어 설명하자면, 아래와 같습니다. 

```
| kma # package name 
    | modules
         | klt  # module name
            | data
               | config
                   | config_file.txt              
               | data.txt
               | dictionary.txt 
```

### lib

각 모듈의 동적 라이브러리 파일들을 저장하는 폴더입니다. 

아래의 예제는 전적으로 GCC를 이용한 shared object만 이용할 시 아래와 같은 구조로 사용하시면 됩니다. 

'klt' module을 예를 든 구조는 다음과 같습니다. 

```
| kma # package name 
    | modules
         | klt  # module name
            | data
            | lib
               | 32bit.so
               | lib64
                   | 64bit.so
```

만약 다양한 언어들로 구성된 dynamic library를 이용한다면 언어별로 구분을 아래와 같이 해주시면 됩니다. 

```
| kma # package name 
    | modules
         | klt  # module name
            | data
            | lib
               | c # in the case of using GCC 
                 | 32bit.so
                 | lib64 # If you use 64 bit, make `lib64` directory
                    | 64bit.so
               | java
               .....
``` 
즉, 위처럼 만약 C언어로 구성된 shared library 파일을 저장해야 한다면 `lib/module` 폴더 안에 하위 폴더로 `C`폴더를 만들어 그 안에 저장해주세요. JAVA로 만든 jar 파일이면 `lib/java` 안에다 저장해주시면 됩니다. 


### src

module 구현에 있어서 module과 dependency가 강한 외부 언어 소스코드들을 저장하는 곳입니다.

```
 | kma # package name 
    | modules
         | klt  # module name
            | data
            | lib
            | src #(optional. if you use another language except for python, You must use this directory to separate)
               | each_source_files 
```

만약 각 module에 dependent python file을 만들었다면 위와 같이 `src` directory 아래에 각 module의 이름의 directory를 만들어 관리합니다. 또한 만약 타 언어와 dependency가 있을 시 아래과 같은 구조로 분할합니다. 

- **권장 사항:** 외부 언어에 dependency가 있을 dynamic library 생성하길 권장합니다. 

```
 | kma # package name 
    | modules
         | klt  # module name
            | data
            | lib
            | src #(optional. if you use another language except for python, You must use this directory to separate)
              | c # for C/C++ languages directory
                | klt-function.h
                | klt-function.c
           | klt-function.py  # for each dependency
           | klt-naming.py
```

