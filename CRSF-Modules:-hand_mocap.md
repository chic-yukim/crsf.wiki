# CHIC 핸드모캡 모듈

## 설정 방법
### DynamicModuleConfiguration.xml
- `hand_mocap.interface` 태그
  - commode: `ble` (기본값), `serial`
  - mode: `left`, `right` 또는 `both`
  - port: `commode` 가 `serial` 일 경우에만 작동하며, `COM7` 과 같이 COM 포트 이름을 추가

    ![com-port-image](https://user-images.githubusercontent.com/937305/56501079-71a1f180-6548-11e9-9823-f7dba82b714d.png)

  - mech: Hand MoCAP 장비 번호. 예를 들면, `R03`

### DeviceConfiguration.xml
```xml
<motion>
    <inputinterface>Hand_MoCAP</inputinterface>
    <outputinterface>MoCAPHands</outputinterface>
    <fps>90</fps>
    <joint>24</joint>
</motion>
```