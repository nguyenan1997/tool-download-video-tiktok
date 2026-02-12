<script setup>
import { 
  Download, 
  Trash2, 
  CheckCircle2, 
  AlertCircle, 
  Loader2,
  User,
  ExternalLink
} from 'lucide-vue-next'

const props = defineProps({
  video: Object
})

const emit = defineEmits(['remove'])

const downloadSingle = async () => {
  if (props.video.status !== 'ready') return
  
  const originalStatus = props.video.status
  props.video.status = 'downloading'
  
  try {
    const response = await fetch(props.video.downloadUrl)
    const blob = await response.blob()
    const url = window.URL.createObjectURL(blob)
    const a = document.createElement('a')
    a.href = url
    a.download = `tiktok_${props.video.id}.mp4`
    document.body.appendChild(a)
    a.click()
    window.URL.revokeObjectURL(url)
    document.body.removeChild(a)
    props.video.status = 'done'
  } catch (err) {
    props.video.status = 'error'
    props.video.error = 'Tải về thất bại'
  }
}
</script>

<template>
  <div class="group relative overflow-hidden flex items-center gap-3 sm:gap-6 bg-white border border-slate-200/60 p-3 sm:p-4 rounded-2xl hover:border-indigo-200 hover:shadow-xl transition-all duration-300">
    <!-- Thumbnail -->
    <div class="relative h-20 w-20 sm:h-24 sm:w-24 flex-shrink-0 overflow-hidden rounded-xl bg-slate-100 shadow-inner">
      <img 
        v-if="video.cover" 
        :src="video.cover" 
        class="h-full w-full object-cover group-hover:scale-110 transition-transform duration-500" 
      />
      <div v-else class="flex h-full w-full items-center justify-center bg-slate-50">
        <Loader2 v-if="video.status === 'fetching'" class="animate-spin text-indigo-500" :size="24" />
        <AlertCircle v-else-if="video.status === 'error'" class="text-red-500" :size="24" />
        <div v-else class="h-10 w-10 bg-slate-200/50 rounded-lg"></div>
      </div>
      
      <!-- Status Overlay -->
      <div v-if="video.status === 'done'" class="absolute inset-0 bg-green-500/10 backdrop-blur-[1px] flex items-center justify-center">
        <CheckCircle2 class="text-green-600" :size="32" />
      </div>
    </div>

    <!-- Info -->
    <div class="flex-grow min-w-0">
      <div class="flex items-center gap-2 mb-1">
        <span 
          v-if="video.status === 'fetching'" 
          class="text-[10px] font-bold uppercase tracking-wider bg-blue-50 text-blue-600 px-2 py-0.5 rounded-full"
        >
          Đang xử lý
        </span>
        <span 
          v-if="video.status === 'error'" 
          class="text-[10px] font-bold uppercase tracking-wider bg-red-50 text-red-600 px-2 py-0.5 rounded-full"
        >
          Lỗi
        </span>
        <span 
          v-if="video.status === 'downloading'" 
          class="text-[10px] font-bold uppercase tracking-wider bg-amber-50 text-amber-600 px-2 py-0.5 rounded-full animate-pulse"
        >
          Đang tải
        </span>
      </div>

      <h4 class="font-bold text-slate-800 truncate mb-1" :title="video.title || video.url">
        {{ video.title || (video.status === 'fetching' ? 'Đang lấy thông tin...' : video.url) }}
      </h4>
      
      <div class="flex items-center gap-4 text-xs text-slate-400">
        <div class="flex items-center gap-1">
          <User :size="12" />
          <span class="truncate max-w-[120px]">{{ video.author || 'TikTok User' }}</span>
        </div>
        <a :href="video.url" target="_blank" class="flex items-center gap-1 hover:text-indigo-600 transition-colors font-medium">
          <ExternalLink :size="12" /> Xem gốc
        </a>
      </div>
      
      <p v-if="video.error" class="text-[10px] text-red-500 mt-2 italic font-medium">{{ video.error }}</p>
    </div>

    <!-- Actions -->
    <div class="flex items-center gap-2 pr-2">
      <button 
        v-if="video.status === 'ready'"
        @click="downloadSingle"
        class="h-9 w-9 sm:h-10 sm:w-10 flex items-center justify-center rounded-full bg-indigo-50 text-indigo-600 hover:bg-indigo-600 hover:text-white transition-all transform hover:scale-110 active:scale-95"
        title="Tải video này"
      >
        <Download :size="18" />
      </button>
      
      <button 
        @click="emit('remove')"
        class="h-9 w-9 sm:h-10 sm:w-10 flex items-center justify-center rounded-full bg-slate-50 text-slate-400 hover:bg-red-50 hover:text-red-500 transition-all sm:opacity-0 group-hover:opacity-100"
        title="Xóa"
      >
        <Trash2 :size="18" />
      </button>
    </div>
  </div>
</template>
