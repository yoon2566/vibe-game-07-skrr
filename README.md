# Skrr..

보스의 준비 동작을 읽고 빈틈을 노리는 2D 액션 게임입니다. AI 코딩 도구로 만들고 고친 2D 횡스크롤 액션 예시입니다.

- 바로 하기: https://vibe-game-gallery.yoon2566.workers.dev/game-07
- 조작: A·D 이동 / Space 점프 / X 공격 / Z 대시
- 살펴볼 점: 2D 스프라이트와 대시·강타 시스템

## 내 컴퓨터에서 실행하기

```powershell
git clone https://github.com/yoon2566/vibe-game-07-skrr.git
cd vibe-game-07-skrr
```

`index.html`을 크롬이나 엣지로 열면 바로 실행됩니다. 별도 서버는 필요 없습니다.

## 고치기

폴더에서 Codex나 Claude Code를 열고 한 번에 한 가지씩 요청합니다. 고칠 파일은 `source.template.html`(화면과 게임 코드)입니다.

```text
README.md를 읽고 이 게임의 구조와 조작 방법을 쉽게 설명해 줘.
그다음 내가 말하는 기능 하나만 고치고, build.ps1로 index.html을 다시 만들어 줘.
vendor 폴더는 건드리지 말고, 내가 직접 확인할 방법을 알려 줘.
```

실행 파일을 직접 다시 만들 때:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```
