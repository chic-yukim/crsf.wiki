# CHIC Video See Through 모듈

## 설정 방법
### DynamicModuleConfiguration
- `flip_y`: Vertical flip 활성화 여부
- `use_valid_vst_depth`: CRSF 의 Object 중에서 VST 카메라에 보여지는 물체에 대해서만 MR 처리
- `cameras`: 왼쪽/오른쪽 카메라 이름

### 예시
#### Vive (single) Camera
```xml
<video_see_through>
    <flip_y>true</flip_y>
    <use_valid_vst_depth>false</use_valid_vst_depth>
    <remove_occlusion>true</remove_occlusion>
    <cameras>
        <path>vstcamera</path>
    </cameras>
</video_see_through>
```

#### Stereo Camera
```xml
<video_see_through>
    <flip_y>false</flip_y>
    <use_valid_vst_depth>false</use_valid_vst_depth>
    <remove_occlusion>false</remove_occlusion>
    <cameras>
        <path>vstcamera</path>
        <path>vstcamera2</path>
    </cameras>
</video_see_through>
```