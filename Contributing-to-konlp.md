이 문서는 `konlp`에 `contributing`을 하는 방법과 지켜야하는 규칙에 대한 문서입니다.  
  
# Code and Issues
`konlp`의 코드와 issues는 [GitHub](https://github.com/konltk/konlp)에서 관리됩니다.  
또한 [KoNLTK Repositories](https://github.com/konltk?tab=repositories)에 다른 프로젝트도 있습니다.  
* konltk/konlp : konlp의 main repository로 Korean Natural Language Toolkit를 관리합니다. 
* konltk/corpora : 현재 진행중으로 앞으로 한국어 말뭉치를 제공할 예정입니다. 
* konltk/kconv_Cython : euc-kr, cp949, utf-8 encoding convertor를 Cython를 이용하여 wrapping하는 방식으로 동적 라이브러리 생성을 진행중입니다. 
* konltk/konltk.github.io : [konltk 홈페이지](https://www.konltk.org)를 관리하는 git repository입니다. 

# Development priotities
  
# Git and our Branching model
## Git
저희의 `version control system`으로서 [Git](https://git-scm.com/)을 사용합니다.  
  
## 오픈소스에 contribution 하기
현재 `KoNLTK`는 특정 환경에서 진행되고 있습니다.  
* OS: `Ubuntu 16.04`
* Python Version: `3.5`
  
contribution하는 방법에 대해서는 [konlp 코드 기여하기](https://github.com/konltk/konlp/wiki/KoNLP%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EC%97%90-%EC%BD%94%EB%93%9C-%EC%B6%94%EA%B0%80%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95)에 기술되어 있습니다.    

## Setting up a Development Environment
메인 repository인 [konltk/konlp](https://github.com/konltk/konlp)를 local 개발 환경에 셋팅하는 법:  
* [konltk/konlp](https://github.com/konltk/konlp)를 자신의 계정으로 `Fork`합니다.
* `Fork`한 repository를 `Clone`합니다. `git clone https://github.com/<your-github-username>/konlp`
* `cd konlp`를 하면 코드의 기초인 root 폴더로 이동합니다.
* ~~install the dependencies `pip install -r requirement.txt`~~
* Create a remote link from your local repository to the upstream `konltk/konlp` on GitHub (`git remote add upstream https://github.com/konltk/konlp.git`) -- you will need to use this `upstream` link when updating your local repository with all the latest contributions.
  
## Tips
* [커밋 메시지](https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message)
* 절대 `git add .`사용하지 말아주세요. (`git add *` 도 마찬가지로 사용하지 말아주세요.)
* `git commit -a` 사용도 최대한 피해주세요.

# Code Guidelines
* code 규칙은 [PEP8](https://www.python.org/dev/peps/pep-0008/)을 기준으로 사용합니다.
* 새 기능에 대해서 test file를 `tests`에 추가해주세요.
* `python 3.x`버전에서 사용 가능해야합니다.
* PEP8의 번역본은 [PEP8 번역본](https://github.com/konltk/konlp/wiki/PEP-8-:-Style-Guide-for-Python-Code)에서 볼 수 있습니다.
* `konlp`에 커밋을 하실 때 [konlp Code Guide Line](https://github.com/konltk/konlp/wiki/NLPK-Code-Guide-Line)을 꼭 지켜주셔야합니다.
* 코드를 `push`하기전에 `pylint`를 사용하여서 확인합니다. [pylint 사용법](https://github.com/konltk/konlp/wiki/Pylint-usage)을 참고해주세요.

# Tests
추가해주시는 모든 기능에 대해서 `test`를 추가해주셔야합니다.  
그 위치는 `konlp/test`에 추가해주시면 됩니다.
