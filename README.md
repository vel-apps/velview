<p align="center">
  <img src="assets/velview-icon.png" width="96" alt="Velview">
</p>

<h1 align="center">Velview</h1>

<p align="center">사진도 문서도 동영상도, 한 창에서 바로 여는 가볍고 빠른 무료 Windows 뷰어</p>

<p align="center">
  <a href="https://github.com/vel-apps/velview/releases/latest"><b>⬇ 최신 버전 다운로드</b></a><br>
  Windows 10 · 11 &nbsp;|&nbsp; macOS 버전 준비 중
</p>

![Velview](images/00-cover-wide.png)

## 주요 기능

- **한 창에서 넘겨 보기** — 파일 하나를 열면 같은 폴더의 사진·문서·동영상이 왼쪽 목록에 모이고, `←` `→`로 종류와 상관없이 넘겨 봅니다. 오른쪽 폴더 패널로 다른 폴더나 드라이브로 바로 옮겨 갑니다.
- **사진** — JPG·PNG·GIF·BMP·TIFF·WebP·HEIC·AVIF·JPEG XL·ICO·포토샵 PSD·SVG와 카메라 RAW(DNG·CR3·NEF·ARW 등)를 엽니다. 움직이는 GIF·WebP·APNG도 재생하고, 확대·회전·슬라이드쇼와 촬영 정보 보기를 지원합니다.
- **PDF** — 쪽을 이어 보며 글자를 찾습니다. PDF 호환으로 저장한 일러스트레이터(AI) 파일도 열립니다.
- **문서** — 마크다운은 서식대로, 글 문서는 인코딩(UTF-8·EUC-KR)을 알아서 맞춰 보여 줍니다. 글자 크기를 키우고 줄일 수 있습니다.
- **오피스 문서** — Word·Excel·PowerPoint 문서의 글자와 표를 바로 보여 줍니다. PC에 Microsoft Office가 있으면 PDF로 바꿔 원래 모양 그대로 보고, PDF로 저장할 수도 있습니다.
- **코드** — 주요 언어를 색과 줄 번호로 보여 주고, 한 줄로 붙은 JSON·XML은 보기 좋게 정리합니다.
- **동영상** — MP4·MKV·WebM·MOV·AVI 등을 따로 플레이어를 열지 않고 뷰어 안에서 재생합니다. 사진을 넘기듯 영상도 넘기고, 5초씩 옮기거나 한 프레임씩 살펴봅니다.
- **압축 파일 속** — ZIP과 만화책(CBZ) 안의 사진·문서를 압축을 풀지 않고 넘겨 봅니다.
- **가볍고 조용하게** — 광고가 없고 인터넷에 연결하지 않습니다. 어떤 파일을 봤는지 기록하지 않습니다.

| | |
|---|---|
| ![사진은 빠르고 선명하게](images/02-photos.png) | ![PDF도 문서도 같은 창에서](images/03-documents.png) |
| ![코드는 코드답게](images/04-code.png) | ![동영상도 뷰어 안에서 바로](images/05-video.png) |
| ![넘기기만 하면 다 보인다](images/06-browse.png) | ![가볍고 조용한 네이티브 앱](images/07-tech.png) |

## 설치

[Releases](https://github.com/vel-apps/velview/releases/latest)에서 둘 중 편한 쪽을 받으세요. 설정은 두 방식이 같이 씁니다.

**설치판 (권장)** — `Velview-<버전>-setup.exe`
1. 받은 설치 파일을 실행하고 안내대로 설치합니다. 관리자 권한은 필요 없습니다.
2. 시작 메뉴에서 Velview를 실행합니다.

설치 중 **"연결 프로그램에 추가"** 를 켜 두면(기본) 사진·PDF·문서를 오른쪽 클릭 → "연결 프로그램"에서 Velview로 열 수 있습니다. 늘 Velview로 열리게 하려면 Windows 설정 → 앱 → 기본 앱에서 고르세요.

새 버전이 나오면 새 설치 파일을 실행하면 그대로 업데이트됩니다.

**포터블** — `Velview-<버전>-win-x64-portable.zip`
1. 원하는 곳(예: `D:\Apps\Velview`)에 압축을 풉니다.
2. `Velview.exe`를 실행합니다. 따로 설치할 프로그램은 없습니다.

### "Windows의 PC 보호" 창이 뜨면

<b>[추가 정보] → [실행]</b>을 누르세요. 아직 코드 서명이 되어 있지 않은 새 프로그램이라 Windows가 한 번 확인하는 것입니다. 설치 파일을 실행할 때도 뜰 수 있습니다.

## 시스템 요구사항

- Windows 10 (2004 이상) 또는 Windows 11, 64비트
- HEIC·카메라 RAW·JPEG XL 사진은 Windows의 사진 확장이 있어야 열립니다 (Microsoft Store의 HEIF·HEVC, Raw Image Extension, JPEG XL Image Extension). RAW·JPEG XL은 확장이 없으면 무엇을 설치하면 되는지 Velview가 알려 드립니다.
- 오피스 문서를 PDF로 바꿔 보려면 Microsoft Office(Word·Excel·PowerPoint)가 설치되어 있어야 합니다. 없어도 글자·표 요약은 볼 수 있습니다.

**macOS 버전은 준비 중입니다.** 나오면 이 페이지와 [Releases](https://github.com/vel-apps/velview/releases)에서 알려 드립니다.

## 사용 팁

| 단축키 | 동작 |
|---|---|
| `←` / `→` | 이전 / 다음 파일 |
| `L` / `D` | 왼쪽 파일 목록 / 오른쪽 폴더 패널 보이기·숨기기 |
| `Backspace` | 상위 폴더로 |
| `F` 또는 `F11` | 전체 화면 |
| `Esc` | 뷰어 닫기 |
| `Ctrl` + `O` / `Ctrl` + `Shift` + `O` | 파일 열기 / 폴더 열기 |
| `Ctrl` + `F` | PDF·문서에서 찾기 |
| `+` / `-` / `0` / `1` | 사진 확대 / 축소 / 화면에 맞춤 / 원래 크기 |
| `R` / `Shift` + `R` | 사진 오른쪽 / 왼쪽으로 돌리기 |
| `I` | 사진 정보 |
| `Space` | 사진 슬라이드쇼 · 동영상 재생 / 멈춤 |
| `Shift` + `←` / `→` | 동영상 5초 뒤로 / 앞으로 |

- 파일이나 폴더를 Velview 창에 끌어 놓아도 열립니다.
- 설정(`Ctrl` + `,`)에서 테마와 파일 연결을 바꿀 수 있습니다. 설정은 `%LOCALAPPDATA%\Velview`에 저장됩니다.
- 제거: 설치판은 "설정 → 앱"에서 Velview를 제거합니다(연결 프로그램 등록도 함께 지워집니다). 포터블은 압축을 푼 폴더를 지우면 됩니다. 포터블에서 설정 → 파일 연결을 켰다면 지우기 전에 꺼 주세요. 설정까지 지우려면 `%LOCALAPPDATA%\Velview` 폴더도 지웁니다.

## 문제 신고 · 의견

[Issues](https://github.com/vel-apps/velview/issues)에 남겨 주세요.

## 이용 안내

Velview는 누구나 부담 없이 쓸 수 있도록 **무료로 배포**합니다. 개인·업무 용도 모두 자유롭게 사용하세요.

정성껏 만들고 여러 번 확인했지만, 모든 PC 환경에서 언제나 완벽하게 동작한다고 약속드리기는 어렵습니다.
사용 중 생긴 문제나 데이터 손실에 대해서는 책임을 지기 어려운 점 너그럽게 양해해 주세요.
대신 불편한 점을 [Issues](https://github.com/vel-apps/velview/issues)에 알려 주시면 더 나은 Velview를 만드는 데 소중히 반영하겠습니다.

## 라이선스

© 2026 SHOCAT

Velview에 포함된 오픈소스 구성 요소와 라이선스는 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)에 있습니다.
