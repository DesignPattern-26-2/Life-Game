# Life-Game
CAU CSE DP project

## 개요

[Holub Life 1.02](https://holub.com/software/life/index.html)에 설계 패턴을 적용해 기능 6개를 더하고 원본 구조 일부를 개선한 Design Patterns 2026 팀 프로젝트입니다.

- 원본 기능(Grid·Go 메뉴, 클릭 편집, `.life` 파일 저장·불러오기, Conway 규칙)은 그대로 동작합니다.
- 새 기능은 새 클래스로 만들고 원본 클래스는 필요한 곳만 고쳤습니다. 소스 14개 → 79개, 고친 원본은 7개(`Universe`, `Life`, `Clock`, `Cell`, `Neighborhood`, `Resident`, `MenuSite`)입니다.
- JUnit 5 테스트 510개로 원본 기능의 유지, 기능 각각, 기능 사이의 연결을 검증합니다(아래 「실행과 테스트」).

| 기능 | 화면 | 적용한 패턴 | 설명 |
|---|---|---|---|
| 단축키·매크로 | Edit > Shortcuts... | Command, Adapter, Composite, Observer | 아래 「단축키·매크로」 |
| 편집 도구와 Undo | Tool, Edit 메뉴 | State, Adapter, Command(되돌리기) | 아래 「편집 도구와 Undo」 |
| 규칙·경계 | Rule, Boundary 메뉴 | Strategy, Observer | 아래 「규칙·경계」 |
| 패턴 보관 | Grid > Patterns... | Command, Observer, Repository | 아래 「사용자 패턴 라이브러리」 |
| 세대 타임라인 | 보드 아래 패널 | Memento, Observer | 아래 「1. Timeline」 |
| 셀 통계 | 보드 오른쪽 패널 | Observer | 아래 「2. Statistics」 |

### 기능을 잇는 방식

- 기능 패키지(`edit`, `patterns`, `shortcut`)는 서로 import하지 않습니다. `Universe`와 `Life`가 각 기능에 필요한 동작을 함수 객체(`Runnable`, `Consumer<Runnable>`, `BooleanSupplier`)로 넘겨 연결합니다. `Universe`가 Mediator 역할을 하지만 Mediator 인터페이스는 없고, 기능 클래스는 `Universe`를 모릅니다.
- 그래서 기능 하나를 다른 기능이나 창 없이 테스트할 수 있습니다. 510개 중 492개는 화면 없이(`-Djava.awt.headless=true`) 실행됩니다.
- 팀이 정한 공통 규칙
  - 편집이 시작되거나 새 창(Load, Store, Patterns..., Shortcuts..., Rule > Custom...)이 열리면 진행을 멈춥니다.
  - Undo는 같은 세대 안의 편집만 되돌립니다. 세대 진행, 타임라인 이동, 새 게임, 규칙·경계 변경이 일어나면 Undo 목록을 비웁니다.
  - 새 게임(Clear, Load, 패턴 Apply)과 규칙·경계 변경은 타임라인을 새 0세대로 시작합니다.
- 지키지 못한 곳: 타임라인과 통계는 같은 패키지에서 서로 참조합니다. 패턴 메뉴는 정지 동작을 넘겨받지 않고 `Clock`을 직접 부릅니다. 연결을 모두 맡은 `Universe`가 256줄에서 477줄로 커졌습니다.

## 실행과 테스트

JDK 17 이상이 필요합니다(`pom.xml`과 `build.sh`가 Java 17을 대상으로 컴파일합니다). 전체 테스트는 Windows 11, Temurin JDK 25에서, 타임라인·통계 브랜치는 macOS, JDK 26에서 확인했습니다.

### 실행

| 환경 | 방법 |
|---|---|
| Windows | `run.bat`. `JAVA_HOME`이 있으면 그 JDK를, 없으면 PATH의 `javac`/`java`를 씁니다 |
| macOS, Linux | `sh run.command`. `build.sh`로 `build/Life-Game-timeline.jar`를 만든 뒤 실행합니다 |
| IDE | Eclipse: `src`를 소스 폴더로, `test`와 `tests`를 테스트 소스 폴더로 등록하고 JUnit 5를 추가합니다. IntelliJ IDEA: `pom.xml`을 열고 `com.holub.life.Life.main()`을 실행합니다 |

직접 컴파일해 실행하려면 저장소 루트에서:

```sh
javac -encoding UTF-8 -cp bin -d bin -sourcepath src src/com/holub/life/Life.java
java -cp bin com.holub.life.Life
```

- 저장소 루트의 `com/`에 있는 class 파일은 원본 Holub Life 그대로입니다. `run.bat`, `run.command`와 위 명령은 `src`를 새로 컴파일한 결과(`bin/` 또는 `build/`)를 실행합니다.
- `bin/`, `build/`, `out/`, `lib/`는 Git에 올리지 않습니다.
- `Grid > Load`로 불러올 예제 보드는 `examples/`에 있습니다(아래 「3. 예제 파일」).

### 테스트

```sh
bash scripts/test.sh                                          # Git Bash, macOS, Linux
powershell -ExecutionPolicy Bypass -File scripts\test.ps1     # Windows PowerShell
```

- 스크립트는 `src`, `test/`, `tests/`를 `out/`에 컴파일하고 JUnit 5 콘솔 실행기(`junit-platform-console-standalone-1.10.2.jar`)로 전부 실행합니다. 실행기가 `lib/`에 없으면 내려받습니다.
- 테스트 폴더가 둘인 것은 기능 브랜치마다 다른 폴더를 썼기 때문입니다. 타임라인·통계는 `tests/`, 나머지 기능과 기능 연결은 `test/`에 있습니다.
- 2026-11-29 커밋 `f86f355`에서 510개가 모두 통과했습니다(테스트 클래스 42개, 테스트 대역 같은 도우미 파일 4개).
- 화면이 없는 환경에서는 실제 메뉴를 만드는 18개(`SimulationMenuTest` 7, `UniverseWiringTest` 11)만 aborted로 끝나고 나머지 492개는 통과합니다.
- `pom.xml`은 테스트 소스로 `tests/`만 지정합니다. 전체 테스트는 위 스크립트로 실행하세요.
- 원본 기능이 유지되는지는 `LifeLikeRuleTest.conwayMatchesOriginalFormula`(원본 Conway 식과 이웃 0~8 비교), `FeatureConnectionTest.wallBoundaryKeepsTheOriginalBehaviour`(보드 밖은 죽은 칸), `PatternPresetTest.existingSaveAndLoadStillWork`(`.life` 저장·불러오기), `EditToolTest.toggleFlipsTheCellOnEachPress`(클릭 토글) 등이 확인합니다.
- 기능 사이의 연결은 창 없이 `FeatureConnectionTest`(23개)가, 실제 `Universe`·시계·메뉴 항목으로 `UniverseWiringTest`(11개)가 확인합니다.

## 단축키·매크로

모든 메뉴 항목을 키보드로 실행하고, 여러 명령을 묶은 매크로를 만듭니다. 설계 결정과 검토한 대안은 [단축키 설계 결정 기록](docs/decisions/shortcut.md)에 있습니다.

### 기능과 조작

| 기능 | 동작 |
|---|---|
| 기본 단축키 | 처음 실행하면 메뉴 항목 33개 모두에 키가 지정되어 있습니다(아래 표) |
| Edit > Shortcuts... | 명령 목록 창. 키 지정(Assign Key...), 해제(Clear Key), 실행(Run), 매크로 만들기(New Macro...)·삭제(Delete Macro) |
| 키 충돌 | 다른 명령이 쓰는 키는 지정을 거부하고 어느 명령이 쓰는지 알려 줍니다. 명령 하나에는 키 하나입니다 |
| 매크로 | 명령을 골라 순서대로 묶습니다. 매크로 안에 매크로를 넣을 수 있고, 다른 매크로가 쓰는 매크로는 지울 수 없습니다 |
| 저장 | 키맵과 매크로는 바뀔 때마다 사용자 홈의 `.life-game/keymap.properties`, `.life-game/macros.properties`에 저장됩니다. `keymap.properties`를 지우면 기본 단축키로 돌아갑니다 |
| 입력 칸 보호 | 타임라인의 세대 번호처럼 글자를 입력하는 칸에 커서가 있으면 Space, 글자, 숫자 키의 단축키는 쉬고 글자가 입력됩니다 |

| 메뉴 | 기본 단축키 |
|---|---|
| Grid | Clear Ctrl+N, Load Ctrl+O, Store Ctrl+S, Patterns... Ctrl+L, Exit Ctrl+Q |
| Go | Pause or Resume Space, Tick (Single Step) Ctrl+T, Halt Ctrl+0, Agonizing·Slow·Medium·Fast Ctrl+1~4 |
| Edit | Undo Ctrl+Z, Redo Ctrl+Y, Copy Ctrl+C, Cut Ctrl+X, Paste Ctrl+V, Delete Delete, Deselect Esc, Shortcuts... Ctrl+K |
| Tool | Click (Toggle) V, Pen P, Eraser E, Select M |
| Rule | 프리셋 6개 Ctrl+Shift+1~6, Custom... Ctrl+R |
| Boundary | Wall Ctrl+Shift+W, Torus Ctrl+Shift+T |

### 원본과 비교

- 원본은 동작이 `MenuSite.addLine`에 넘긴 익명 리스너 안에만 있어서 메뉴를 클릭하는 것 말고는 실행할 방법이 없었습니다.
- 원본 `MenuSite`에도 메뉴 단축키를 거는 기능(`mapNames`, `addMapping`)이 있지만, 메뉴 항목을 추가하기 전에 표를 정해야 하고 Life는 이 기능을 쓰지 않습니다. 실행 중에 키를 바꾸거나 충돌을 검사하거나 명령을 묶는 기능은 없습니다.
- 고친 원본: `MenuSite` +21줄(메뉴 항목 추가 알림), `Life`(기능 설치), `Clock`(`toggle()`과 Go > Pause or Resume 항목).

### 설계

| 패턴 | 참여 클래스 | 적용 이유 |
|---|---|---|
| Command | `Command` ← `ActionListenerCommand`, `MacroCommand`. 보관 `CommandRegistry`. 실행 `CommandAction`(키), Shortcuts 창의 Run 버튼 | 키, Run 버튼, 매크로가 메뉴와 같은 동작을 실행해야 합니다. 원본의 실제 동작(`outermostCell.clear()`, `startTicking()` 등)은 private이거나 익명 리스너 안에 있어 원본을 고치지 않고는 부를 수 없으므로, 메뉴에 달린 원래 리스너를 Receiver로 둡니다 |
| Adapter | `ActionListenerCommand`(ActionListener → Command), `CommandAction`(Command → Swing `Action`) | 원본 리스너와 Swing의 키 바인딩(InputMap/ActionMap)을 고치지 않고 `Command`에 맞춥니다 |
| Composite | `MacroCommand`가 `Command` 목록을 가집니다 | 키 바인딩, 명령 목록 창, Run 버튼이 명령과 매크로를 구분하지 않습니다 |
| Observer | `MenuSite.LineListener` ← `MenuCommandCollector`. `ChangeObserver` ← `KeyBinder`, `ShortcutTableModel`, 파일 저장 | 메뉴를 등록하는 클래스가 단축키 기능을 몰라도 됩니다. 키맵이 바뀌면 키 바인딩, 표, 파일이 각자 따라옵니다 |

- OCP: 다른 기능이 `MenuSite.addLine`으로 메뉴를 더하면 자동으로 명령이 됩니다. Edit, Tool, Rule, Boundary 메뉴와 나중에 추가된 Undo, Redo가 명령을 모으는 클래스(`Command`, `ActionListenerCommand`, `MenuCommandCollector`, `CommandRegistry`)를 고치지 않고 명령 목록에 들어왔습니다.
- SRP: 키 지정과 충돌 검사(`Keymap`), Swing 키 바인딩(`KeyBinder`), 파일 저장(`KeymapStore`, `MacroStore`), 명령 보관(`CommandRegistry`)을 나눴습니다.
- DIP: 메뉴 항목 추가 알림 인터페이스(`LineListener`)를 알리는 쪽인 `MenuSite` 안에 두어, 범용 UI 패키지(`com.holub.ui`)가 단축키 패키지를 import하지 않습니다.
- ISP: 알림 인터페이스 `LineListener`, `ChangeObserver`는 메서드가 하나입니다.
- `CommandRegistry`, `Keymap`, `UserMacros`는 Singleton으로 만들지 않고 `ShortcutFeature`가 생성자로 넘깁니다. 테스트마다 빈 객체를 새로 만듭니다.

### 테스트

`test/com/holub/life/shortcut/`에 85개가 있습니다.

| 대상 | 테스트 클래스(개수) |
|---|---|
| 명령과 수집 | `ActionListenerCommandTest`(7), `CommandRegistryTest`(8), `MenuCommandCollectorTest`(5) |
| 키 | `KeymapTest`(11), `KeyBinderTest`(11), `KeymapStoreTest`(8), `DefaultKeymapTest`(6) |
| 매크로 | `MacroCommandTest`(7), `UserMacrosTest`(11), `MacroStoreTest`(5) |
| 명령 목록 표(창 없이) | `ShortcutTableModelTest`(6) |

### 한계

- 기본 단축키 표(`DefaultKeymap`)는 메뉴 이름을 문자열로 압니다. 메뉴 이름을 바꾸면 이 표도 고쳐야 합니다.
- 명령은 실행만 합니다. 되돌리기는 편집 기능의 Undo가 맡습니다.
- 매크로를 고치는 기능은 없습니다(지우고 다시 만듭니다).
- Shortcuts 창 안의 조작과 `MenuSite`의 알림 자체는 JUnit이 없습니다.

## 편집 도구와 Undo

마우스로 셀을 그리고 지우고, 영역을 복사해 붙여넣고, 같은 세대 안에서 한 편집을 되돌립니다.

### 기능과 조작

| 메뉴 | 항목 | 동작 |
|---|---|---|
| Tool | Click (Toggle) | 원본과 같은 클릭 토글. 처음 선택된 도구입니다 |
| Tool | Pen, Eraser | 누르거나 끌면서 지나간 칸을 살리거나 지웁니다. 빠르게 끌어도 선이 끊기지 않습니다 |
| Tool | Select | 끌어서 사각형 영역을 고릅니다. 고르면 진행이 멈춥니다 |
| Edit | Copy, Cut, Delete, Deselect | 선택 영역을 복사, 잘라내기, 지우기, 선택 해제 |
| Edit | Paste | 붙여넣기 도구로 바뀝니다. 누른 칸을 왼쪽 위로 해서 붙이고(빈 칸도 덮어씀), 같은 조각을 여러 곳에 찍을 수 있습니다 |
| Edit | Undo, Redo | 편집 한 번을 통째로 되돌리거나 다시 합니다 |

- 편집 한 번은 마우스를 누르고 뗄 때까지, 또는 Edit 메뉴 명령 하나입니다. 펜으로 길게 그은 선도 Undo 한 번에 사라집니다.
- 편집을 시작하면 진행이 멈추고, 셀이 실제로 바뀐 편집만 타임라인의 현재 세대에 기록됩니다.

### 원본과 비교

| 항목 | 원본 | 현재 |
|---|---|---|
| 마우스 | `mousePressed`가 `userClicked`(픽셀 좌표 토글)를 직접 부릅니다. 끌기 없음 | 누름·끌기·놓음을 `EditToolbox`에 넘깁니다. `Universe`에 도구별 분기가 없습니다 |
| 칸 접근 | 토글뿐 | `BoardEditor`: 칸 좌표로 읽고 쓰는 메서드 4개 |
| 되돌리기 | 없음 | `EditSession`이 편집 전후의 살아 있는 칸을 비교해 `CellChange`를 만들고 `EditUndo`가 쌓습니다 |

- 고친 원본: `Universe`(마우스 처리, Edit·Tool 메뉴). `Cell`, `Neighborhood`, `Resident`의 `userClicked`는 그대로 두고 `CellBoardEditor`가 부릅니다.

### 설계

| 패턴 | 참여 클래스 | 적용 이유 |
|---|---|---|
| State | State `EditTool` ← `ToggleTool`, `BrushTool`(펜·지우개 객체 2개), `SelectTool`, `PasteTool`. Context `EditToolbox` | 같은 마우스 입력이 지금 고른 도구에 따라 다르게 동작합니다. `Universe`의 누름·끌기·놓음 세 곳에 도구별 분기를 두지 않습니다. 도구는 사용자가 메뉴로 고를 때 `Universe`가 `select()`로 바꿉니다 |
| Adapter | Target `BoardEditor`, Adaptee 원본 `Cell`, Adapter `CellBoardEditor` | 원본 `Cell`에는 "좌표의 셀 읽기", "지정한 상태로 만들기"가 없습니다. `Cell`을 고치지 않고 원본의 `transfer`(Store가 쓰는 것)와 `userClicked`를 조합해 만듭니다 |
| Command의 되돌리기 | `CellChange`(켜진 칸·꺼진 칸, `undo()`, `redo()`), 기록 `EditUndo`, 편집 단위 `EditSession` | 편집을 되돌리려면 편집이 한 일을 객체로 가지고 있어야 합니다. 도구·메뉴 명령마다 명령 클래스를 두지 않고 편집 전후의 차이로 하나를 만들어, 도구가 늘어도 되돌리기 코드는 늘지 않습니다. 교과서와 달리 실행 전에 명령을 만들지 않고 편집이 끝난 뒤 만듭니다 |

- SRP: 편집 한 번의 시작과 끝(`EditSession`), Undo·Redo 목록(`EditUndo`), 한 편집의 되돌리기(`CellChange`), 선택 영역 명령(`ClipboardEditor`), 픽셀→칸 좌표 변환(`CellCoordinates`)을 나눴습니다.
- OCP: 새 도구는 `EditTool`을 구현하고 `Universe`의 Tool 메뉴에 등록하면 됩니다. `EditSession`과 Undo를 더할 때 도구 클래스 4개는 고치지 않았습니다.
- ISP: 편집 도구는 계산·그리기·저장이 함께 있는 원본 `Cell`(메서드 13개) 대신 `BoardEditor`(4개)만 압니다.
- DIP: 도구는 `BoardEditor` 인터페이스에 의존합니다. `edit` 패키지가 아는 원본 타입은 `CellBoardEditor`가 쓰는 `Cell` 하나이고, 테스트는 가짜 보드(`FakeBoard`)로 창 없이 돕니다.

### 테스트

`test/com/holub/life/edit/`에 98개가 있습니다.

| 대상 | 테스트 클래스(개수) |
|---|---|
| 보드 접근과 좌표 | `CellBoardEditorTest`(15), `CellCoordinatesTest`(6) |
| 도구 | `EditToolTest`(13), `SelectToolTest`(12) |
| 클립보드 | `CellPatternTest`(11), `ClipboardEditorTest`(15) |
| 편집 단위와 Undo | `EditSessionTest`(22), `CellChangeTest`(4) |
| 다른 기능과의 연결 | `FeatureConnectionTest`의 Undo 9개: 세대 진행, 타임라인 이동, Clear, 패턴 Apply, 규칙·경계 변경 뒤에는 Undo가 아무것도 하지 않는지 |

### 한계

- 도구별 커서와 "고르면 멈춤" 값은 도구가 아니라 `Universe`에 있습니다.
- `CellChange`는 편집의 이름(펜, 붙여넣기)을 몰라서 메뉴에 무엇을 되돌리는지 보여 주지 못합니다. Undo, Redo 항목은 되돌릴 것이 없어도 켜져 있습니다.

## 규칙·경계

생사 규칙과 보드 가장자리 처리를 실행 중에 바꿉니다.

### 기능과 조작

| 메뉴 | 항목 | 동작 |
|---|---|---|
| Rule | Conway (B3/S23) | 원본 규칙. 처음 선택되어 있습니다 |
| Rule | HighLife (B36/S23), Seeds (B2/S), Day & Night (B3678/S34678), Life without Death (B3/S012345678), Maze (B3/S12345) | 프리셋 |
| Rule | Custom... | B/S 표기를 직접 입력합니다(예: `B36/S23`). 잘못된 표기와 B0 규칙은 거부합니다 |
| Boundary | Wall | 원본과 같습니다. 보드 밖은 항상 죽은 칸입니다 |
| Boundary | Torus | 위아래, 왼쪽과 오른쪽 가장자리가 이어집니다 |

- 현재 설정은 창 제목(`Rule: Conway (B3/S23), Boundary: Wall`)과 메뉴의 체크 표시로 보입니다. 단축키나 매크로로 바꿔도 체크가 따라옵니다.
- 규칙이나 경계를 바꾸면 타임라인이 새 0세대로 시작하고 Undo 목록이 비워집니다.

### 원본과 비교

```java
// 원본 Resident.figureNextState: Conway 규칙이 식으로 적혀 있다
willBeAlive = (neighbors==3 || (amAlive && neighbors==2));
// 현재: 규칙 객체에 맡긴다
willBeAlive = settings.rule().nextState( amAlive, neighbors );
```

- 경계: 원본은 틱마다 가장 바깥 셀의 이웃 8개로 `Cell.DUMMY`(항상 죽은 셀)를 넘겼습니다. 지금은 `BoundaryMode`가 무엇을 넘길지 정합니다(Wall은 `DUMMY`, Torus는 바깥 셀 자신).
- 고친 원본: `Resident`(설정 필드, 규칙 위임), `Cell`·`Neighborhood`(`activate()`: 규칙이 바뀌면 계산을 건너뛰던 블록을 깨움), `Universe`(설정, 경계 계산, 리스너), `Life`(창 제목).

### 설계

| 패턴 | 참여 클래스 | 적용 이유 |
|---|---|---|
| Strategy(규칙) | Strategy `Rule` ← `LifeLikeRule`. 쓰는 곳 `Resident.figureNextState` | 규칙을 더할 때마다 원본 `Resident`에 분기를 넣지 않습니다. 규칙들은 숫자만 다르고 계산 방식이 같아서, 규칙마다 클래스를 만들지 않고 `LifeLikeRule` 하나를 B/S 숫자로 매개변수화했습니다 |
| Strategy(경계) | `BoundaryMode` ← `WALL`, `TORUS` | 경계는 "바깥 셀의 이웃으로 무엇을 넘길지"만 다릅니다. Torus는 원본의 Composite 구조와 `edge()`를 그대로 씁니다 |
| Observer | Subject `SimulationSettings`(원본 `Publisher` 재사용). Observer `Universe`(블록 깨우기, 타임라인 새로 시작, Undo 비우기), `Life`(창 제목), `SimulationMenu`(체크 표시) | 설정은 메뉴뿐 아니라 단축키와 매크로로도 바뀝니다. 바꾸는 쪽이 받는 쪽을 직접 부르지 않습니다 |

- 모든 `Resident`가 설정 객체 하나를 공유합니다(Prototype으로 복제될 때 참조만 복사). 규칙을 바꿀 때 셀 4,096개를 고치지 않습니다.
- OCP: B/S 표기로 적을 수 있는 규칙은 Custom... 입력이나 `LifeLikeRule`의 프리셋 한 줄로 더하고, `Resident`의 계산 코드는 고치지 않습니다.
- DIP: `Resident`는 구체 규칙이 아니라 `Rule` 인터페이스에 의존합니다.
- LSP: `LifeLikeRule`이 아닌 `Rule` 구현을 끼워도 보드, 창 제목, 메뉴가 동작하는지 `RuleSubstitutionTest`로 확인합니다.
- SRP: Rule·Boundary 메뉴는 `Universe`에 넣지 않고 `SimulationMenu`로 나눴습니다. 메뉴는 설정만 바꾸고 그 결과는 리스너가 처리합니다.

### 테스트

`test/com/holub/life/`에 51개가 있습니다.

| 테스트 클래스(개수) | 확인하는 것 |
|---|---|
| `LifeLikeRuleTest`(17) | Conway가 원본 식과 이웃 0~8 모든 경우에 같은지, HighLife·Seeds 판정, B/S 표기의 해석과 거부 |
| `SimulationSettingsTest`(20) | 실행 중 규칙 변경, 블록 깨우기, Wall과 Torus(상하, 좌우, 모서리), 변경 알림 |
| `SimulationMenuTest`(11) | 메뉴 밖에서 바꾼 설정의 체크 표시, Custom 창을 열기 전의 정지 |
| `RuleSubstitutionTest`(3) | `LifeLikeRule`이 아닌 `Rule` 구현으로 바꿔 끼우기 |

### 한계

- 테스트를 뺀 코드의 `Rule` 구현은 `LifeLikeRule` 하나입니다. B/S 표기로 적을 수 없는 규칙이 필요해질 때 두 번째 구현을 둡니다.
- B0 규칙(이웃이 0개여도 태어나는 규칙)은 원본의 "변화 없는 블록 건너뛰기"와 양립하지 않아 지원하지 않습니다.
- 통계의 군집 계산과 편집의 보드 밖 처리는 Torus에서도 가장자리에서 끊습니다.
- Day & Night, Life without Death, Maze의 판정을 직접 보는 테스트는 없습니다.

## 사용자 패턴 라이브러리

메인 보드에서 셀을 배치한 후 메뉴에서 **Grid > Patterns...**를 누르면 시뮬레이션이 정지되고 패턴 라이브러리 창이 열립니다. 현재 보드의 모양은 임시 항목 **Current**로 표시되며, 저장된 패턴은 이름과 썸네일로 확인할 수 있습니다. 최초 목록에는 Glider, Blinker, Block, Toad가 제공됩니다.

1. **Current**를 선택하고 원하는 이름을 입력한 뒤 **Save**를 눌러 현재 보드의 모양을 저장합니다. 빈 보드는 저장할 수 없고, 저장 후 임시 항목은 목록에서 사라집니다.
2. 저장된 패턴을 선택한 뒤 **Apply**를 누르면 기존 보드가 지워지고 선택한 패턴이 중앙에 배치됩니다. 아직 저장하지 않은 Current에 살아 있는 셀이 있으면 **Back / Apply** 확인 창이 표시됩니다.
3. 저장된 패턴의 이름을 바꾼 후 **Save**를 누르면 해당 항목이 갱신됩니다. **Delete**는 선택한 저장 항목을 확인 후 삭제합니다.
4. 새로운 모양을 만들려면 라이브러리 창을 닫고 메인 보드에서 셀을 편집한 후 다시 Grid > Patterns...를 엽니다. 창을 닫기만 하면 메인 보드는 변경되지 않으며, Save하지 않은 편집은 영구 저장되지 않습니다.

변경사항이 있고 살아 있는 셀이 있는 경우 Save가 활성화됩니다. Apply와 Delete는 저장된 항목에 수정사항이 없을 때 활성화됩니다.

패턴은 사용자 홈의 `.holub-life/patterns.xml`에 저장되어 재실행 후에도 유지됩니다. 기존 Grid 메뉴의 `.life` 보드 파일과 별도 형식입니다. 최대 64×64 모양과 한글 이름을 지원합니다. 빈 이름, 중복 이름, 예약 이름 Current 및 살아 있는 셀이 없는 패턴은 새로 저장할 수 없습니다.

사용자 홈의 파일을 건드리지 않고 시험하려면 실행할 때 저장 파일 경로를 지정합니다.

```sh
java -Dholub.life.patterns.file=build/ui-patterns.xml -cp bin com.holub.life.Life
```

### 설계와 통합

Observer로 모델 변경을 화면에 반영하고, Repository로 파일 저장을 분리합니다. 현재 보드 읽기와 패턴 배치는 기존 Composite/Memento 구조를 활용하며, 배치 요청은 Command로 전달합니다. 썸네일 렌더링은 PatternListCellRenderer에 분리합니다.

| 패턴 | 참여 클래스 | 적용 이유 |
| --- | --- | --- |
| Command | `PlacePresetCommand`(`Runnable` 구현). 실제 배치 `PatternPlacer`. 실행 시점은 `Universe.newGame` | 고정 메뉴를 편집 창으로 바꿔도 배치 알고리즘을 UI 이벤트 안에 다시 쓰지 않습니다. 저장한 패턴(`StoredPattern`)도 같은 명령으로 배치됩니다 |
| Observer | Subject `PatternEditorModel`(`PropertyChangeSupport`), Observer `PatternEditorDialog` | 버튼 활성화 규칙을 모델에 한 번 정의하고 화면이 따라오게 합니다 |
| Repository (GoF 아님) | `PatternRepository` ← `FilePatternRepository` | 모델과 화면이 파일 경로, XML, 실패 처리를 다루지 않습니다 |
| Composite·Memento (원본 재사용) | 원본 `Cell.Memento`와 `transfer()` | `Neighborhood`의 private 격자에 접근하지 않고 배치하고 읽습니다 |
| Simple Factory (GoF 아님) | `PatternFactory` | 기본 패턴 4개를 한곳에서 공급합니다. 사용자 패턴은 클래스 없이 데이터로 늘어납니다 |

- SRP: 편집 상태와 버튼 규칙(`PatternEditorModel`), 파일 저장(`FilePatternRepository`), 배치(`PatternPlacer`), 목록 그리기(`PatternListCellRenderer`), 창(`PatternEditorDialog`)을 나눴습니다.
- DIP: 편집 모델은 `PatternRepository` 인터페이스만 압니다. 테스트는 메모리 저장소로 바꿔 끼워 저장 실패 때 편집 내용이 남는지 확인합니다. 모델에는 Swing 의존이 없습니다.
- 패턴 창은 타임라인과 Undo를 모릅니다. `Universe`가 넘겨준 새 게임 콜백(`Consumer<Runnable>`)에 배치 명령을 넘기면, `Universe`가 진행을 멈추고 명령을 실행한 뒤 타임라인을 새 0세대로 시작하고 Undo 목록을 비웁니다.
- 테스트: `test/com/holub/life/patterns/`의 `FilePatternRepositoryTest`(8), `PatternEditorTest`(21), `PatternPresetTest`(12). 기본 프리셋의 모양과 세대 변화, 편집 상태, 현재 보드 스냅샷, 파일 저장·불러오기와 저장 실패 시 편집 보존을 확인합니다.
- 한계: `PatternLibraryMenu`는 창을 열기 전에 `Clock.instance().stop()`을 직접 부릅니다(다른 창은 정지 동작을 넘겨받습니다). `PatternRepository`의 구현은 테스트를 빼면 1개입니다.

#### 주요 변경 파일

| 경로 | 역할 |
| --- | --- |
| `src/com/holub/life/patterns/` | 기본 프리셋, 현재 보드 스냅샷, 썸네일 목록, XML 저장 및 배치 명령 (Java 소스 16개) |
| `src/com/holub/life/Universe.java` | 기존 게임 화면의 Grid 메뉴에 Patterns... 항목 연결 |
| `src/com/holub/life/Neighborhood.java` | 패턴 불러오기 후 블록 경계의 활성 상태 전파 보완 |
| `test/com/holub/life/patterns/` | 프리셋, 편집 모델 및 저장소 테스트 3개 클래스 |
| `run.bat` | Windows 실행 |

패턴 패키지만 복사하면 기존 게임 화면에 메뉴가 연결되지 않습니다. 다른 기능과 통합할 때는 `Universe.java`의 메뉴 설치 호출과 `Neighborhood.transfer()`의 경계 상태 보완도 함께 유지하고 전체 테스트를 실행하세요. Conway의 생존·사망 규칙과 기존 Grid/Go 기능은 유지합니다.

초기 구현 및 이전 편집 창의 설계 근거와 UML은 [패턴 라이브러리 구현 문서](docs/pattern-library.md)를 참고하세요. 해당 문서의 직접 격자 편집 및 new.../load UI 설명은 현재 버전과 다릅니다. 현재 버전의 사용법은 이 README를 기준으로 합니다.
# 세대 타임라인과 셀 통계

세대 되돌리기(타임라인)와 셀 통계 기능의 설명입니다.
Holub Life Game을 기반으로 `feature/generation-timeline`의 기록·탐색 기능과
`statistics`의 통계·시각화 기능을 하나의 세대 모델에 연결했습니다.

- 저장소: [DesignPattern-26-2/Life-Game](https://github.com/DesignPattern-26-2/Life-Game)
- 작업 브랜치: `feature/timeline-statistics`(2026-11-28에 `integration`으로 병합)
- 구현 기준: 통합 커밋 `14db634`에 2026-11-26의 연속 저장·10만 개 한도·사용자 지정 확대 탐색·실행/정지 통합 반영
- 참고 문서: [기존 Timeline README](https://github.com/DesignPattern-26-2/Life-Game/blob/4579b45/README.md), [기존 Statistics README](https://github.com/DesignPattern-26-2/Life-Game/blob/bf42422/README.md)

이 절은 **현재 통합 코드의 동작**을 설명합니다. 두 원본 브랜치와 달라진 정책은 각 섹션에 명시했습니다.
기능 설명은 **Timeline → Statistics** 순서이며, 두 기능의 예제 파일·코드 구조·JUnit·성능 자료는 뒤쪽에 모았습니다. 실행과 전체 테스트 방법은 위의 「실행과 테스트」를 따릅니다.

## 1. Timeline — 세대 기록과 탐색

### 1.1 기능과 조작

| 기능 | 동작 |
|---|---|
| 전체 타임라인 슬라이더 | 저장된 세대로 이동. 드래그 중 실행을 정지하고 놓을 때 보드 복원 |
| 세대 번호 + 이동 / Enter | 저장 범위 안의 특정 세대로 이동 |
| 간격 + 이전 / 다음 | 1~1,000 사이 정수 간격으로 이동. 저장 범위를 넘으면 경계에서 멈춤 |
| 처음 / 최신 | 가장 오래된 / 가장 최근의 저장 세대로 이동 |
| 확대 탐색 | 전체 슬라이더 아래에 사용자 지정 구간의 상세 슬라이더 표시 |
| 실행/정지 통합 버튼 | 정지 중에는 `실행`, 실행 중에는 `정지`로 표시 |
| +1세대 | 다음 저장 기록을 재생하고, 저장 끝에서는 새 세대를 계산 |
| 상태 표시 | 현재 세대, 저장 범위, 저장 개수와 한도, 반복·안정 상태 |

실행 버튼은 `Go` 메뉴에서 마지막으로 고른 속도로 다시 시작합니다(한 번도 고르지 않았으면 Slow, 150ms).
통합 버튼은 메뉴를 통한 시작·정지, 탐색, 셀 편집에 따른 정지, 안정 상태 자동 정지와 동기화됩니다.
`처음`은 항상 0세대를 뜻하지 않습니다. 오래된 기록이 만료되면 남아 있는 가장 오래된 세대로 이동합니다.

### 1.2 사용자 지정 확대 탐색

1. `확대 탐색`을 누릅니다. 처음에는 현재 세대 주변 최대 100세대 폭을 제안합니다.
2. `확대 범위 [시작 세대] ~ [끝 세대]`를 입력합니다.
3. `적용` 또는 Enter를 누른 뒤 상세 슬라이더·방향키로 세밀하게 이동합니다.

예를 들어 전체 기록이 `0~50000`일 때 확대 범위를 `1200~1250`으로 지정할 수 있습니다.
범위를 적용하는 것만으로 현재 보드가 이동하거나 편집되지는 않습니다.

- 시작·끝은 저장 범위 안의 정수이며 **시작 ≤ 끝**이어야 합니다.
- 잘못된 입력은 거부하며 기존 적용 범위와 기록을 유지합니다.
- 지정한 범위는 다른 세대를 조회하거나 접었다 다시 열어도 유지됩니다.
- 현재 세대가 확대 범위 밖이면 `확대 범위 밖`으로 표시합니다.
- 기록 만료나 과거 편집으로 지정 구간이 사라지면 남은 저장 범위에 맞춰 조정합니다.
- 입력 중에는 상태 갱신이 작성 중인 문자열을 덮어쓰지 않습니다.
- 한 세대만 지정하면 슬라이더를 비활성화하고, 200세대보다 넓은 구간에서는 과도한 눈금을 생략합니다.

이전 확대 탐색의 `◀ 구간`, `현재 중심`, `구간 ▶` 버튼은 제거했습니다.

![전체 타임라인과 사용자 지정 확대 탐색](docs/integrated-preview.png)

이미지는 실제 Swing 구성요소를 창 없이 렌더링한 미리보기입니다.

### 1.3 연속 저장과 10만 개 한도

초기 보드를 0세대로 저장하고 **최근 100,000개의 연속된 세대 기록**을 메모리에 보관합니다.
한도를 넘으면 가장 오래된 기록부터 만료하지만 실제 세대 번호는 유지합니다.
사용자가 저장 한도를 설정하는 UI는 제공하지 않습니다.

```text
99999세대까지 진행 → 0~99999 보관 (100000개)
새 100000세대 계산 → 1~100000 보관
100005세대까지 진행 → 6~100005 보관
```

저장소는 순환 버퍼를 사용합니다. 저장 끝에서 추가, 오래된 기록 만료, 세대 조회는 O(1)입니다.
과거 편집 시에는 삭제할 미래 기록의 참조를 해제하므로 폐기하는 개수에 비례한 작업이 발생합니다.

### 1.4 과거 편집과 기록 재생

**탐색만으로 미래 기록을 삭제하지 않습니다.** 셀을 편집할 때 해당 세대를 교체하고 이후 보드·통계 기록을 함께 삭제합니다.

```text
기존 기록:              0 … 9 → 10 → 11 … 20
10세대 편집:           0 … 9 → 수정된 10       (기존 11~20 삭제)
이후 실행:             0 … 9 → 수정된 10 → 새 11 … 25
9세대 복귀 후 +1세대:  수정된 10과 통계 복원
계속 진행:             저장된 11~25 재생 → 끝에서 새 26 계산
```

`실행`과 `+1세대`는 같은 재생 정책을 따르며, 저장된 편집 결과를 재계산으로 덮어쓰지 않습니다.
반복 중에도 매 세대를 기록하므로 저장 공백 뒤에서 편집할 때 과거 기록이 전부 사라지던 상황이 없어졌습니다.

예를 들어 `6~100005`를 보관한 상태에서 100005세대를 편집하면 **6~100004는 유지하고 100005만 교체**합니다.
이후 새 100006세대를 계산하면 저장 범위는 `7~100006`이 됩니다.

### 1.5 반복 감지와 안정 상태

보드 전체의 셀 상태가 **좌표까지 정확히 일치**하면 반복으로 판정합니다.
셀 개수나 일부 패턴만 같다는 이유로 판정하지 않으며, 이동 중인 Glider도 모양만 같으면 반복으로 보지 않습니다.

- Blinker는 2세대에서 반복을 감지하지만 3, 4, 5…세대도 **계속 저장**합니다.
- 반복 판정은 정보 제공 목적이며 저장을 중단시키지 않습니다.
- 탐색·재생은 기존 판정을 유지하고, 편집·새 게임은 판정을 초기화합니다.
- 편집 이전 기록은 새 분기의 반복 판정에서 제외합니다.
- 정확한 비교는 최근 최대 1,000개에 한정하고, 더 긴 주기는 Brent 방식으로 보완합니다.
- 긴 주기는 첫 재등장보다 늦게 감지될 수 있습니다. **감지 세대와 실제 반복 구간의 시작은 다릅니다.**

다음 상태에 셀 변화가 전혀 없으면 세대 번호를 늘리거나 중복 저장하지 않고 자동 정지합니다.
처음부터 고정 블록·빈 보드는 0세대, 단독 셀이 1세대에 소멸하면 1세대에서 멈춥니다.
안정 상태에서 `+1세대`를 눌러도 번호가 증가하지 않으며 편집 후에는 다시 진행할 수 있습니다.

반복 분석의 담당 모듈 이동과 슬라이더 색상 표시는 **검토만 했고 구현하지 않았습니다.**
현재는 `LifeHistory`와 `CycleDetector`의 결과를 타임라인 문구와 통계가 사용합니다.

### 1.6 기존 Timeline 브랜치 대비 변경

| 항목 | 기존 원격 Timeline | 현재 통합 코드 |
|---|---|---|
| 기본 저장 한도 | 1,000개 | 100,000개 |
| 반복 감지 이후 | 보드 저장 중단 | 모든 변화 세대 연속 저장 |
| 반복 후 편집 | 저장 공백 뒤 편집 시 새 구간 시작 | 보관 중인 이전 기록 유지 |
| 저장 자료구조 | ArrayList의 맨 앞 삭제 | 순환 버퍼 |
| 세부 탐색 | 전체 슬라이더·번호·간격 이동 | 사용자 지정 확대 슬라이더 추가 |
| 실행 제어 | 실행·정지 버튼 분리 | 실제 실행 상태를 반영하는 통합 버튼 |
| 세대별 데이터 | 보드 스냅샷 | 보드 스냅샷 + 해당 세대 통계 |

`Clear`, 성공한 `Load`, 패턴 `Apply`, 규칙·경계 변경은 새 0세대부터 시작합니다. `Store`는 현재 보드만 기존 `.life` 형식으로 저장합니다.
앱 종료 후 히스토리 복구와 여러 분기 동시 보관은 지원하지 않습니다.

## 2. Statistics — 셀 통계와 시각화

오른쪽 통계 패널은 **현재 게임판에 표시된 세대**의 상태를 보여줍니다.
별도 통계 슬라이더나 독립적인 세대 진행 엔진 없이 Timeline과 동일한 `LifeHistory`를 사용합니다.

### 2.1 지표의 의미

| 지표 | 현재 코드의 계산·표시 기준 |
|---|---|
| 생존 셀 수 | 현재 보드에서 살아 있는 셀 개수 |
| 생존율 | 직전 세대의 생존 셀 중 같은 좌표에서 살아남은 비율: 생존 유지 수 / 직전 생존 셀 수 |
| 출생 | 직전 세대에는 죽어 있었지만 현재 살아 있는 셀 수 |
| 사망 | 직전 세대에는 살아 있었지만 현재 죽은 셀 수 |
| 개체 밀도 | 생존 셀 수 / 보드 전체 칸 수 |
| 군집 수 | 상하좌우·대각선의 8방향으로 연결된 생존 셀 집합 수 |
| 최대 군집 비율 | 가장 큰 군집의 셀 수 / 전체 생존 셀 수 |
| 반복 확인 비율 | 현재 기준 배치 이후 진행한 세대 중 반복 감지 시점부터 현재까지의 세대가 차지하는 비율 |
| 감지·주기 | 반복을 감지한 세대와 확인된 주기 길이 |

군집은 보드 가장자리를 넘어 반대쪽과 연결하지 않습니다. Boundary가 Torus여도 마찬가지입니다.
분모가 0인 지표는 계산할 수 없으므로 `—`로 표시합니다.
초기 배치·편집 직후에는 `기준 배치`를 표시하고 생존율도 `—`로 표시합니다.

**반복 확인 비율은 기존 Statistics의 ‘재등장 빈도’와 구분됩니다.**
현재 기준 세대가 `b`, 조회 세대가 `t`, 감지 세대가 `d`라면 감지 이후 비율은 `(t - d + 1) / (t - b)`입니다.
감지 전에는 분모가 양수일 때 0이며 기준 세대에서는 `—`입니다.
긴 주기를 늦게 감지한 경우 실제로 재등장했던 모든 세대를 소급해서 세는 지표는 아닙니다.

예를 들어 초기 Blinker를 4세대까지 진행하면 2세대부터 반복이 확인되어 비율은 `3/4 = 75%`입니다.
Blinker의 한 세대 전환에서는 기존 3개 중 중앙 셀 1개가 살아남고 2개가 죽으며 새 셀 2개가 태어나므로,
생존율은 `1/3 ≈ 33.3%`, 출생과 사망은 각각 2개입니다. 반복 확인 비율과 생존율은 서로 다른 지표입니다.

### 2.2 세대별 추이

`세대별 추이` 탭의 선택 상자에서 **생존율·개체 밀도·최대 군집 비율·반복 확인 비율**을 선택합니다.
그래프는 조회 세대까지 최근 최대 **120세대**를 표시합니다.
보관된 기록의 시작이나 편집으로 설정한 기준 세대를 넘어서 과거로 확장하지 않습니다.
타임라인에서 세대를 옮기면 통계 수치와 그래프도 함께 갱신됩니다.

### 2.3 군집 지도와 셀 이력

`군집 지도 · 셀 이력` 탭은 생존 셀을 군집별 색으로 표시합니다.
지도에서 칸을 클릭하면 선택 좌표의 현재 생사와 최근 최대 **64세대** 이력을 볼 수 있습니다.
이력은 왼쪽부터 시간순이며 초록 계열은 생존, 회색은 사망을 뜻합니다.
이 역시 저장 시작 및 현재 통계 기준 세대 안에서 표시합니다.

![군집 지도와 셀 이력 패널](docs/integrated-cluster-preview.png)

### 2.4 편집·재생·초기화와 통계

| 동작 | 통계 처리 |
|---|---|
| 과거 조회 / 저장 기록 재생 | 해당 세대의 저장된 통계를 표시. 새 진행으로 중복 집계하지 않음 |
| 과거 셀 편집 | 해당 세대의 통계를 새 기준 배치로 교체하고 이후 통계 삭제. 이전 기록은 유지 |
| 편집 후 새 세대 계산 | 편집한 보드를 기준으로 자연 출생·사망·생존율 계산 |
| 반복 중 계속 진행 | 세대별 통계 계속 저장. 보드 스냅샷은 불변 상태를 공유할 수 있음 |
| 안정 상태 | 세대 번호와 기록을 추가하지 않고 현재 통계 유지 |
| 오래된 기록 만료 | 보드와 대응 통계를 함께 만료. 조회 가능한 범위도 일치 |
| Clear / 성공한 Load / 패턴 Apply / 규칙·경계 변경 | 새 0세대 및 새 통계 기준 배치 생성 |

### 2.5 기존 Statistics 브랜치 대비 변경

기존 README의 통계 지표와 시각화 설명을 유지하되, 세대 진행·조회·편집 정책은 통합 모델에 맞췄습니다.

| 항목 | 기존 Statistics README의 동작 | 현재 통합 코드 |
|---|---|---|
| 변화 없는 보드 | 매 틱 세대와 통계 기록 추가 | 안정 상태로 정지하고 같은 세대 유지 |
| 셀 편집 | 전체 실험을 새 0세대로 초기화 | 현재 번호에서 새 통계 기준 배치 생성, 이전 기록 보존·이후 기록 삭제 |
| 과거 조회 | 통계 전용 슬라이더와 최신 세대 버튼 | Timeline 탐색에 보드·통계가 함께 동기화 |
| 반복 관련 지표 | 과거 전체 배치의 재등장 빈도 | 반복이 확인된 시점 이후의 세대 비율 |
| 기록 보관 | 독립적인 통계 이력 | 보드와 통계를 묶은 최근 100,000개 기록 |
| 그래프·셀 이력 | 최근 120세대·64세대 표시 | 표시 길이는 유지하고, 보관 범위와 편집 기준 세대 안으로 제한 |

따라서 기존 Statistics README의 실행·테스트 명령이나 초기화 설명을 그대로 적용하지 말고,
위의 「실행과 테스트」와 아래 JUnit 안내를 사용하세요.

## 3. 예제 파일

`Grid > Load`에서 예제를 불러올 수 있습니다.

| 예제 | 확인할 내용 |
|---|---|
| [blinker.life](examples/blinker.life) | 주기 2 감지, 반복 중 연속 저장, 생존율·출생·사망 |
| [boundary-blinker.life](examples/boundary-blinker.life) | 내부 격자 경계를 통과하는 패턴의 계산·복원 |
| [glider.life](examples/glider.life) | 좌표가 달라지는 이동 패턴과 반복 오인 방지 |

## 4. 공통 구조와 기능 연결

타임라인·통계의 구현은 `src/com/holub/life/`, 테스트는 `tests/com/holub/life/`에 있습니다.

| 클래스 | 책임 |
|---|---|
| `GenerationHistory<T>` | 순환 버퍼, 보관 한도, 조회, 미래 기록 폐기 |
| `BoardSnapshot` | 원본 `Cell.Memento` 인터페이스 기반의 불변 보드 상태 |
| `LifeHistory` | 계산·재생·복원·편집, 통계 기록과 반복 판정 연결 |
| `CycleDetector` | 긴 주기 분석 |
| `TimelinePanel`, `DetailTimelinePanel` | 전체·확대 탐색, 입력 검증, 통합 실행 제어 |
| `GenerationStatistics` | 한 세대의 보드 스냅샷과 통계 수치 |
| `ClusterMap` | 8방향 연결 군집 분석 |
| `GenerationMetric` | 수치 및 그래프에 사용하는 지표 계산 |
| `StatisticsPanel` | 통계 수치·추이·군집 지도·셀 이력 표시 |
| `Clock` | Swing 타이머 및 실행 상태 알림 |
| `Universe`, `Life` | 보드 조작·파일 메뉴와 모델 연결, 화면 구성 |
| `Neighborhood` | 복원 후 계산 캐시 갱신 및 격자 경계 계산 |

상태 보존·복원에는 Memento를 활용하고, 모델 변경 및 실행 상태 알림으로 두 화면을 갱신합니다.
다른 기능은 다음 규칙으로 타임라인에 연결되어 있습니다.

- 보드 편집: 실행 정지 → 보드 변경 → `LifeHistory.boardEdited()`. 편집 도구와 Edit 메뉴는 `EditSession`이 이 순서를 지키고, 셀이 실제로 바뀐 편집만 한 번 알립니다.
- 새 게임: 보드 변경 후 `LifeHistory.reset()`. Clear와 패턴 Apply는 `Universe.newGame`, Load는 `Universe.doLoad`가 부릅니다.
- 다음 진행: `LifeHistory.advance()` 사용. 시계의 틱 리스너는 이것 하나이고, 경계 모드에 맞춘 다음 세대 계산은 `Universe`가 `LifeHistory`에 넘깁니다. 보드 계산만 직접 호출하면 기록·통계와 어긋날 수 있습니다.
- 상태 변경과 화면 갱신: Swing 이벤트 스레드(EDT)에서 순서대로 처리.
- 규칙·경계 변경: `Universe`의 설정 리스너가 `LifeHistory.reset()`으로 새 히스토리를 시작합니다. 한 타임라인의 세대는 같은 규칙으로 계산된 것이어야 하고, 반복·안정 판정도 이전 규칙의 결과이기 때문입니다.

## 5. JUnit 테스트

JUnit은 기대값과 실제 결과를 자동으로 비교합니다.
검사는 Timeline과 Statistics의 단위·연동 동작 및 관련 원본 Life 규칙의 회귀 검사를 포함하며,
원본 프로그램의 모든 기능에 대한 완전한 검증이나 코드 커버리지 수치를 뜻하지 않습니다.

### 검증 결과와 범위

- **통합 코드 수정 전:** 기존 Timeline 검사 153개가 변경 없이 포함되어 있음을 확인하고, 통계 검사 6개와 함께 **159개 통과**.
- **2026-11-26 브랜치 코드:** **193개 성공 / 실패 0 / 건너뜀 0**. 빌드된 실행 JAR을 대상으로도 동일하게 통과.
- **통합 뒤(2026-11-29, `f86f355`):** 이 193개를 포함한 전체 510개가 통과했습니다(위 「실행과 테스트」).
- 반복 후 저장 중단을 기대하던 검사는 새 연속 저장 요구에 맞춰 갱신했습니다.

| 검사 묶음 | 사례 수 | 주요 내용 |
|---|---:|---|
| 기존 Timeline 검사 | 153 | 탐색·편집·재생·안정/반복 판정·입력·타이머·원본 규칙 |
| Statistics 연동 검사 | 6 | 지표, 기준 배치, 조회 동기화, 그래프, 군집 지도·셀 이력 |
| 저장 한도 이후 편집 검사 | 8 | 999/1000/1005 경계와 실제 보드의 기록 보존 |
| 연속 저장·대용량·확대·실행 제어 검사 | 10 | 순환 버퍼 대조, 10만/100만 시험 용량, 반복 후 편집, Clock 동기화 |
| 사용자 지정 범위·통계 보존 검사 | 16 | 잘못된 입력 12종, 범위 유지/조정, 입력 중 갱신, 기본 10만 개 연동 |
| **전체** | **193** | |

대표 검증은 다음과 같습니다.

- 10세대 편집 → 새 25세대까지 진행 → 9세대 복귀 → 편집된 10~25 재생과 새 26 계산.
- 기본 용량 10만 개를 채운 뒤에도 보드와 통계의 세대 번호·만료 범위·편집 결과 일치.
- 무작위 조작 9,600회와 별도 Conway 계산기를 통한 비교.
- 사용자 범위 적용이 보드를 이동하지 않으며, 만료·편집 시 유효한 범위로 조정.
- 실제 Swing 타이머의 실행·정지·안정 상태 정지와 통합 버튼 문구 동기화.

긴 주기 및 대용량 검사의 일부는 알고리즘 검사용 합성 보드를 사용합니다.

### 실행 방법

타임라인·통계 테스트는 `bash scripts/test.sh`(Windows: `scripts\test.ps1`)가 다른 기능의 테스트와 함께 컴파일해 실행합니다(위 「실행과 테스트」).
게임 실행만 할 때는 JUnit이 필요하지 않습니다.

이 193개는 모두 화면 없이 돌고, 다른 기능과의 연결은 `test/`의 `FeatureConnectionTest`, `UniverseWiringTest`가 확인합니다.
실제 OS 창의 마우스 조작과 파일 선택 창은 JUnit 밖에서 확인해야 합니다.

## 6. 메모리와 성능

통계까지 포함한 비반복 64×64 세대의 실측 보관 비용은 약 **636바이트/세대**입니다.
스냅샷 576바이트, 통계 객체 56바이트, 저장 배열 참조 4바이트를 합산한 현재 JVM 기준입니다.
10만 개의 기록 데이터는 약 **60.65MiB**, 128MiB 힙 제한의 합성 모델에서 GC 후 총 힙은 약 **63.24MiB**였습니다.

반복 상태는 봉인된 스냅샷을 공유할 수 있지만, 세대 번호와 통계는 각각 보관합니다.
용량 예산은 공유가 없는 비반복 사례를 기준으로 계산했습니다.

실제 64×64 Blinker에서 10만 개를 보관한 채 계산·통계·두 UI 값 갱신 10,000회의 p95는 **0.0935ms**였습니다.
합성 비반복 검사에서는 GC를 포함한 최대 약 **29.56ms**가 관찰됐습니다.
이는 타임라인 담당자의 Mac에서 headless로 측정한 값이며 4GB 구형 노트북의 무발열·무지연을 보장하지 않습니다.
정량 예산과 조건은 [통합 검토 보고서](docs/INTEGRATION-REVIEW.txt)에 정리했습니다.

성능 측정은 JUnit과 별도로 실행합니다. 스크립트가 클래스패스 구분자로 `:`를 쓰므로 macOS·Linux에서 실행합니다.

```bash
sh benchmarks/run.sh
```

## 7. 참고 자료

- [기능 보존 사전 검토·요청 반영·메모리 분석](docs/INTEGRATION-REVIEW.txt)
- [수정 전 159개 검사 로그](docs/integration-baseline-tests.txt)
- [2026-11-26 브랜치의 193개 검사 로그](docs/integrated-test-results.txt)
- [통계 포함 성능 측정](docs/integrated-performance.txt)
- [JUnit 의존성 안내(타임라인 브랜치와 `pom.xml`의 5.11.4 기준)](docs/DEPENDENCIES.txt)

`docs/AUDIT-REPORT.txt`, `docs/DELIVERY-VERIFICATION.txt`, `docs/test-results.txt`는 이전 11월 22일 버전의 기록입니다.
현재 동작은 이 README와 통합 검토 보고서를 기준으로 확인하세요.
원본 Holub 저작자 표시는 유지하며 저장소 라이선스는 [LICENSE](LICENSE)를 참고하세요.
