<script setup>
import { ref, computed } from 'vue'
import { 
  Download, 
  Plus, 
  Trash2, 
  Play, 
  CheckCircle2, 
  AlertCircle, 
  Loader2,
  ListVideo,
  ExternalLink
} from 'lucide-vue-next'
import VideoCard from './VideoCard.vue'

const linksInput = ref('')
const videos = ref([])
const isProcessing = ref(false)

const isValidInput = computed(() => {
  return linksInput.value.trim().length > 0
})

const parseLinks = () => {
  const rawLinks = linksInput.value.split('\n')
    .map(link => link.trim())
    .filter(link => link.includes('tiktok.com') && link.length > 10)
  
  const newVideos = rawLinks.map(url => ({
    id: Math.random().toString(36).substr(2, 9),
    url,
    status: 'pending', // pending, fetching, ready, error, downloading, done
    title: '',
    author: '',
    cover: '',
    downloadUrl: '',
    error: ''
  }))

  videos.value = [...newVideos, ...videos.value]
  linksInput.value = ''
  
  processQueue()
}

const processQueue = async () => {
  if (isProcessing.value) return
  isProcessing.value = true

  while (videos.value.some(v => v.status === 'pending')) {
    const video = videos.value.find(v => v.status === 'pending')
    if (!video) break

    video.status = 'fetching'
    try {
      const response = await fetch(`https://www.tikwm.com/api/?url=${encodeURIComponent(video.url)}`)
      const data = await response.json()
      
      if (data.code === 0) {
        video.title = data.data.title || 'TikTok Video'
        video.author = data.data.author.nickname
        video.cover = data.data.cover
        video.downloadUrl = data.data.play
        video.status = 'ready'
      } else {
        throw new Error(data.msg || 'Link không hợp lệ')
      }
    } catch (err) {
      video.status = 'error'
      video.error = err.message
    }
    
    // Đợi 1.5 giây giữa mỗi yêu cầu để tránh lỗi rate limit (1req/s)
    if (videos.value.some(v => v.status === 'pending')) {
      await new Promise(r => setTimeout(r, 1500))
    }
  }
  
  isProcessing.value = false
}

const removeVideo = (id) => {
  videos.value = videos.value.filter(v => v.id !== id)
}

const downloadAll = async () => {
  const readyVideos = videos.value.filter(v => v.status === 'ready')
  for (const video of readyVideos) {
    video.status = 'downloading'
    try {
      const response = await fetch(video.downloadUrl)
      const blob = await response.blob()
      const url = window.URL.createObjectURL(blob)
      const a = document.createElement('a')
      a.href = url
      a.download = `tiktok_${video.id}.mp4`
      document.body.appendChild(a)
      a.click()
      window.URL.revokeObjectURL(url)
      document.body.removeChild(a)
      video.status = 'done'
    } catch (err) {
      video.status = 'error'
      video.error = 'Tải về thất bại'
    }
    // Small delay to avoid browser blocking
    await new Promise(r => setTimeout(r, 800))
  }
}

const clearAll = () => {
  videos.value = []
}
</script>

<template>
  <div class="max-w-4xl mx-auto w-full">
    <!-- Input Section -->
    <div class="relative group mb-12">
      <div class="absolute -inset-1 bg-gradient-to-r from-indigo-500 to-purple-600 rounded-2xl blur opacity-10 group-focus-within:opacity-25 transition duration-500"></div>
      <div class="relative flex flex-col bg-white border border-slate-200 rounded-2xl p-6 shadow-xl">
        <div class="flex items-center gap-3 mb-4 text-indigo-600">
          <Plus :size="20" />
          <h2 class="font-bold uppercase tracking-wider text-sm">Thêm liên kết video</h2>
        </div>
        
        <textarea 
          v-model="linksInput"
          placeholder="Dán link TikTok vào đây (mỗi link một dòng)..."
          class="w-full h-32 bg-slate-50 border border-slate-100 rounded-xl p-4 text-slate-800 placeholder-slate-400 focus:outline-none focus:border-indigo-300 focus:bg-white transition-all resize-none mb-4"
        ></textarea>
        
        <div class="flex flex-col sm:flex-row justify-between items-center gap-4">
          <p class="text-xs text-slate-400 italic text-center sm:text-left">
            Hỗ trợ link video, link mobile, và dán nhiều link cùng lúc.
          </p>
          <button 
            @click="parseLinks"
            :disabled="!isValidInput"
            class="w-full sm:w-auto flex items-center justify-center gap-2 bg-indigo-600 hover:bg-indigo-700 disabled:opacity-50 disabled:cursor-not-allowed text-white px-8 py-3.5 rounded-xl font-bold transition-all hover:scale-[1.02] active:scale-95 shadow-lg shadow-indigo-200"
          >
            <span>Phân tích Link</span>
            <ListVideo :size="18" />
          </button>
        </div>
      </div>
    </div>

    <!-- Actions Bar -->
    <div v-if="videos.length" class="flex flex-col sm:flex-row justify-between items-center mb-6 px-2 gap-4">
      <div class="flex items-center justify-between w-full sm:w-auto gap-4">
        <h3 class="text-xl font-bold flex items-center gap-2 text-slate-800">
          Danh sách <span class="bg-indigo-50 px-2 py-0.5 rounded-lg text-indigo-600 text-sm font-mono">{{ videos.length }}</span>
        </h3>
        <button 
          @click="clearAll"
          class="text-xs text-slate-400 hover:text-red-500 flex items-center gap-1 transition-colors font-medium"
        >
          <Trash2 :size="14" /> Xóa tất cả
        </button>
      </div>

      <button 
        @click="downloadAll"
        v-if="videos.some(v => v.status === 'ready')"
        class="w-full sm:w-auto flex items-center justify-center gap-2 bg-slate-900 text-white px-6 py-3 rounded-full font-bold text-sm hover:bg-black transition-all hover:shadow-xl active:scale-95"
      >
        <Download :size="16" /> Tải về tất cả (HD)
      </button>
    </div>

    <!-- Videos List -->
    <div class="grid gap-4 mb-20">
      <TransitionGroup name="list">
        <VideoCard 
          v-for="video in videos" 
          :key="video.id" 
          :video="video"
          @remove="removeVideo(video.id)"
        />
      </TransitionGroup>
      
      <div v-if="!videos.length" class="text-center py-20 border-2 border-dashed border-slate-200 rounded-3xl bg-slate-50/50">
        <div class="inline-flex h-20 w-20 items-center justify-center rounded-full bg-white shadow-sm border border-slate-100 mb-6">
          <Download class="text-slate-300" :size="40" />
        </div>
        <p class="text-slate-400 font-medium">Chưa có video nào. Hãy dán link để bắt đầu!</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}
.list-enter-from {
  opacity: 0;
  transform: translateY(30px);
}
.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}
</style>
