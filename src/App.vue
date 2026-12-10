<template>
  <router-view />
  <GitHubSourceLink />
</template>

<script setup>
import GitHubSourceLink from './components/GitHubSourceLink.vue'
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html,
body {
  width: 100%;
  height: 100%;
  overflow: hidden;
}

#app {
  width: 100%;
  height: 100%;
}
</style>
