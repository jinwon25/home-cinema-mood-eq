# Native Modules

## RoomScanner (iOS 전용)

iOS RoomPlan API를 React Native에서 사용하기 위한 브릿지.

### 요구사항
- iOS 16.0 이상
- LiDAR 탑재 디바이스 (iPhone 12 Pro 이상의 Pro 모델, iPad Pro 2020+)

### 네이티브 파일과 빌드 설정

[RoomScanner.swift](../../ios/RoomScanner.swift), [RoomScanViewController.swift](../../ios/RoomScanViewController.swift), [RoomScanner.m](../../ios/RoomScanner.m)은 `mobile/ios/`에 있습니다. [Xcode 프로젝트](../../ios/MoodEQ.xcodeproj/project.pbxproj)에서 세 파일과 RoomPlan 프레임워크를 등록하고 `MoodEQ/MoodEQ-Bridging-Header.h`를 지정합니다. 앱 타깃의 최소 iOS 버전은 16.6입니다.

[Xcode 설정과 실기기 테스트](../../PHASE1_SETUP.md)에서 타깃 등록 여부, 서명 설정, 지원 기기의 스캔 동작을 확인할 수 있습니다.

### 사용법

```typescript
import { isRoomScanSupported, startRoomScan } from './RoomScanner';

const supported = await isRoomScanSupported();
if (supported) {
  const room = await startRoomScan();
  console.log(room.objects); // [{ category: 'sofa', dimensions: [...] }, ...]
}
```
