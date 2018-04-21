# konlp structure
```
konlp
    |setup.py            패키지를 설치하기위한 설정 파일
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
한국어 형태소 분석기를 가지는 패키지는 `kma`, 파서를 가지는 패키지는 `parser`등으로 구성되어 있습니다.

# package structure 
```
<package>
    | data
        | sample_module1
            | config
                | requirements.txt
                | config_file.txt
            | data 
                | data.txt
        | sample_module2
            | config
                | requirements.txt
                | config_file.txt
            | data 
                | data.txt
    | lib
        | sample_module1
            | 32bit.so
            | lib64
                | 64bit.so
        | sample_module2
            | 32bit.so
            | lib64
                | 64bit.so  
    | src
        | sample_module1
            | each_source_files
        | sample_module2
            | each_source_files 
    | api.py
    | sample_module1.py
    | sample_module2.py
    ....
````
각 package들의 구조는 위와 같습니다. `api.py`, `module.py`으로 Python file들로 구성되었습니다. 
그리고 각 모듈들의 Dependency를 위해서 각 Package들은 data, lib 그리고 src의 세개의 폴더로 구성되었습니다.  

## api.py
```
ex) kma/api.py

class KmaI:
    @abstractmethod
    def analyze(self, string):
        raise NotImplementedError()
    
    ...
```
Package directory 안에는 `api.py` 파일을 가지고 있는 Package들이 있습니다. 이 파일에는 각 module에서 기본적으로 제공을 해줘야 하는  interface class가 존재합니다. 그 class interface를 상속하면 필수로 구현해야 하는 method들이 존재합니다. 이는 method위에 abstractmethod로 annotation 되어있습니다. 이 `api.py` 파일안의 interface를 상속하셔서 각자의 프로그램을 구현해주셔야 합니다. 

## module's dependency
각 module들의 dependency위해서 각 package에는 세개의 폴더(data, lib, src)들이 존재합니다.  
각자의 모듈들을 구분하기 위해서 이와 같은 폴더로 구성합니다. 예를 들어, `kma` package 안에는 `klt` 모듈이 존재합니다. 
이 폴더안에는 `data`, `src`, `lib`, `requirements.txt`, `module.py` 들이 존재해야 합니다.  

### data
`data` 폴더는 사전이나 모델 파일, 혹은 기타 필요한 자원들을 저장하는 폴더입니다. 이 폴더안에 파일들이 존재할 경우 `setup.py` 안에 있는 `data_files` 리스트에 내용을 추가해주시면 됩니다. 

### src
module 구현에 있어서 module과 dependency가 강한 타 언어 소스코드들을 저장하는 곳입니다.  
순수 파이썬 코드들은 `konlp/<package>/<module>/` 에 저장해 주세요. 

### lib
외부 라이브러리 파일들을 저장하는 폴더입니다. 만약 C언어로 구성된 shared library 파일을 저장해야 한다면 `lib` 폴더 안에 하위 폴더로 `C`폴더를 만들어 그 안에 저장해주세요. JAVA로 만든 jar 파일이면 `lib/java` 안에다 저장해주시면 됩니다. 마찬가지로 이 폴더안에 파일들이 존재하면 `setup.py`파일의 `package_data`내용을 추가해주시면 됩니다.  
권장사항으로 각 외부 라이브러리 파일들의 아키텍쳐 구분이 가능하다면 구분해서 파일을 올려주세요. 

### requirements.txt
만약 모듈을 실행 할 때 따로 설치를 해야하는 파이썬 라이브러리가 있으면 `requirements.txt`파일을 만들어주세요. 이 파일은 한라인에 하나씩 필요한 라이브러리 파일들을 기술하시면 됩니다. 

### module.py
`api.py` 안의 interface를 상속하여 구현한 파일입니다. 이름은 자유롭게 작성하시면 됩니다. konltk를 import 할 때, 이 파일을 이용하여 모듈의 기능을 사용할 수 있습니다. 따라서 이 파일은 모듈을 대표하는 인터페이스 역할을 하게 됩니다. 
