# ISO판 설치 안내

**배포 버전** `2026.11.21.7` · 베타

Windows PC와 일본판 GALJ01 Rev 1 또는 Rev 2 원본 ISO/GCM이 필요합니다. 작업 드라이브에 약 3GB의 여유 공간을 확보합니다.

1. [릴리스](https://github.com/auseong325-design/ssb-melee-korean-patch/releases/tag/v2026.11.21.7)에서 ISO 패처 ZIP을 내려받아 한 폴더에 풉니다.
2. `MeleeKoreanPatcher.exe`를 실행합니다. `korean.pat`는 실행 파일과 같은 폴더에 둡니다.
3. **Dolphin** 또는 **Wii·Wii U / Nintendont**를 선택합니다.
4. 일본판 원본 ISO/GCM과 새 출력 경로를 지정하고 **패치 적용**을 누릅니다.
5. 생성된 ISO를 선택한 환경에서 실행합니다.

## 검증 범위

Rev 1과 Rev 2 원본을 적용해 동일한 출력 ISO를 생성하는 것을 확인했습니다. 출력 ISO의 SHA-256은 `ba94ca5fb8e5704e477f8c00124418bee12b1e4a7da0d636322415fb35687a6a`입니다. 배포 ZIP의 SHA-256은 릴리스의 `SHA256SUMS.txt`에서 확인할 수 있습니다.

Dolphin 2609에서 타이틀, 메뉴, 클래식 캐릭터 선택과 첫 스테이지 결산을 확인했습니다. 직전 내부 빌드에서 클래식 결산 중 Nintendont 실기 정지가 확인됐으며, `2026.11.21.7`의 같은 구간은 실기 재검증이 필요합니다.

[변경 내역](변경%20내역.md) · [스크린샷](스크린샷.md)
