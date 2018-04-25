# KoNLP프로젝트에 코드 추가하는 방법

## Fork
### 프로젝트 복사
우선 [konlp](https://github.com/konltk/konlp)프로젝트를 fork를 해서 자신의 계정으로 복사 해야합니다.  
![konlp 프로젝트 fork](http://drive.google.com/uc?export=view&id=1_GZ5BBwQ-Ek4N3Um0baZFZNC3GzSIvId)  
[konlp](https://github.com/konltk/konlp)프로젝트에 접속을 한 뒤, 우측 위의 `Fork`버튼을 눌러 자신의 계정으로 복사를 합니다.  
  
### 프로젝트 복사 확인
[konlp](https://github.com/konltk/konlp)프로젝트를 `Fork`하면 자신의 계정(https://github.com/<your-name>/konlp)에 프로젝트가 복사된 것을 확인 할 수 있습니다.  
![복사된 프로젝트](http://drive.google.com/uc?export=view&id=1lRkGWipkJs-HT-HptG7Dz9kZkFynCENV)  

## 코드 수정
### local에 clone하기
복사된 프로젝트(https://github.com/<your-name>/konlp)에서 `Clone or download`을 이용하여 `clone`하거나 자신의 개발환경에서 명령어 `git clone https://github.com/<your-name>/konlp`를 통해서 `clone`을 할 수 있습니다.  
![명령어로 clone하기](http://drive.google.com/uc?export=view&id=1AXQUsO_EnZrBljxqpmBHKySFV2pKv4f6)  
  
### `Branch` 이동
코드 수정은 `Branch`를 따로 만들어서 작업하시면 됩니다.  
branch이름은 자신이 기능 혹은 모듈이름이 잘 명시되도록 정합니다.  
> cd konlp  
> git branch  
> git checkout -b kma-klt  
> git branch  

![branch 이동](http://drive.google.com/uc?export=view&id=1gTrRQOvzel3MqU1dErWoRASyJ_mOvA8b)  
  
### Push
수정을 한 코드(commited code)를 push를 할 때, 새로 만든 `Branch`라면 `--set-upstream`명령어를 통해서 등록을 해야합니다.  
> git push --set-upstream origin kma/klt  
  
![push 명령어](http://drive.google.com/uc?export=view&id=1RdbE1Sk5SpELSHu6oZpcaJ24ajd3nZ4G)  
## Pull Request
복사된 프로젝트(https://github.com/<your-name>/konlp)에 들어가면 바뀐 내용을 `pull request` 할 수 있게 버튼이 활성화가 됩니다.  
![pull request](http://drive.google.com/uc?export=view&id=1LQN5r7_IhswJWATyY1gsUR-VF4tFCbbd)  
`Compare & pull request`버튼을 눌러 `pull request`를 진행합니다.  
  
추가 내용, 바뀐 내용 등 request의 대한 설명을 쓰고 `pull request`를 진행합니다.  
![pull request](http://drive.google.com/uc?export=view&id=1-zFQwnZHIMzmLJ8Y2sFZmUCVleUzMTi2)