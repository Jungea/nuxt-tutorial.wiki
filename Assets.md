## public/

- 애플리케이션 URL에서 공개적으로 사용 가능한 정적 자산
- `public/` 폴더의 파일은 `/` 경로로 접근

```html
<!-- public/img/myimage.png -->
<img src="/img/myimage.png" alt="public image" />
```

## asserts/

- 빌드도구가 성능 또는 캐싱 목적으로 원본파일을 변환
- 정적 URL을 제공하지 않음
```html
<!-- assets/img/myimage.png -->
<img src="~/assets/img/myimage.png" alt="assets image" />
```