# 파이썬 패키지 만들기

파이썬에서 의존성 관리하는 법에 대해 이야기하면 언제나 `requirements.txt`와 `setuptools`에 관한 이야기가 나온다.
조금 더 관심이 있다면 흔히 애플리케이션을 만들 때는 requirements.txt를 쓰고 라이브러리를 만들 때는 setuptools를 쓴다는 말도 들었을 것이다.
다양한 환경에서 동작해야 하는 라이브러리와 특정 환경에서 잘 돌기를 바라는 애플리케이션의 요구사항이 다르기 때문에 나오는 이야기이다.

여기서는 조금 다른 관점으로 나누어 볼 것인데, requirements.txt는 코드를 복제할 때 쓰는 방식이고, setuptools는 파이썬 패키지를 배포할 때 쓰는 방식이다.

## requirements.txt만 만들지 말자

requirements.txt를 사용하려면 반드시 코드를 복제해 와야 한다. 의존성을 설치하고 코드를 실행하는 것은 모두 사용자의 몫이다. 내 프로젝트를 사용하는 고객이 내 프로젝트의 코드를 정말로 소스코드로서 받아야 하는지를 생각해 보자. 대부분의 경우 아마 아닐 것이다.

예: 파이썬은 소스코드가 곧 바이너리이므로 다소 둔감해지는 경향이 있지만, 리눅스에서 소프트웨어를 사용하려고 찾아보았더니 aptitude로 설치하는 대신 소스코드를 받아서 빌드하라고 한다고 생각해보자. 사용하고 싶지 않을 것이다. 파이썬 코드 역시 패키징을 해둔다면 소스를 클론하고 requirements.txt를 설치하는 대신 공개된 pypi든 사내에서 굴리는 pypi든 패키지만 업로드해 사용할 수도 있다.

패키징 없이 requirements.txt와 파이썬 파일 몇 개를 관리할 경우 다음과 같은 몇 가지 단점이 있다는 점도 기억해 두자.
- 필요할 때 패키지로 전환하는게 어려워진다. 파이썬2와 3이 다르지만, 패키지이냐 아니냐는 import 경로에 영향을 끼친다. 패키징이 필요해진 순간에도 지옥같은 import를 풀지 못하면 패키징할 수 없게 될지도 모른다.
  - requirements.txt는 setuptools와 바로 호환되지 않고, 이런 차이는 작업자들이 새로 패키징하는 것을 꺼리게 만든다.
  - 반면 패키지는 언제나 requirements.txt로 설치할 수 있으므로 역은 아무 문제가 없다.
- 패키지로 만드는 편이 테스트 코드와 본 코드를 분리하기 더 쉬워지는 효과가 있어서 결국은 개발을 위해서도 패키징하는 편이 더 낫다.
- 빌드에, 테스트에, 문서화에 각기 다른 설치 요구가 있거나, 특정 기능을 활성화하기 위해 추가 기능을 설치해야 하면 requirements-dev.txt, requirements-doc.txt 같은 유사한 파일이 늘어나게 된다.

일단 한 번 만들어두기만 하면 `pip install -r requirements.txt`와 `pip install -e .` 사이에는 큰 차이도 없다.
그럼에도 불구하고 지금까지 requirements.txt가 선호되어 온 데는 여러 이유가 있겠으나, 단순한 리스트의 나열이라 쉽다는 점이 한 몫 할 것이고,
setup.py가 파이썬 소스코드여서 디버그하는데 노력이 든다는 점도 한 몫 할 것이다.

Note: 한편 여전히 로컬에서 잠시 운용하거나 한두번 실행하면 그만인 스크립트 파일 몇 개를 공유하는 용도라면, 괜히 패키징에 시간을 낭비하는 대신 손쉽게 requirements.txt를 사용할 수도 있을 것이다.

다행히 setup.cfg에 더 풍부한 표현을 쓸 수 있게 되면서 setuptools를 사용하는 난이도가 약간 떨어졌다.

## setuptools 를 써 보자

일단 들어가기 전에, 파이썬은 의존성 관리 측면에서 멀쩡한 도구를 가져본 적이 한 번도 없었다.
하지만 지금처럼 제각각 도구를 만들어 문제 해결에 나선 적도 없었다.
아마 조만간 이 문제는 풀리게 될 지도 모르겠다.

그러나 조금 다르게 접근해 보면, 지금 새로운 도구를 신나게 익히고 나면 내년 즈음 되면 어떻게 판도가 뒤집혀 있을지 모른다는 이야기도 된다.

setuptools는 오랫동안 파이썬 패키징의 표준 도구였고, 아마 앞으로도 한동안은 비슷한 지위를 누릴 것으로 생각되니, 먼저 setuptools를 익혀 보자. setuptools는 요즘 뜨는 몇몇 도구와 달리 라이브러리와 애플리케이션 양 쪽을 모두 어느정도 지원하고 있고, 어떤 새로운 도구가 나오더라도 우선적으로 호환을 고려할 것이다.

Note: 만일 웹 서비스 등의 애플리케이션을 개발하고 있다면, 새로운 도구를 써 보아서 크게 손해볼 것은 없을지도 모른다. 관심이 있다면 DepHell, poetry, piplock 같은 것들을 살펴 보자.

고전적인 setuptools의 문제는 패키지 정의 파일인 `setup.py`가 파이썬 소스코드라는 점이었다. 대체로 자유도가 상승할수록 복잡도도 상승하기 마련이다. 다행히도 setuptools가 setup.cfg 지원을 강화하면서 이 문제는 어느정도 해소될 전망이다. (오래된 버전의 파이썬을 사용중이라면 setuptools를 업그레이드해야 할 수도 있다)

먼저 `setup.py` 껍데기를 만들자. 모든 설정은 `setup.cfg`에 들어가면 되므로 이 정도면 충분하다.
```python
import setuptools

assert tuple(map(int, setuptools.__version__.split('.'))) >= (39, 2, 0), \
    'Plesase upgrade setuptools by `pip install -U setuptools`'

setuptools.setup()
```

`assert` 부분은 미래에는 필요없어지겠지만, `setup.cfg` 지원이 나름 최신 기능인 관계로 지금은 있는 편이 낫다.

기본적인 파이썬 패키지는 다음 정도의 내용이면 충분하다.

```
[metadata]
name = <package_name>
version = 0.0.1
[options]
packages = <my_package>
install_requires=
    six>=1.10.0
```

`<package_name>`에 패키지 이름을, `<my_package>`에 이 패키지를 설치할 때 설치할 소스코드가 담긴 디렉터리를 추가하자.
의존성은 참고차 하나 넣어두었고, 필요하면 여러 줄로 쓰면 된다.

파이썬 버전 별로 필요한 의존성이 다르거나, 더 많은 정보를 넣고 싶다면 [setup.py를 setup.cfg로 옮긴 예](https://github.com/youknowone/itunes-iap/pull/60/files#diff-380c6a8ebbbce17d55d50ef17d3cf906)를 참고하거나, [setuptools 공식 문서](https://setuptools.readthedocs.io/en/latest/setuptools.html)의 표를 참고하자.

## 개발 모드로 설치하기

사용자가 패키지를 설치해서 쓸 요량이라면 처음부터 설치한 패키지를 테스트하는 것이 올바른 관리 전략일 것이다.
먼저, 사용자가 설치할때와 똑같은 방법으로 설치하려면 그냥 현재 디렉터리를 설치하면 된다.

```shell
$ pip install .  # 현재 pwd가 setup.py가 있는 디렉터리일 경우
```

하지만 이 방식으로는 이 패키지가 정말로 site-packages에 설치되어 버리고, 그럼 코드를 고칠 때마다 새로 설치해야 한다.

개발용으로 쓰기 위해서는 editable 모드로 설치하면 현재 디렉터리가 그대로 설치되므로, 코드를 변경하면 즉각 반영되게 될 것이다.
```shell
$ pip install --editable .  # 또는 pip install -e .
```

Note: editable로 설치하게 되면 몇몇 설치 과정을 건너뛰게 된다. 따라서 패키지 배포 전에는 반드시 일반 설치를 테스트해 보는 것이 좋다.

## 용도에 따라 다른 의존성 부여하기

복잡한 소프트웨어라면 활성화할 기능 별로 의존성이 다른 경우들이 있지만, 그렇지 않더라도 대부분 배포된 패키지에 필요한 의존성과 그 제품을 개발하기 위한 환경에서는 서로 다른 의존성을 요구하는 경우가 많다. 하다 못해 개발 중에는 `pytest` 같은 테스트 도구라도 하나 더 사용하게 된다.

이런 경우 `options.extras_require`에 이름을 달아 필요한 의존성을 추가하고, 설치할 때는 설치 옵션을 줄 수 있다.

이를테면 위 setup.cfg를 좀 더 고쳐 다음과 같이 test라는 이름으로 추가 의존성을 만들어 보자.
```
[metadata]
name = <package_name>
version = 0.0.1
[options]
packages = <my_package>
install_requires=
    six>=1.10.0
[options.extras_require]
test =
    pytest==5.2.2
```

이제 로컬에서 테스트 의존성을 설치하기 위해서는 다음과 같이 할 수 있다.

```shell
$ pip install -e '.[test]'  # 따옴표에 유의하자. []는 셸 문법이어서 따옴표 없이는 셸 문법으로 간주된다.
```

Note: setuptools의 test 명령은 deprecate 되었고 따라서 tests_require는 더 이상 권장되지 않는다. 모두 extras_require를 쓰면 된다.

## requirements.txt로 의존성 버전 고정하기

이 파트는 정말로 새로 나온 다른 도구들이 더 잘하고 있는 부분이다. 조만간 불필요한 글이 되기를 바란다 :)

라이브러리를 배포할 때는 잘 동작하는 버전을 setup.cfg에 느슨한 조건으로 써 두게 된다. 정확한 버전을 요구할 경우 같은 라이브러리의 다른 버전을 요구하는 다른 라이브러리와 충돌할 가능성이 높아지기 때문이다.

반면 애플리케이션을 배포할 때는 개발할 때 사용한 것과 정확히 같은 버전을 배포환경에서도 똑같이 사용하는 것이 안전하다. 안타깝게도 파이썬 생태계에는 아직 이 역할을 돕는 표준 방법이 존재하지 않는 것처럼 보인다. (표준 방법은 없지만 여러 도구가 이런 역할을 지원하고는 있다)

고전적인 방법은 pip freeze를 그대로 저장해두었다가 설치해 쓰는 것이다. venv나 pyenv-virtualenv를 이용해 잘 격리해 두었다면 큰 군더더기 없는 목록이 나오므로 충분히 실용적이다.
```shell
$ pip freeze > requirements.lock  # 개발 장비에서
$ git commit requirements.lock
...
$ pip install -r requirements.lock  # 배포 또는 다른 개발 장비에서
```
만일 배포할 장비에서 내 코드 저장소에 접근할 수 없으면 다소 까다로울 수도 있다. pip freeze 가 내 프로젝트에 대해 올바른 의존성을 생성해내지 못하거나, 접근할 수 없는 저장소에 대한 의존성을 생성한다면 `-e .`을 추가하는 등의 방법으로 약간 손을 보자.

## pyproject.toml

생략

