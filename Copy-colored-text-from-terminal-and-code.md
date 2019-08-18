# 맥에서 터미널/코드 색상 복사하는 꿀팁

간단한 결과부터 먼저 보여드리자면 다음과 같다.

1. Terminal.app 에서 복사하고
![terminal screen capture](https://user-images.githubusercontent.com/69878/63225605-8fd4e100-c20c-11e9-8d21-f8c4016fd977.png)

2. 키노트 등 어디든 색이 입혀진 코드가 필요한데서 붙여넣는다
<img width="1549" alt="keynote screen capture" src="https://user-images.githubusercontent.com/69878/63225613-a1b68400-c20c-11e9-9037-f464157dd1be.png">

iTerm 등이 아닌 맥의 내장 Terminal.app 을 사용해야 한다는 점에 유의하자.
Xcode에서도 동일하게 색상을 함께 복사할 수 있다. (다만 이 경우 배경색 지우는게 상대적으로 더 귀찮다)

캡처에서는 출력을 복사한 것이지만, 일단 터미널에서 코드 색상을 찍고 나면 코드 하이라이트 복사도 동일하다.
터미널에서 코드 색상을 얻는건 짧은 코드일 경우 `syn on`을 켠 vim을 쓰는걸로 충분하다.
다만 긴 코드일 경우 문제가 되는데, 이 경우 bat 등 색상을 입혀주는 도구를 사용하자.

bat을 쓰는 방법과 함께 복사되어 나오는 바람에 다소 귀찮은 배경색 없애는 방법을 아래에 달아 두었다.

# bat

[bat](https://github.com/sharkdp/bat) 은 Rust로 만들어진 cat의 대체품이다. 나는 cargo로 설치해 쓰고 있는데, 지금 프로젝트 README를 보니 여러 환경에서 잘 패키징되어 있어 익숙한 방법으로 설치해 쓰면 되겠다.

```shell
$ bat <filename>
```

![bat usage capture](https://user-images.githubusercontent.com/69878/63225716-3c639280-c20e-11e9-8947-5fd986a11672.png)

bat에는 많은 기능이 있지만, 지금 필요한 기능은 위와 같이 코드에 적당히 색상을 입혀주는 것이다.
다만 아무 옵션도 주지 않고 쓰면 pager가 자동으로 활성화 되어 vim과 마찬가지로 한번에 한 페이지 밖에 캡처할 수 없게 된다.
다음과 같이 `--pager=never` 옵션을 주면 파일 끝까지 색을 입힌 코드를 얻을 수 있다.

```shell
$ bat --pager=never <filename>
```

# Terminal.app 준비하기

코드에 쉽게 색상을 입혀주는건 반갑지만 대부분의 경우 따라오는 배경색은 흉물이기 마련이다.

다음 이미지와 같이 1버튼으로 새 테마를 추가하고 2에서 배경색을 투명으로 변경한다.

![terminal preference](https://user-images.githubusercontent.com/69878/63225844-09ba9980-c210-11e9-81c4-faf4f4390bee.png)

사용할 배경이 밝은 색이면 흰색 테마를 복사해서, 사용할 배경이 어두운 색이면 검은 테마를 복사해서 바꾸면 적당한 기본색상이 지정될 것이다.

터미널이 투명인 바람에 다소 보기 힘들 수 있으나 잠깐 vim이나 bat을 쓰는 정도일테니 괜찮을 것이다.
정 불편하면 기본 테마 쓰고 배경색을 지워도 되니 상황에 따라 적당히 하자.

터미널 기본 속성을 바꾸면 귀찮을 수 있으니 다음과 같이 임시로 새 윈도우만 새 테마로 열어서 작업하는걸 추천드린다.

![mac terminal new](https://user-images.githubusercontent.com/69878/63225806-7b461800-c20f-11e9-8567-08b1b5c63a43.png)