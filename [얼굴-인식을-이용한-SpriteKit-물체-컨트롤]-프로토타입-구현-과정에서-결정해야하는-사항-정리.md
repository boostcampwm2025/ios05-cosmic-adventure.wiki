### 1. 동작 case 정의

```swift
public enum FaceGestureType: Equatable {
    case jump                   // 뽀뽀
    case superJump              // 볼에 바람 넣기
    case move(MoveDirect)       // 고개 갸웃
    case none                   // 기본 상태
}

public enum MoveDirect {
    case left
    case right
}
```

### 2. ARSession 설정

**조명 추적 비활성화**

```swift
configuration.isLightEstimationEnabled = false
```

- 실제 환경의 조명 조건을 분석하고 추정하는 기능을 제어

<aside>

**조명 감도는 언제 사용되나요?**

1. **AR 콘텐츠의 자연스러운 통합**
    - 어두운 방 → 가상 객체도 어둡게
    - 밝은 방 → 가상 객체도 밝게
    - 따뜻한 조명 → 가상 객체도 따뜻한 색감
2. 그림자 및 반사 처리
    - 실제 조명 방향에 맞춰 그림자 생성
    - 금속/유리 재질의 반사 표현
</aside>

→ 우리 게임에서는 불필요하다고 판단

### 3. SpriteKit을 사용해 게임 화면 구성

**중력 구성**

```swift
physicsWorld.gravity = CGVector(dx: 0, dy: -9.8)
physicsWorld.contactDelegate = self     // 충돌 이벤트를 받겠다는 의미
```

```swift
// 물리 바디 설정
player.physicsBody = SKPhysicsBody(rectangleOf: player.size)
player.physicsBody?.isDynamic = true  // 중력/힘 영향 받음
player.physicsBody?.categoryBitMask = 1  // 충돌 카테고리
player.physicsBody?.contactTestBitMask = 2  // 바닥과 충돌 감지
player.physicsBody?.restitution = 0.2  // 탄성 (약간 튕김)
player.physicsBody?.friction = 0.5  // 마찰력
```

### 4. 상수값 정의

- 왼쪽, 오른쪽 갸웃 인식 정도: 고개 가만히 있을 때 움직이지 않는 갸웃 범위
- 왼쪽, 오른쪽 이동 속도
- 일반 점프 정도
- 슈퍼 점프 정도

```swift
/// 동작 설정
static public let normalJumpImpulse: CGFloat = 100
static public let superJumpImpulse: CGFloat = 150
static public let moveSpeed: CGFloat = 200

/// 플레이어 설정
static public let gravity: CGFloat = 9.8
static public let playerRestitution: CGFloat = 0.2
static public let playerFriction: CGFloat = 0.5

/// 인식 감도
static public let jumpThreshold: Float = 0.5
static public let superJumpThreshold: Float = 0.6
static public let tiltThreshold: Float = 0.4
```

### 5. 고개 정중앙에 있을 때 멈추기

- 피로함 ..
- 일시 중지 버튼이 필요할까?
- 구현 가능하다면 불필요

### 6. 게임 카메라 위치

- 플레이어가 항상 중심에 오도록 한다?
- 플레이어가 블록에서 떨어졌을 때
    - 예를 들어 블록 5에서 블록 3으로 떨어졌을 때 게임 종료는 아니지만 카메라 이동이 필요하다고 생각
    - 어차피 괴물에 닿으면 게임 종료니까 불필요한가?

### 7. 게임 종료 조건

- 바닥에 닿으면 게임 종료
- 단 벽돌을 1회 이상 밟은 후 바닥에 닿아야 종료
- 또는 처음부터 벽돌 위에서 시작

### 8. 게임 시작 시 바닥 설정

- 처음에는 일반적인 바닥에서 시작
- 한 번 벽돌에 올라선 이후부터는 바닥이 아닌 괴물이 하단에 있어야 함

### 9. 벽돌 충돌 관리

- 1번 벽돌에서 2번 벽돌로 점프할 때 바로 위에 있는 3번 벽돌과 충돌을 무시해야함.

⇒ 홀수 벽돌끼리 충돌 인식 X하도록 구현?