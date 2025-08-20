<template>
  <div v-loading.fullscreen.lock="loading">
    <!-- Error -->
    <el-alert
      v-if="errorMessage"
      type="error"
      show-icon
      :closable="false"
      :title="errorMessage"
      style="margin-bottom: 10px"
    />

    <!-- HTML Table -->
    <el-card v-else>
      <el-scrollbar>
        <div v-html="htmlResponse"></div>
      </el-scrollbar>
    </el-card>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import axios from 'axios'

const LAPASS_API_URL = import.meta.env.VITE_LAPASS_API_URL
const errorMessage = ref('')
const htmlResponse = ref('')
const loading = ref(false)

const fetchLapassData = async () => {
  loading.value = true
  errorMessage.value = ''
  htmlResponse.value = ''

  const xmlBody = `
<message>
    <content>LAPASS Outgoing Transacrion</content>
    <sqlStatement>select * from outgoing_transaction_lapass</sqlStatement>
    <option></option>
</message>`.trim()

  try {
    const res = await axios.post(`${LAPASS_API_URL}/GetDataAsHTML/STP`, xmlBody, {
      headers: { 'Content-Type': 'application/xml' },
    })

    if (typeof res.data === 'string' && res.data.includes('<errorDesc>')) {
      const parser = new DOMParser()
      const xmlDoc = parser.parseFromString(res.data, 'application/xml')
      errorMessage.value =
        xmlDoc.getElementsByTagName('errorDesc')[0]?.textContent || 'Unknown error'
    } else {
      htmlResponse.value = res.data      
    }
  } catch (err) {
    errorMessage.value = `Request failed: ${err.message}`
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchLapassData()
})
</script>

<style scoped>
td {
  max-width: 200px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  cursor: pointer;
}

td.expanded {
  white-space: normal;
  overflow: visible;
  text-overflow: clip;
}
</style>
