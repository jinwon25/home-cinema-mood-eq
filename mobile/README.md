# Mood EQ Mobile

React Native CLI로 만든 홈 시네마 앱입니다. 영상의 감정 분석과 EQ 처리는 [백엔드](../backend/README.md)가 맡고, 앱은 처리 상태를 표시한 뒤 원본과 EQ 적용본을 내려받아 비교 재생합니다. 스피커 배치에는 방을 스캔하는 [iOS RoomScanner](src/native/README.md)를 사용합니다.

## 사전 요구사항 (환경 셋업)

### 공통
- Node.js 18 이상
- npm 또는 yarn

### Android 개발용
- JDK 17
- Android Studio + Android SDK (API Level 33 이상)
- Android 에뮬레이터 또는 실기기
- `ANDROID_HOME` 환경 변수 설정:
  ```bash
  export ANDROID_HOME=$HOME/Library/Android/sdk
  export PATH=$PATH:$ANDROID_HOME/emulator
  export PATH=$PATH:$ANDROID_HOME/platform-tools
  ```

### iOS 개발용 (Mac만)
- Xcode 최신 버전
- CocoaPods
- iOS Simulator

**공식 가이드**: https://reactnative.dev/docs/environment-setup (React Native CLI Quickstart 탭)

## React Native 버전 및 Architecture 결정

- **React Native 0.74.x 고정**
- **New architecture (Fabric/TurboModules) 비활성화**

이유: 서드파티 라이브러리(`react-native-document-picker`, `react-native-video`, `react-native-fs`) 호환성 보장 + 학사 일정에서 native 빌드 이슈 회피.

## 설치 방법

```bash
cd mobile
npm install
cd ios && pod install && cd ..    # Mac만
```

## 백엔드 URL 설정

[앱 연결 설정](src/constants/config.ts)의 `BACKEND_MODE` 기본값은 `local`이고 포트는 `8000`입니다.

- **Android 에뮬레이터**는 `10.0.2.2`로 호스트에 접속합니다.
- **iOS**는 Metro 호스트를 자동으로 찾습니다. 감지하지 못하면 `FALLBACK_LOCAL_IP`를 쓰므로 이 값을 서버를 실행하는 컴퓨터의 LAN IP에 맞춥니다.
- **원격 서버**에 연결하려면 `REMOTE_BACKEND_URL`을 서버 주소로 바꾸고 `BACKEND_MODE`를 `remote`로 설정한 뒤 앱을 다시 빌드합니다.

## 실행 방법

```bash
npx react-native start                # 터미널 1: Metro bundler
npx react-native run-android          # 터미널 2 (또는 run-ios)
```

## 영상 업로드와 비교 재생

1. 홈에서 영상을 올리면 앱이 분석 화면에서 서버의 진행 상태를 확인합니다.
2. 처리가 끝나면 재생 화면으로 이동해 원본과 EQ 적용본을 차례로 내려받습니다. A/B 토글을 눌러 같은 장면을 비교합니다.
3. 재생 화면에서 영상을 삭제하면 서버의 job과 기기에 받은 파일을 함께 제거합니다.

개발 중 다운로드 동작만 확인할 때는 백엔드의 `DEV_FAKE_PROCESSED=true` 설정으로 원본을 처리본 대신 받을 수 있습니다. 이때는 A/B 토글의 두 음원이 같습니다. 이 설정은 백엔드의 작업 상태를 `completed`로 바꾸지는 않습니다.

## 로컬 저장 공간 관리

앱은 다운로드한 영상을 `{DocumentDirectoryPath}/jobs/{id}/`에 저장합니다. 한 영상당 약 원본 크기의 2배가 필요합니다 (original + processed).

향후 확장: HomeScreen에 로컬 저장 job 목록 + 일괄 정리 기능 추가 예정.

## 자주 발생하는 문제와 해결

### Metro bundler 캐시 문제
```bash
npx react-native start --reset-cache
```

### iOS pod install 실패
```bash
cd ios
pod deintegrate
pod install --repo-update
cd ..
```

### Android 빌드 실패 (Gradle)
```bash
cd android
./gradlew clean
cd ..
```

### `react-native-document-picker` iOS 파일 접근 실패
- v9+ API 사용 확인: `import DocumentPicker, { types } from 'react-native-document-picker'`
- `types.video` 사용 (`DocumentPicker.types.video` 아님)
- `copyTo: 'cachesDirectory'` 옵션 확인
- FormData에 `result.fileCopyUri` 사용 (iOS)

### `react-native-video` 재생 실패
- iOS: `pod install` 재실행
- Android: `gradle.properties`의 `newArchEnabled=false` 확인
- 로컬 파일 경로가 `file://` 스킴으로 시작하는지 확인

### `react-native-fs` 다운로드 실패
- iOS: Info.plist의 `NSAppTransportSecurity` 설정 확인 (개발 시 localhost HTTP 허용)
- Android: `AndroidManifest.xml`의 `android:usesCleartextTraffic="true"` 확인

### HTTP cleartext 이슈 (개발 환경)
- 개발 서버가 HTTP이므로 Android/iOS 모두 기본적으로 차단될 수 있음
- Android: `android/app/src/main/AndroidManifest.xml`의 `<application>`에 `android:usesCleartextTraffic="true"` (이미 설정됨)
- iOS: `ios/MoodEQ/Info.plist`에 `NSAllowsArbitraryLoads` 추가 필요 시
- **운영 배포 시 반드시 HTTPS + 설정 제거**

### New architecture 빌드 오류
- `gradle.properties`의 `newArchEnabled=false` 확인
- iOS Podfile에 `:fabric_enabled => true`가 있다면 제거 또는 false
- `cd ios && pod deintegrate && pod install` 후 재빌드
