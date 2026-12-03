<template>
  <div id="target">
    <table class="type09">
      <thead>
        <tr>
          <th scope="cols">役職</th>
          <th scope="cols">名前</th>
          <th scope="cols">よみ</th>
          <th scope="cols">電話番号</th>
          <th scope="cols">種別</th>
        </tr>
      </thead>
      <tbody>
        <tr v-if="status === 'pending'">
          <td colspan="5">
            <LoadingIndicator/>
          </td>
        </tr>
        <tr v-for="(row, index) in rows" v-else :key="index">
          <th scope="row">{{ row.rank }}</th>
          <td>{{ row.name }}</td>
          <td>{{ row.name_hira }}</td>
          <td>{{ row.number }}</td>
          <td>{{ row.type }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import LoadingIndicator from '@/components/LoadingIndicator'

const runtimeConfig = useRuntimeConfig()
const getData = async () => {
  const base = runtimeConfig.public.backendApi
  if (!base) return []
  try {
    const response = await fetch(`${base}?type=address`)
    if (!response.ok) return []
    const json = await response.json()
    return Array.isArray(json) ? json : []
  } catch {
    return []
  }
}

const { data: rows, status } = useAsyncData('address', getData, { lazy: true, default: () => [] })
</script>

<style>
#target{
  width: 70%;
  margin-left: auto;
  margin-right: auto;
}

table.type09 {
  border-collapse: collapse;
  text-align: center;
  line-height: 1.5;
  word-break: keep-all;
  font-size: 1.5vw;
}
table.type09 thead th {
  padding: 10px;
  font-weight: bold;
  vertical-align: top;
  color: #005600;
  border-bottom: 3px solid #008000;
}
table.type09 tbody th {
  width: 150px;
  padding: 10px;
  font-weight: bold;
  vertical-align: top;
  border-bottom: 1px solid #ccc;
  background: #f3f7f3;
}
table.type09 td {
  width: 350px;
  padding: 10px;
  vertical-align: top;
  border-bottom: 1px solid #ccc;
}
</style>
