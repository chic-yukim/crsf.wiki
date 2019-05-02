# Leap Motion 모듈

## 설정 방법
- `DynamicModuleConfiguration.xml` 파일을 실험하는 기기에 맞게 수정
  - `leapmotion.interface` 태그
    - service_type: `interploation` (기본값), `callback`
    - mode: `HMD` (기본값), `floor`
- `DeviceConfiguration.xml` 파일 설정
  ```xml
  <motion>
      <inputinterface>LeapMotion</inputinterface>
      <outputinterface>Hands</outputinterface>
      <fps>90</fps>
      <joint>44</joint>
  </motion>
  ```