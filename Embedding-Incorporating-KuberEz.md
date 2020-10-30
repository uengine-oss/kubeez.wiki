To embed kuberEz in your product, just import the vue component from npm and use the tag:

```javascript
<template>
    <div id="app">
        <kube-designer style="width: 50%" />
    </div>
</template>

<script>

import KuberEz from 'kuber-ez/src/main'
Vue.use(KuberEz)

export default {
    name: 'App'
}
</script>

```