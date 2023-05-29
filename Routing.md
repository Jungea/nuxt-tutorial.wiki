## Pages

```
pages/
--| about.vue
--| posts/
----| [id].vue
```

## Navigation

```html
<NuxtLink to="/about">About</NuxtLink>
<NuxtLink to="/posts/1">Post 1</NuxtLink>
<NuxtLink to="/posts/2">Post 2</NuxtLink>
```

## Route Parameters
```html
<!-- /posts/1 -->

<script setup>
const route = useRoute()
console.log(route.params.id) // 1 
</script>
```