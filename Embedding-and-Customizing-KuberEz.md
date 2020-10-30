## To embed kuberEz in your product, just import the vue component from npm and use the tag:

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

## How to add new component

You can find examples of Kubernetes object models in https://github.com/uengine-oss/kuber-ez/blob/master/src/components/designer/k8s-modeling/element.
Create a new copy of element and property panel component for the K8S object kind (e.g. Deployment.vue and DeploymentPropertyPanel.vue), and place them in the above folder.
Then add the component to the 'elementTypes' array of https://github.com/uengine-oss/kuber-ez/blob/master/src/components/designer/k8s-modeling/KubeModeler.vue file.
