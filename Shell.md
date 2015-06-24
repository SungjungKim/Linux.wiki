### 시작
 리눅스에는 매우 다양한 여러 종류의 쉘이 존재하는데, 여기서는 bash(bourne again shell)을 사용하겠다. 이유는 가장 널리 사용되고 배우기 쉽기 때문이다. 쉘 프로그래밍을 하기 위해서는 nedit, kedit, emasc, vi 등의 문자 편집기가 필요하다. 마음에 드는 아무 편집기나 사용하도록 하자. 쉘 프로그램의 첫번째 라인은 아래와 같은 라인을 포함해야 한다.

     #!/bin/sh

 #! 은 쉘에게 이 프로그램을 실행하기 위해서 #! 다음에 오는 아규먼트를 실행프로그램으로 사용한다는 것을 알려주기 위해서 사용된다. 위의 경우에는 /bin/sh 를 사용하라고 되어 있다. 일단 위의 형식으로 프로그램을 만들고 이를 저장하였다면, 이를 실행가능한 파일로 만들어줘야 한다. 리눅스(Unix 포함)은 윈도우와 달리 파일의 확장자명(.exe, .com 등)으로 실행파일 유무를 결정하지 않으며, 파일 권한 설정의 변경을 통하여 실행파일로 결정한다. 실행파일로 만들기 위해서는 아래와 같이 하면 된다.

     chmod +x filename

 위와 같이 하고나서 ./filename 명령을 내리면 작성한 쉘 프로그램이 실행된다.


### 주석
 주석은 “#”을 이용하며 “#”에서부터 라인의 마지막까지 주석으로 처리된다. 주석 부분은 쉘이 실행될 때 무시된다.

     #! /bin/sh
     # 만든이 : Sungjung Kim
     # 하는일 : hello world를 출력한다.

     echo “hello world”     # 문자열을 출력한다.


### 변수
 변수는 모든 프로그래밍 언어의 가장 기본이 되는 요소이다. “변수”라고 부르고 있지만, 어떤 데이터를 저장하기 위한 “임시공간”이라고 말하는게 더욱 정확한 표현일듯 싶다. 인간 두뇌로 말하자면, 대뇌피질의 한구역 쯤 된다. 쉘에서 변수의 데이터 타입은 string(문자열) 만을 가지며, C언어와 같은 변수 선언을 필요로 하지 않는다. 이는 perl, python, php 역시 마찬가지이다. 변수에 값을 넣기 위해서는 다음과 같이 한다.

     varname = value

 변수의 사용을 위해서는 변수명 앞에 $를 붙여주면 된다. 변수에 데이터를 저장하기 위해서는 대입연산자 “=“를 사용한다. 대입연산자와 피연산자/연산자 사이에는 공백이 존재하면 안된다.

     #! /bin/sh
     # 변수에 값을 할당한다.
     a = “hello world"
     # 이제 a라는 변수에 등록된 값을 화면에 출력한다.
     echo “a is : $a"

 위의 내용으로 파일을 만든 다음 저장하고, 실행파일로 만들어서 실행하면 다음과 같은 결과물이 화면에 출력될 것이다.

     [SungjungKim@localhost /home]# ./test.sh
     A is : hello world

 아래와 같이 프로그램을 만들어 보자

     num = 2
          echo “this is the $numnd"

 우리가 원하는 값은 “this is 2nd”이다. 그러나 우리가 원하는 값 대신 “this is the “라는 문자열이 출력된다. 왜냐하면 쉘은 “numnd”를 하나의 변수명으로 생각하고 있기 때문이다. 이 경우에는 아래와 같이 코딩하면 된다.

     num = 2
          echo “this is the ${num}nd"

 위의 프로그램을 실행시키면 우리가 원하는 값인 “this is the 2nd”라는 출력물을 얻게 된다.


### 대화모드
 쉘 스크립트를 제작하는데 있어서 위에서와 같이 파일로 저장한 다음, 이 파일에 실행권한을 줘서 실행하는 방법도 있지만, 간단하게 작업을 수행해야 할 경우 파일을 만들지 않고, 쉘 상에서 직접 실행시키는 방법도 있다.

     [root@localhost /root]# test=“hello world"
     [root@localhost /root]# echo $test
          hello wrold

 아래는 좀 더 복잡한 예제이다.

     [root@localhost /root]# if [ “$SHELL” = “/bin/bash” ]
          > then
          > echo “your login shell is the bash (bourne again shell)"
          > else
          > echo “your login shell is not bash but $SHELL"
          > fi
          your login shell is the bash (bourne again shell)


### 유닉스 명령어들
 쉘 스크립트는 유닉스 명령어들의 집합이므로, 유닉스 명령어에 대해서 어느 정도의 숙지가 필요하다. 이러한 명령어들은 주로 파일과 문자열을 편집하기 위해서 쓰여진다. 이러한 명령어들 중 자주 쓰이는 명령어들을 정리했다.

     echo “some text”          # some text 를 화면에 출력한다.
     wc -l file               # 파일의 라인 수
     cp sourcefile destfile          # sourcefile을 destfile로 복사
     mv oldname newname          # 파일 이름을 바꾸거나 파일을 이동
     rm file                    # 파일 지우기
     grep ‘pattern’ file         # 파일에서 pattern의 문자열 찾기
     cub -b colnum file         # 파일에서 문자열을 컬럼 단위로 잘라서 보여줌
     cat file.txt              # file.txt를 표준출력(stdout) 시킴
     file somefile            # somefile의 파일 타입 알아내기
     read var               # 입력값을 변수명 var에 대입
     sort file.txt          # file.txt를 라인 단위로 정렬
     uniq                    # 파일에서 중복되는 문자열을 제거
     tee                    # 표준출력되는 정보를 파일로 쓰기
     basename file          # 디렉토리명을 제외한 파일의 실제이름을 반환
     dirname file          # 파일 이름을 제외한 디렉토리의 이름을 반환
     head file          # 파일의 처음 몇 라인을 출력
     tail file          # 파일의 마지막 몇 라인을 출력
     sed               # 정규 표현에 의한 문자열의 검색 및 치환에 사용


### pipes & redirection
 Pipes( | )는 하나의 프로그램을 실행시켜서 발생된 표준출력 데이터를 다른 프로그램에 표준입력 시키고자 할 때 사용된다. 즉 프로세스간 데이터 통신을 위한 하나의 방법으로 사용된다.

     grep “hello” file.txt | wc -l

 위의 스크립트는 file.txt에서 hello 문자열을 포함한 라인을 찾아서(grep), 몇 개의 라인이 hello를 포함하고 있는지 라인 수를 반환한다.

 redirection은 ‘재지향’이라고 불리워진다. 우리나라 말로 표현하자면 “다시 향하게 한다”이며, 어떤 프로그램의 출력 정보를 다른 곳으로 다시 향하게 할 때 쓰인다. 여기에서 다른곳이란 주로 파일을 뜻한다. 리다이렉션을 위해서는 “>”과 “>>”을 사용한다. “>”을 사용하게 되면 새로운 파일을 만들게 된다. 기존에 같은 이름의 파일이 있었다면, 그 파일은 지워지게 된다. “>>”을 쓰게 되면 기존에 같은 이름의 파일이 있다면 그 파일의 마지막 부분에 덧붙여지게 된다. 같은 이름의 파일이 없다면 물론 새로운 파일을 만들게 된다.

     [root@localhost /root]# cat address.txt | grep “seoul” > seoul_add.txt

 address.txt에는 주소 정보가 담겨 있다. 위의 스크립트는 주소목록 중 주소지가 “seoul”인 정보만을 따로 뽑아서 seoul_add.txt 에 저장하는 일을 수행한다.


### 제어구조
 “if”는 참인지 거짓인지 판단할 때 사용한다. 참이라면 then 부분을 실행하고 그렇지 않다면 else 부분을 실행한다.

     if ……...
     then
          ……...
     else
          ……..
     if

 if 의 가장 유용한 사용처는 “상태”를 테스트(test) 하는데 있다. 즉 문자 비교, 파일이 존재하는지, 파일이 실행 파일인지, 디렉토리인지, 읽을 수 있는지, ... 등에 유용하게 사용할 수 있으며, 이러한 작업의 제어를 위한 특수한 명령어들을 제공한다. 이러한 “test” 조건들은 “[ ]” 사이에 쓰면 된다. “[“과 “]” 사이에는 반드시 공백 문자가 들어가야 된다는 것을 주의하자.

     [ -f “somefile” ]          : somefile 이 파일 인지 검사한다.
     [ -x “/bin/ls” ]          : /bin/ls 가 실행파일 인지 검사한다.
     [ -n “$var” ]          : $var 변수에 어떤 값이 대입도어 있는지를 검사한다.
     [ “$a” = “$b” ]          : $a와 $b가 같은지 검사한다.
     [“$a” = “$b”]          : “[“과 “]” 사이에 공백이 오지 않았으므로 잘못된 문장이다.

 “man test”를 이용해서 어떠한 test operator이 있는지 확인할 수 있다.

     #! /bin/sh
     if [ “$SHELL” = “/bin/sh” ]
     then
          echo “your login shell is the bash (bourne again shell)"
     else
          echo “your login shell is not bash but $SHELL"
     fi

 $SHELL은 환경변수로써 사용자의 로그인 쉘의 일므을 가지고 있다. 위의 스크립트는 $SHELL 의 값을 테스트함으로써 사용자가 어떤 쉘을 사용하고 있는지 알아낼 수 있다.


### 간단하게 표현하기
 C언어를 자주 사용해 본 사람은 아래와 같은 문장에 익숙할 것이다.

     [ -f “/etc/shadow” ] && echo “This computer uses shadow passwords"

 위의 문장에서는 &&을 사용해서 if 문을 간단하게 표현하고 있다. 왼쪽 문장이 참이면 오른쪽을 실행하라는 것으로, /etc/shadow 라는 파일이 존재한다면 쉐도우 패스워드를 사용한다고 유저에게 알려주는 일을 한다. || 를 사용하면 그 반대의 경우이다. 간단한 사용 예를 들어보겠다.

     #! /bin/sh
     mailfolder=/var/spool/mail/james
     [ -r “$mailfolder” ] || { echo “Can not read $mailfolder; exit 1; |
     echo “mailfolder has mail from : "
     grep “^From “ $mailfolder

 위의 프로그램은 james 계정 사용자의 메일 파일을 검사해서 메일 파일을 읽을 수 있으면 에러메시지와 함께 종료하고 그렇지 않으면 grep을 써서 누구에게로부터 메일이 왔는지를 계정 사용자에게 알려주는 일을 한다.

 case는 if elif else 를 좀 더 일반화시킨 제어구조이다. if문을 쓰더라도 여러번의 조건에 대해서 검사할 수 있지만 그럴 경우 if elif 가 어지럽게 중첩되는 결과를 보여줄 것이다. 이럴 때 case를 사용하면 좀 더 가독성과 유지가 용이한 코드를 만들어 낼 수 있다. 즉, if elif를 간단하게 표현할 수 있다. 이해를 쉽게 하기 위해서 특정 파일이 어떠한 포맷의 압축파일인지를 알아내는 스크립트를 만들어 보도록 하자. 파일의 종류를 알기 위해서는 file이란 명령을 쓰면 된다. 아래의 예제를 smartzip이란 파일로 저장하도록 하자.

     #! /bin.sh
     ftype=`file “$1”`
     case “$ftype” in
          “$1: gzip compressed”*)
               echo “gzip 압축”;;
          “$1: Zip archive”*)
               echo “Zip 압축”;;
          *)
               echo “FILE $1 can not be uncompressed with smart zip”;;
     easc

  $1 변수는 프로그램의 첫 번째 아규먼트를 저장하고 있는 변수다. ivmdemo.tar.gz의 압축 포맷을 알고 싶다면, smartzip ivmdemo.tar.gz 이라고 명령을 내리면 된다.

 저 윗장에서 다룬적이 있는 덧셈 스크립트를 case 를 이용하여 사칙연산을 수행하도록 확장시켜 보자. 물론, 아래의 경우 굳이 스크립트를 만들 필요 없이 expr 만을 사용해도 동일한 작업이 가능하지만, 어디까지나 case의 활용법에 대한 이해를 위주로 함이니 효율성, 가용성 기타 등등은 무시하고 넘어가기로 하자.

     #! /bin/sh
     add()
     {
          result=`expo $1 + $2`
          echo “$1 + $2 = $result"
     }
     min()
     {
          result=`expo $1 - $2`
          echo “$1 + $2 = $result"
     }
     div()
     {
          result=`expo $1 / $2`
          echo “$1 / $2 = $result"
     }
     mul()
     {
          result=`expo $1 \* $2`
          echo “$1 * $2 = $result"
     }
     #echo “$1, $2"
     case $1 in
          “-“) min $2 $3 ;;
          “+”) add $2 $3 ;;
          “/“) div $2 $3 ;;
          “*”) mul $2 $3 ;;
     esac

 위의 스크립트는 첫 번째 아규먼트로 연산자를 받아들이고 두 번째, 세번째 아규먼트로 계산하고자 하는 숫자를 입력한다. “add - 1 3” 이런식으로 사용하면 된다. 주의할 점은 곱셈(*) 연산을 사용할 경우 “\”등을 사용해서 “add \* 1 3” 형식으로 써야한다는 점이다. 쉘 상에서 *는 와일드카드 확장을 실행하기 때문이다.

 이번에는 select 제어문에 대해서 알아보자. select는 interactive(대화형) 메뉴 프로그램을 짜는데 매우 간단한 방법을 제공한다. 사용자가 어떤 OS를 가장 선호하는지 메뉴를 보고 그 중 하나를 선택하는 프로그램을 만들어 보도록 하자. 

     #! /bin/sh
     echo “What is your favorite OS?"
     select var in “Linux” “Free BSD” “Windows” “Solaris” “Other"
     do
          break
     done
     echo “You have selected $var"

 위의 스크립트를 실행시키면 아래와 같은 메뉴가 뜨고 사용자의 입력을 요구하는 프롬프트가 대기하게 될 것이다.

     What is  your favorite OS?
          1) Linux
          2) Free BSD
          3) Windows
          4) Solaris

 원하는 운영체제의 번호(1 - 4)를 선택하면 선택된 번호의 문자열이 var 변수에 저장된다. 1을 입력하였다면 var 변수엔 Linux가 저장된다.

 while 은 조건이 만족하는 동안 루프를 반복한다.

     while ….
          do
               ….
          done

 다음은 while를 사용해서 1부터 10까지 출력하는 간단한 프로그램이다.

     #! /bin/sh
     a=0
     while [ $a -lt 10 ]
     do
          a=`expr $a + 1`
          echo $a
     done

 bashshell에서의 for문은 C의 for문과는 사용에 있어서 차이가 난다. shell에 있어서는 in 다음의 값들을 차례대로 변수에 입력하는 일을 한다.

     #! /bin/sh
     for var in A B C
     do
          echo “var is $var"
     done

 for 문을 이용한 스크립트를 만들어 보도록 하자. 아래의 스크립트는 배포판 CD에 해당 rpm이 있는지를 확인하고, 있다면 rpm 패키지의 정보를 보여주는 일을 한다. 아래의 내용을  showrpm으로 저장하도록 하자.

     #! /bin/sh
     for rpmpackage in $*
     do
          if [ -r “$rpmpackage” ]
          then
               echo “========== $rpmpackage =========="
               rpm -qi -p $rpmpackage
          else
               echo “ERROR: cannot read file $rpmpackage"
          fi
     done

 위의 스크립트를 보면 $* 이라는 변수가 보일 것이다. $*는 모든 아규먼트를 저장하는 변수이다.


### Quoting

     #! /bin/sh
     echo $SHELL
     echo “$SHELL"
     echo ‘$SHELL'

  위의 스크립트에서 1번째와 2번째의 경우 자신이 사용하는 쉘을 출력하지만 (아마도 /bin/bash), 3번째의 경우 $SHELL 자체를 출력하는걸 볼 수 있을것이다. ‘를 사용하면 쉘이 사용하는 특수문자(keyword)를 일반화시켜서 사용할 수 있다. 또한 백슬러쉬를 사용해서 와일드카드나 변수 기호와 같은 특수 문자를 일반화시킬 수도 있다.

     echo \$SHELL

 위에서 백슬러쉬를 사용함으로써 $의 특별한 의미를 제거시켜 $SHELL 이란 문자열을 출력하도록 만든다. 예를 들어서 $1,000 를 화면에 출력시키려고 한다고 가정하면 다음과 같이 코딩하면 된다.

     echo \$1000


### 함수
 여러분이 좀 더 복잡한 프로그램을 만들다보면 함수의 필요성을 느끼게 될 것이다. 함수를 사용함으로써, 좀 더 이해하기 쉽고 단순한 프로그램을 만들 수 있으며, 재사용을 용이하도록 만들 수 있다. 함수는 다음과 같이 선언한다.

     functionname()
     {
          body
     }

 shell은 스크립터 언어이고 순차적으로 실행이 되므로 함수를 사용하기 전에 먼저 선언을 해주어야만 한다.

     #! /bin/sh
     help()
     {
          cat << HELP
          xtitle bar — change the name of an xterm, gnome-terminal or de konsole
          Usage: xtitlebar [ -h ] “string_for_titlebar"
          OPTIONS: -h help text
          EXAMPLE: xtitlebar “cvs"
          HELP
          exit 0
     }
     [ -z “$1” ] && help
     [ “$1” = “-h” ] && help

 함수를 이용한 간단한 덧셈 스크립트를 만들어 보자. 2개의 인자를 받아 들이고 이를 더한 후 출력하는 일을 한다.

     #! /bin/sh
     add()
     {
          result=`expo $1 + $2`
          echo “$1 + $2 = $result"
     }
     add $1 $2


### 명령행 인자(argument)
 각 명령행 인자는 $*과 $1, $2, $3, ... 등의 변수를 통해서 가져올 수 있다. 그러나 이러한 명령행 인자들을 단순히 읽어들이는 것만으로는 -h와 같은 명령행 옵션에 대한 내용은 다를 수 없다. 왜냐하면 shell 에서는 -h를 옵션이 아닌 인자로 취급하기 때문이다. 이를 처리하기 위해서는 약간의 기술이 필요하다 . 보통 C에서는 getopt()와 같은 함수를 이용해서 옵션을 처리한다. 아래는 명령행 인자를 분석하는 쉘 프로그램이다. 프로그램의 이름은 cmdparser로 하자.

     #! /bin/sh
     help()
     {
          cat << HELP
          This is a generic command line parse demo.
          Usage Example : cmdparser -l hello -f somefile1 somefile2
          HELP
          exit 0
     }

     while [ -n “$1” ]
     do
          case $1 in
               -h) help; shift1;;
               -f) opt_f=1; shift 1;;
               -l) opt_l=$2; shift 2;;
               --) shift; break;;
               -*) echo “error : no such operation $1. -h for help”; exit 1;;
               *) break;
          esac
     done

     echo “opt_f is $opt_f"
     echo “opt_l is $opt_l"
     echo “first arg is $1"
     echo “2nd arg is $2"

 shift란 새로운 쉘 명령이 나왔는데, 아규먼트를 하나씩 이동시키는 일을 한다. 자세한 내용은 man bash를 참조하기 바란다. 위의 스크립트를 cmdparser -l hello -f -- -somefile1 somefile2 로 실행시켜보면 아래와 같은 결과가 나올 것이다.

     opt_f is 1
     opt_l is hello
     first arg is -somefile1
     2nd arg is somefile2

 위의 프로그램이 어떻게 동작하는지 알아보자. 위의 루프는 아규먼트가 검색될 때까지  계속해서 순환하도록 되어 있으며 case를 이용해서 아규먼트와 대응되는 값을 매칭시킨다. 만약에 매칭된 값을 찾았다면, 해당 명령어나 함수를 실행하고 shift를 이용해서 필요한 만큼 아규먼트를 이동시킨다.


### 일반적인 쉘 프로그램의 구조
 모든 종류의 훌륭한 쉘 스크립트는 도움말을 가지고 있으며, 아규먼트 옵션을 파싱하는 일반적인 루틴을 가지고 있다. 


### 바이너리를 10진수로 바꿔주는 쉘 프로그램
 이 스크립트는 바이너리를 숫자로 바꿔주는 일을 한다. 간단한 산수 계산을 위해서 expr을 사용하도록 한다.

     #! /bin/sh
     help()
     {
          cat << HELP
          b2h -- convert binary to decimal
          USAGE: b2h [-h] binarynum
          OPTIONS: -h help text

          EXAMPLE: b2h 111010
          while return 58
          HELP
          exit 0
     }

     error()
     {
          # print an error and exit
          echo “$1"
          exit 1
     }

     lastchar()
     {
          # return the last character of a string in $rval
          if [ -z “$1” ]
          then
               rval=“"
               return
          fi
          numofchar=`cho -n “$1” | wc -c | sed ’s/ //g’`
          rval=`echo -n “$1” | cut -b $numofchar`
     }

     chop()
     {
          # remove the last character in string and return it in $rval
          if [ -z “$1” ]
          then
               # empty string
               rval = “"
               return
          fi
          # wc puts some space behind the output this is why we need sed:
          numofchar=`echo -n “$1” | wc -c | sed ’s/ //g’`
          if [ “$numofchar” = “1” ]
          then
               # only one char in string
               rval=“"
               return
          fi
          numofcharminus1=`expr $numofchar “-“ 1`
          # now cut all but the last char:
          rval=`echo -n “$1” | cut -b 0 -${numofcharminus1}`
     }
 
     while [ -n “$1” ]
     do
          case $1 in
               -h) help; shift 1;;      # function help is called
               --) shift; break;;     # end of options
               -*) error “error: no such option $1. -h for help”;;
               *) break;;
          esac
     done

     # The main program
     sum=0
     weight=1
     # one arg must be given:
     [ -z “$1” ] && help
     binnum=“$1"
     binnumorig=“$1"

     while [ -n “$binnum” ]; do
     lastchar “$binnum"
     if [ “$rval” = “1” ]
     then
          sum=`expr “$weight” “+” “$sum”`
     fi
     # remove the last position in $binnum
     chop “$binnum"
     binnum=“$rval"
     weight=`expo “$weight” “*” 2`
     done

     echo “binary $binnumorig is decimal $sum"

 위의 프로그램은 2진수를 10진수로 바꾸어주는 프로그램이다. 만약에 위어 스크립트로 주어진 아규먼트가 1101이라면, 2진수를 10진수로 바꾸는 계산법에 의해서 아래와 같은 결과가 나오게 될 것이다.

     1*2^3 + 1*2^2 + 0*2 + 1 = 6


### 디버깅
 디버깅을 위한 가장 간단한 방법은 echo 명령을 이용해서 결과값을 출력해보는 방법이다. 이 방법은 다른 모든 언어에도 공통적으로 적용된다. C는 printf,  Perl은 print 등이 될 것이다. 당신은 echo를 이용해서 변수값을 알아보고, 어느 부분에서 실수를 했는지 알 수 있다. 아마도 대부분의 쉘 프로그래머는 이러한 실수를 찾는데 전체 프로그램을 짜는 시간의 80% 정도를 보낼 것이다. 쉘스크립트의 이점은 이러한 테스트를 위해서 echo문을 사용하는데, 다시 컴파일 할 필요가 없어서 시간을 절약할 수 있다라는 것이다.

 쉘 스크립트를 디버깅모드로 돌리고 싶다면 아래와 같이 하면 된다. 디버깅하고자 하는 쉘스크립트의 이름은 strangescript라고 하자.

     sh -x strangescript

 위와 같이 스크립트를 실행하면, 쉘이 실행되는 동안에 사용된 변수의 모든 값을 화면상에 출력시켜준다.

     sh -n strangescript

 위와 같이 -n 옵션을 이용하면 syntax 오류를 찾아낼 수 있다.

 

## 정리
### 제어문(조건문)
 쉘에서 명령어들을 순차적으로 실행할 때 ‘||’ 연산자와 ‘&&’ 연산자를 이용하여 연산자 바로 뒤에 위치한 명령어가 조건에 따라 실행되도록 만들 수 있다. '||’ 연산자는 앞의 명령어가 실패했을 때만 뒤에 위치한 프로그램이 실행되도록 한다. ‘&&’ 연산자는 반대로 앞의 명령어가 성공적으로 수행되었을 때만 뒤의 프로그램이 실행된다. 다음은 명령어 실행이 실패했을 때 이 내용을 로그로 남기는 작업이다.

     Run Command1 || echo 첫번째 명령 실행 실패 >> log.txt
     Run Command2 || echo 두번째 명령 실행 실패 >> log.txt

 또한 다음은 실패가 예상되는 명령에 대한 보완 실행이다.

     ShellTest5.sh || chmod 755 ShellTest5.sh && ShellTest5.sh

 If-else 구문의 형식은 다음과 같다.

     if [ conditons ]
     then
          실행하고자 하는 문장
     fi

     #########

     if [ conditons ]
     then
          조건만족시 실행하고자 하는 문장
     else
          조건 불만족시 실행하고자 하는 문장
     fi

     ##########

     if [ conditons ]
     then
          조건만족시 실행하고자 하는 문장
     elif [ conditons ]
          두번째 조건 만족시 실행 문장
     else
          조건 불만족시 실행하고자 하는 문장
     fi

 if 조건문에서 사용되는 연산자들에는 다음과 같은 것들이 있다.

문자열체크

     [ stringName ] - 문자열이 널(NULL)인지 체크, Null이 아니면 참
     [ -n stringName ] - 문자열의 사이즈가 0 이상인지 체크, 0 이상이면 참
     [ -z stringName ] - 문자열의 사이즈가 0 인지 체크, 0이면 참
     [ stringNameA = stringNameB ] - A문자열과 B문자열이 같은지 체크, 같으면 참
     [ stringNameA != stringNameB ] - A문자열과 B문자열이 다른지 체크, 다르면 참

숫자 대소 관계 체크

     [ intA -ge 100 ] - 숫자 A가 100보다 크거나 같은지 체크, 100 이상이면 참
     [ intA -gt 100 ] - 숫자 A가 100보다 큰지 체크, 100이 넘으면 참
     [ intA -le 100 ] - 숫자 A가 100보다 작거나 같은지 체크, 100 이하이면 참
     [ intA -lt 100 ] - 숫자 A가 100보자 작은지 체크, 100 미만이면 참

파일 체크

     [ -r filename ] - 해당 파일이 읽기 가능한지 체크
     [ -w filename ] - 해당 파일이 쓰기 가능한지 체크
     [ -x filename ] - 해당 파일이 실행 가능한지 체크
     [ -s filename ] - 해당 파일의 사이즈가 제로 이상인지 체크
     [ -d filename ] - 해당 파일이 디렉토리 파일인지 체크
     [ -f filename ] - 해당 파일이 보통 파일인지 체크
     [ -h filename ] - 해당 파일이 링크 파일인지 체크

 조건문의 결합

     [ 조건문A -a 조건문B ] - 조건문 A와 B가 모두 참인지 체크, -a는 AND
     [ 조건문A -o 조건문B ] - 조건문 A와 B중 참이 하나라도 있는지 체크, -o는 OR

 case문도 제공을 하는데 형식은 다음과 같다.

     case $변수명 in
     문장1)
          첫번째 명령어;;
     문장2)
          두번째 명령어;;
     문장3)
          세번째 명령어;;
     *)
          Default 명령어;;
     esac

 
### 제어문(반복문)
 while문의 형식은 다음과 같다.

     while [ 조건 ]
     do
          명령어 구문
     done


     #!/bin/sh   
     while [ $# -gt 0 ]
          echo "< $1 명령 실행 > "
          $1
          Shift
     done

 위의 예제에서 shift 명령어를 사용하는데. Shift는 인수로 들어온 내용을 하나씩 옮겨가는 기능을 한다. 즉, shift가 한번 실행되면 $1은 $2이 되고 $2는 $3이 된다.
 until 구문과 비교해보라..

     #!/bin/sh
     until [ $# -le 0 ]
     echo "< $1 명령 실행 > "
     $1
     Shift
     done

 for 구문의 형식은 다음과 같다.

     for 변수명 in value1 value2 ...
     do
          반복 실행 문장
     done

 while/until 에서 사용한 예제를 for로 변경하면 다음과 같다.

     #!/bin/sh
     for variable in $*                     # $* : 인수로 들어온 모든 문자열
     do
          echo “< $variable 명령 실행>”
          $variable
     done

 for 키워드 뒤에 변수명(variable)이 오고 in 키워드 뒤에 값들이 나열된다. 이것은 in 뒤에 있는 값이 하나씩 variable에 할당이 되면서 값의 할당이 끝날때까지 do~done를 반복한다.


