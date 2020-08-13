# FFAVPlayer
A media player for iOS based on Flipflop sdk

## 요구사항
* iOS 11.0+
* Xcode 11+
* Swift 4.2+

## 설치
### CocoaPods
    target ‘YourProject’ do
        use_frameworks!

        # Pods for FlipFlopSDK
        pod 'FlipFlopSDK',  '0.0.22' 
    
    end
### 권한 설정
아래 권한들을 info.plist에 입력해주세요
    
    Privacy - Bluetooth Always Usage Description
    Privacy - Camera Usage Description
    Privacy - Microphone Usage Description

### 빌드 설정
    Build Settings > Build Options > Enable Bitcode 옵션을 No로 설정
    
## 사용법
### 라이브러리 초기화

https://wwww.flipflop.tv 에서 발급받은 appKey 와 appSecret을 입력해주세요

```swift
// Initialize SDK
FlipFlop.initialize(appKey: APP_KEY, appSecret: APP_SECRET)
```

### 라이브러리 인증

중복되지 않은 userID를 입력하세요. 
userName과 avatarProfileURL은 선택사항입니다.
인증에 성공하게 되면 사용할 수 있는 라이브러리 인스턴스를 반환합니다.

```swift
FlipFlop.authentication(userID: USER_ID, userName: USER_NAME, avatarProfileURL: AVATAR_PROFILE_URL) { (result) in
    switch result {
    case .failure(let error):
        // error
    case .success(let sdk):
        // success result is flipflop instance
    }
}
```

### 비디오 재생
prepare 호출 후 delegate에서 onPrepared callback을 받으면  player.start()로 비디오 재생
```swift
let player = sdk.getAVPlayer("media data source url")
player.delegate = self
player.prepare(view: self.view)
```
```swift
func onPrepared(player: Player) {
    player.start()
}
```
### Player Delegate
```swift
@objc public protocol PlayerDelegate: class {
    /// FFPlayer prepared
    @objc func onPrepared(player: Player)
    /// FFPlayer paused
    @objc func onPaused(player: Player)
    /// FFPlayer resumed after pause
    @objc func onResumed(player: Player)
    /// FFPlayer started
    @objc func onStarted(player: Player)
    /// FFPlayer stopped
    @objc func onStopped(player: Player)
    /// FFPlayer playback completed
    @objc func onCompleted(player: Player)
    /// FFPlayer seek completed
    @objc func onSeekCompleted(player: Player, percent: Double, mSec: UInt64)
    /// FFPlayer error occured
    @objc func onError(player: Player, error: PlayerError)
    /// FFPlayer playback download updated
    @objc func onPlaybackDownloadUpdated(player: Player, percent: Double)
    /// FFPlayer playback progress updated
    @objc func onProgressUpdated(player: Player, percent: Double, mSec: UInt64)
    /// FFPlayer playback bufferring started
    @objc func onBufferingStarted(player: Player)
    /// FFPlayer playback bufferring ended
    @objc func onBufferingEnded(player: Player)
    @objc func onVideoResolutionSize(player: Player, size: CGSize)
}
```
### 음소거
```swift
player.isMute = true (default: false)
```

### 비디오 반복

```swift
player.repeat = true (default: true)
```

### 비디오 총 재생시간
초단위
```swift
let duration = player.duration
```

### 일시 정지 및 다시 재생
```swift
// 일시정지
player.pause()
// 다시 재생
player.resume()
```
### 중지
플레이어 중지
```swift
player.stop()
```
### 초기화
플레이어 리소스를 해제한다. 반드시 viewcontroller 나갈때 해제 해야함
```swift
player.reset()
```

### 검색
플레이어 seek
```swift
player.seekTo(percent: 0.5) // 전체의 50퍼센트로 seek

player.seekTo(mSec: 1000) // 1초 재생시간으로 seek
```
### 비디오 화면 비율
```swift
player.videoGravity = .resizeAspectFill (default)

player.videoGravity = .resize 

player.videoGravity = .resizeAspect 
```
