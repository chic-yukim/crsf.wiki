# Pinhole Camera 모듈

## 설정 방법
### DynamicModuleConfiguration
- `input_image_memory_object` 태그: Image Memory Object 이름 추가
- `parameter_filepath`: **파라미터 파일 사용 시** 파라미터 파일의 경로
  - 파라미터 파일 미사용 시에는 파라미터 파일에 필요한 태그들을 `<left>` 태그와 `<right>` 태그에 추가해주면 됩니다.
- `left`, `right`: 왼쪽/오른쪽 카메라 속성
  - `name`: 카메라 이름
- `enable_undistortion`: Undistortion 기능 활성화 여부

#### 예시
```xml
<pinhole_camera>
    <stereo_camera>
        <input_image_memory_object>vst_image</input_image_memory_object>
        <parameter_filepath>resources/chic_cam/LHR-00000000/cameraParameter.xml</parameter_filepath>
        <left>
            <name>vstcamera</name>
        </left>
        <right>
            <name>vstcamera2</name>
        </right>
        <enable_undistortion>true</enable_undistortion>
    </stereo_camera>
</pinhole_camera>
```