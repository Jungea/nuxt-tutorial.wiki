# Components
- 재사용 가능한 사용자 인터페이스
- ex) 버튼, 메뉴
- `components/`에 생성된 component는 auto-imported

# Pages
- 특정 경로
- `pages/`
```
pages/index.vue
-> http://localhost:3000
pages/about.vue
-> http://localhost:3000/about
```

# Layouts
- 페이지의 공통 사용자 인터페이스(Header, Footer)를 포함하는 페이지 주변 wrapper
- `layouts/`
- 단일 레이아웃만 있는 경우 app.vue 를 사용하는 것이 좋다.
```vue
<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
```

## 기본 레이아웃
- `layouts/default.vue`
- `<slot />` : 레이아웃 내용 루트 요소

## 다른 레이아웃 설정
- 해당 페이지 기본 레이아웃 재정의 (definePageMeta)
```
# pages/index.vue
<script>
definePageMeta({
  layout: "custom",
});
</script>
```
- 동적으로 레이아웃 변경 (setPageLayout)
```
<script setup>
function changeCustomLayout () {
  setPageLayout('custom')
}
</script>
```
- 페이지별로 레이아웃 재정의 (`<NuxtLayout>`, layout: false)
```
<template>
  <div>
    <NuxtLayout name="custom">
      The rest of the page
    </NuxtLayout>
  </div>
</template>
<script setup>
definePageMeta({
  layout: false,
});
</script>
```

