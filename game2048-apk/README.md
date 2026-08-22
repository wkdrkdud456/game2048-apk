# 2048 (Android APK)

## 진행 방법 (GitHub Actions로 APK 자동 빌드)

이 프로젝트는 GitHub에 올리면 Actions가 자동으로 Android APK를 빌드해줍니다.
로컬에 Android Studio를 설치할 필요 없어요.

### 1. GitHub에 새 리포지토리 만들기
github.com에서 새 저장소(예: `game2048-apk`)를 생성하세요.

### 2. 이 폴더 전체를 push
```bash
cd game2048-apk
git init
git add .
git commit -m "2048 game apk project"
git branch -M main
git remote add origin https://github.com/본인아이디/game2048-apk.git
git push -u origin main
```

### 3. Actions 탭에서 빌드 확인
- GitHub 저장소 페이지 → **Actions** 탭 클릭
- "Build APK" 워크플로우가 자동으로 실행됨 (몇 분 소요)
- 완료되면 해당 실행(run) 페이지 하단 **Artifacts** 섹션에서
  `game2048-debug-apk` 다운로드

### 4. 폰에 설치
- 다운로드한 zip을 풀면 `app-debug.apk`가 나옵니다.
- 폰으로 옮긴 뒤 실행 → "출처를 알 수 없는 앱 설치" 허용 후 설치하면 끝.

## 로컬에서 직접 빌드하고 싶다면 (Android Studio 있는 경우)
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android   # Android Studio가 열림 → Build > Build APK
```

## 참고
- 이건 디버그(debug) APK라 서명 없이 바로 설치 테스트용입니다.
- 앱 아이콘/이름을 바꾸려면 `capacitor.config.json`의 `appName`, `appId` 수정 후 다시 push하세요.
- 게임 로직/디자인 수정은 `www/index.html` 파일 하나만 고치면 됩니다.
