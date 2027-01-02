# 하령서 비공식 업데이트 모드

![하령서 비공식 업데이트 모드](site/readme-banner.ko.jpg)

**한국어** | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)| [Tiếng Việt](README.vi.md)

하령서의 이야기를 더 풍부하게 하는 모드입니다.
활협전은 Obb Studio의 게임이며, 이 모드는 공식이 아닌 비공식 팬 모드임을 밝힙니다.

**다운로드 페이지: https://haryeongseo-mod.github.io/HaRyeongSeoEnhanced/**

## 모드 내용

- 하령서와 만나 인연을 쌓아 가는 약 55만 자 분량의 전용 이야기와 결연 루트
- 새 전투, 전투 배경, 단체전 기술
- 새 무공서와 아이템, 전용 기술
- 신규 인물과 신규 표정 등등

## 설치

1. [최신 릴리스](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/releases/latest)에서 `HRS-Installer.exe`를 받습니다.
2. 활협전을 끈 상태에서 실행합니다.
3. 게임 폴더를 확인하고 「설치하기」를 누릅니다. 설치기가 최신 버전을 내려받아 설치합니다.
4. 게임을 실행합니다.

설치기가 내려받지 못하면, 같은 릴리스의 `HaRyeongSeoEnhanced.zip`을 받아 **모두 푼 다음** 그 안의 「하령서 모드 설치기.exe」를 실행하세요.

윈도우가 「PC 보호」 창을 띄우면 「추가 정보」를 누른 뒤 「실행」을 누르세요. 게임 폴더에 쓸 수 없다고 나오면 설치기를 오른쪽 클릭해 「관리자 권한으로 실행」하세요.

## 업데이트와 제거

- 업데이트: 설치기를 다시 실행하고 「업데이트하기」를 누릅니다. v1.3.0보다 먼저 받은 설치기도 그대로 작동하지만, 새 설치기는 바뀐 파일만 받으니 다시 받으면 좋습니다.
- 제거: 설치기에서 「제거하기」를 누릅니다. 세이브는 지우지 않습니다.

## 다른 언어

현재 한국어를 제외한 언어는 지속적인 개선 중에 있습니다. 커뮤니티 여러분들의 많은 참여를 부탁드립니다.

번역 파일을 채우면 모드 글자가 그 언어로 바뀝니다.

1. 게임 폴더의 `mods\HaRyeongSeoEnhanced\Locale\`에서 언어 폴더를 엽니다. `zh-CN` 간체, `zh-TW` 번체, `ja` 일본어, `en` 영어입니다.
2. `Strings.csv`의 `translation` 칸에 번역을 적습니다. `korean` 칸은 한국어 원문입니다. `LuaText.csv`에는 인물 이름 같은 짧은 글자가 들어 있습니다.
3. CSV를 UTF-8로 저장하고 게임을 실행합니다. 비워 둔 칸은 한국어 원문이 나옵니다. 게임을 켜 둔 채 고쳐도 다음 대사부터 바뀝니다.

언어 폴더는 게임 언어에 맞춰 자동으로 고르고, 일본어·영어 패치가 깔려 있으면 `ja`나 `en`을 씁니다. 직접 고르려면 `BepInEx\config\hrs.modlocale.cfg`의 `Language`를 예를 들어 `Language = ja`로 바꿉니다. 자세한 내용은 [Locale/README.md](Locale/README.md)에 있습니다.

번역 파일 원본은 이 리포의 [Locale](Locale) 폴더에 있습니다. 모드를 업데이트하면 `Locale` 폴더가 새것으로 바뀌므로 번역 파일은 따로 보관해 주세요. 번역을 [Pull Request](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/pulls)로 보내 주시면 다음 버전에 넣겠습니다. PR이 어려우면 [Issues](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/issues)에 CSV 파일을 올려 주셔도 됩니다.

## 알아 두기

- 규모가 큰 모드라 다른 모드와 함께 쓰면 문제가 생길 수 있습니다. 설치기에서 다른 모드를 체크하면 설치할 때 휴지통으로 보냅니다.
- 새 게임으로 시작하는 것을 권장합니다.

## 플레이 팁

1. 1년차 6월 부엌 방문
2. 그 뒤 뒷산 - 일하기
3. 공동파 유학

이렇게 하면 하령서 루트를 즐길 수 있습니다!

## AI 사용 안내

- 이 모드는 코드 작성과 일부 그림, 영상 제작에 AI의 도움을 받았습니다.
- 원본 게임의 그림, 음악, 대사를 AI 생성물로 바꾸지 않습니다.
- 원본의 스토리 내용은 게임 내에 모두 그대로 남아 있으며, 본 모드는 하령서 관련 스토리를 추가합니다.
- 제작사의 요청이 있으면 내용을 고치거나 배포를 중단할 수 있습니다.

## 문제가 생기면

[Issues](https://github.com/haryeongseo-mod/HaRyeongSeoEnhanced/issues)에 남겨 주세요. 게임 폴더의 `BepInEx\LogOutput.log` 파일을 함께 올려 주시면 원인을 찾는 데 큰 도움이 됩니다.

## 같이 쓰는 프로그램

설치 파일에는 BepInEx, Binarizer 플러그인, NAudio가 들어 있습니다. 각 라이선스는 설치 파일의 `licenses` 폴더에 있습니다.

## 이 리포

이 리포에는 다운로드 페이지, 번역 파일, 릴리스만 올라갑니다. 다운로드 페이지는 `site` 폴더, 번역 파일은 `Locale` 폴더에 있습니다. 모드 본체 소스는 공개하지 않습니다.
