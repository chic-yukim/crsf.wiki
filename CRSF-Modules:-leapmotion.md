# Leap Motion 모듈

## 설정 방법
### DynamicModuleConfiguration.xml
- `leapmotion.interface` 태그
  - service_type: `interploation` (기본값), `callback`
  - mode: `HMD` (기본값), `floor`

### DeviceConfiguration.xml
```xml
<motion>
    <inputinterface>LeapMotion</inputinterface>
    <outputinterface>Hands</outputinterface>
    <fps>90</fps>
    <joint>44</joint>
</motion>
```