# front-hxxnn

Liquid glass / 클레이모피즘 기반 프론트엔드 디자인 플러그인 (Claude Code).
Anthropic 공식 `frontend-design` 스킬의 구조를 참고해 만든 개인용 플러그인입니다.

## 미리보기

같은 틀(레일과 선택 물방울, 떠 있는 상단 바, 유리 패널, 색상 설정 패널)에 **주제와 데이터에 따라 위젯 구성이 달라지는** 모습입니다. 두 화면 모두 템플릿의 `CONFIG`만 바꿔 만들었습니다.

**운동 기록**: 위젯 7개, 선 차트, 순위 목록, 진행률 3개

![운동 기록 대시보드](docs/images/dashboard-workout.gif)

**서버 상태**: 위젯 5개, 시리즈 3개 막대 차트, 부호 없는 표

![서버 상태 대시보드](docs/images/dashboard-server.gif)

GIF에는 처음 열 때의 순차 등장, 차트 툴팁, 레일의 물방울 이동, 색상 설정으로 팔레트를 바꾸는 장면이 담겨 있습니다. 직접 열어 볼 수 있습니다.

- 운동 기록: https://hxxnn.github.io/front-hxxnn/examples/dashboard-workout/index.html
- 서버 상태: https://hxxnn.github.io/front-hxxnn/examples/dashboard-server/index.html
- 빈 템플릿: https://hxxnn.github.io/front-hxxnn/skills/front-design/assets/dashboard-template.html

## 구성

```
.claude-plugin/plugin.json      플러그인 메타데이터
skills/front-design/SKILL.md    디자인 원칙과 작업 순서
skills/front-design/references/
  dashboard-layout.md           대시보드 기본 구성(레일·상단 바·유리 패널·위젯)
  dashboard-config.md           위젯 종류, 데이터별 고르는 법, 너비, CONFIG 스키마
  contrast-autocorrect.md       사용자가 색을 고르는 화면의 글자 대비 자동 보정
  rail-goo.md                   레일 선택 물방울 사용법
skills/front-design/scripts/
  derive-palette.js             배경색·강조색에서 카드·글자 색을 계산하고 대비를 검사
skills/front-design/assets/
  dashboard-template.html       바로 쓰는 대시보드 틀(CONFIG의 위젯 구성만 바꾸면 됨)
  rail-goo.js                   레일 선택 물방울(WebGL). 템플릿과 같은 폴더에 함께 복사
.claude-plugin/marketplace.json 마켓플레이스 등록 파일
examples/                       지침으로 만든 시험작(가계부, 대시보드 v1~v3, 운동 기록, 서버 상태)
docs/images/                    README 미리보기 GIF
```

## 핵심 원칙

1. 주제로 스타일 선택: 기본은 liquid glass 또는 클레이모피즘. 실험적·인터랙티브 주제면 본문은 그 주제 스타일, 버튼 등 조작 요소만 liquid glass.
2. 사용자 흐름이 구조를 정한다.
3. 가시성: 대비, 위계, 조작 요소의 식별, 포커스, 반응형.
4. 반복되는 내용은 의미 있는 차이로 구분한다.
5. 주제에 맞는 색과 글꼴을 정한다.
6. 인터랙티브 요소는 쓸 수 있다고 판단하면 쓴다.

## 설치

Claude Code 2.1.275 이상에서 한 줄로 설치합니다.

```bash
/plugin install front-hxxnn --marketplace hxxnn/front-hxxnn
```

마켓플레이스를 먼저 추가하는 방법도 됩니다.

```bash
/plugin marketplace add hxxnn/front-hxxnn
/plugin install front-hxxnn@hxxnn-plugins
```

저장소의 기본 브랜치(main)에 이 파일들이 있어야 위 명령으로 설치됩니다. 브랜치를 지정하려면 `hxxnn/front-hxxnn#브랜치이름` 형식을 씁니다.

## 사용

스킬 이름은 `front-hxxnn:front-design` 입니다. UI를 만들거나 다시 디자인하는 요청에서 호출합니다.

## 버전

- 0.9.0: 대시보드 안쪽을 위젯 구성으로 일반화(종류·개수·너비 가변, 카드 없는 지표·표, 차트 눈금 자동, 단위·부호·아이콘·제목·기본 팔레트 설정)
- 0.8.0: 대시보드를 처음 열 때 인사말과 카드가 차례로 떠오르는 효과(staggerReveal) 추가
- 0.7.0: 대시보드 레일에 선택 물방울(rail-goo) 추가
- 0.6.0: 글자 대비 자동 보정 참고 자료(contrast-autocorrect.md) 추가
- 0.5.0: 대시보드 템플릿(assets/dashboard-template.html)과 마켓플레이스 등록 파일 추가
- 0.4.0: 대시보드 레일에 색상 설정 패널(팔레트 버튼)을 기본으로 포함
- 0.3.0: 팔레트 직접 지정(배경색·강조색) + 카드 대비 자동 계산 스크립트
- 0.2.0: 대시보드 기본 구성 추가, 그림자·색·폰트·배경 규칙 정리
- 0.1.0: 뼈대

## 라이선스

MIT License. 자세한 내용은 `LICENSE` 파일을 참고하세요.
