> 🗣메모리 누수 검사로 valgrind가 많이 쓰임. but 맥 최신 버전에는 안 돌아감.   
> 그래서 클라우드 컴터로 우분투를 돌려서 사용하려고 함. aws는 지금 막혔고 과금이 부담 되어서 **MS Azure**로 결정
 
***

### 대학교 계정으로 Azure for Student 계정 만들기
https://vl0011.tistory.com/2

### Azure cli 설치
https://docs.microsoft.com/ko-kr/cli/azure/install-azure-cli-macos?view=azure-cli-latest

### Azure cli 설치 및 세팅 Valgrind 설치
https://ke-fan.me/posts/40077/

#### 리전 선택시 국가별 명령어
https://github.com/Azure/azure-cli/issues/1520

## 클러스터 맥에서 설치하기
~~~
rm -rf $HOME/.brew && git clone --depth=1 https://github.com/Homebrew/brew $HOME/.brew && echo 'export PATH=$HOME/.brew/bin:$PATH' >> $HOME/.zshrc && source $HOME/.zshrc && brew update
~~~

~~~
~xcode ~~ --install
~~~

~~~
brew install --HEAD https://raw.githubusercontent.com/sowson/valgrind/master/valgrind.rb
~~~

#### 참고
https://42born2code.slack.com/archives/CU6MTFBNH/p1586401272170000