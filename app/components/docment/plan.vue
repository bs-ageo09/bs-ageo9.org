<template>
  <div id="plan">
    <h3>年間計画書</h3>
    <LoadingIndicator v-if="status === 'pending'"/>
    <div v-for="doc in docs" v-else :key="doc.name">
      <p>
        <a :href=doc.link>{{ doc.name }}</a>
      </p>
    </div>
  </div>
</template>

<script setup>
import LoadingIndicator from '@/components/LoadingIndicator'

const runtimeConfig = useRuntimeConfig()
const getData = async (key) => {
  const base = runtimeConfig.public.backendApi
  if (!base) return ''
  try {
    const response = await fetch(`${base}?type=other&key=${key}`)
    if (!response.ok) return ''
    const json = await response.json()
    return json?.val ?? ''
  } catch {
    return ''
  }
}

const { data: docs, status } = useAsyncData('plan-docs', async () => {
  const response = await Promise.all([
    getData('plan_vbs'),
    getData('plan_cs'),
    getData('plan_bs'),
    getData('plan_vs'),
  ])
  return [
    { name: 'ビーバー隊', link: response[0] },
    { name: 'カブ隊', link: response[1] },
    { name: 'ボーイ隊', link: response[2] },
    { name: 'ベンチャー隊', link: response[3] }
  ]
}, { lazy: true, default: () => [] })
</script>

<style>
#plan h2{
  font-size: 30px;
  border-left: 5px solid #006400;
  padding: 5px;
}

#plan h3{
  border-bottom: 1px solid #006400;
  margin-left: 5px;
  padding-left: 5px;
  width: 60vw;
}

#plan h4{
  background-color: red;
}

#plan p{
  margin-left: 20px;
  margin-right: 10vw;
}

#plan h4{
  margin-left: 20px;
}

#plan a:link{
  color: #008000;
}
#plan a:visited{
  color: #556b2f;
}

#plan ul li{
  list-style-type: none;
}
</style>
