<script setup>
import Downloader from './components/Downloader.vue'
import { Sparkles, HelpCircle, BookOpen, MousePointer2, Zap } from 'lucide-vue-next'

const steps = [
  {
    title: 'Dán liên kết',
    desc: 'Bóc tách 1 hoặc nhiều link TikTok (mỗi dòng 1 link) từ trình duyệt hoặc ứng dụng.',
    icon: MousePointer2,
    color: 'text-blue-500',
    bg: 'bg-blue-50'
  },
  {
    title: 'Phân tích dữ liệu',
    desc: 'Hệ thống sẽ tự động quét và lấy bản video HD không logo từ server TikTok.',
    icon: Zap,
    color: 'text-amber-500',
    bg: 'bg-amber-50'
  },
  {
    title: 'Tải về máy',
    desc: 'Nhấn nút Tải tất cả để lưu toàn bộ video về thư mục Downloads của bạn.',
    icon: BookOpen,
    color: 'text-green-500',
    bg: 'bg-green-50'
  }
]
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-900 selection:bg-indigo-100 selection:text-indigo-700">
    <main class="container mx-auto px-4 sm:px-6 py-10 md:py-20 max-w-5xl">
      <!-- Header Section -->
      <section class="text-center mb-16 relative">
        <div class="absolute top-0 left-1/2 -translate-x-1/2 w-64 h-64 bg-indigo-500/5 blur-[100px] pointer-events-none"></div>
        
        <div class="inline-flex items-center gap-2 rounded-full border border-indigo-100 bg-white px-4 py-1.5 mb-6 shadow-sm">
          <Sparkles :size="14" class="text-indigo-600" />
          <span class="text-xs font-bold text-indigo-600 uppercase tracking-widest">Premium TikTok Downloader</span>
        </div>
        
        <h1 class="text-3xl sm:text-4xl md:text-6xl font-black mb-6 tracking-tight text-slate-900 leading-tight">
          Tải Video TikTok <br />
          <span class="bg-gradient-to-r from-indigo-600 to-violet-600 bg-clip-text text-transparent italic">
            Hàng Loạt Không Logo
          </span>
        </h1>
        
        <p class="text-slate-500 max-w-2xl mx-auto text-lg leading-relaxed">
          Giải pháp nhanh chóng và chuyên nghiệp để tải video TikTok chất lượng cao. 
          Hoàn toàn miễn phí, không watermark, không cần cài đặt.
        </p>
      </section>

      <!-- Guide Section -->
      <section class="grid md:grid-cols-3 gap-6 mb-16">
        <div v-for="step in steps" :key="step.title" 
          class="bg-white p-6 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
          <div :class="[step.bg, step.color, 'w-12 h-12 rounded-xl flex items-center justify-center mb-4 transition-transform hover:scale-110']">
            <component :is="step.icon" :size="24" />
          </div>
          <h3 class="font-bold text-lg mb-2 text-slate-800">{{ step.title }}</h3>
          <p class="text-slate-500 text-sm leading-relaxed">{{ step.desc }}</p>
        </div>
      </section>

      <!-- Downloader Component -->
      <Downloader />

    </main>
    
    <footer class="border-t border-slate-100 py-12 text-center text-slate-400 bg-white">
      <div class="container mx-auto px-6">
        <div class="flex flex-col md:flex-row justify-between items-center gap-6">
          <div class="flex items-center gap-2">
            <div class="h-8 w-8 rounded-lg bg-indigo-600 flex items-center justify-center text-sm font-bold text-white shadow-lg shadow-indigo-200">
              V
            </div>
            <span class="font-bold text-slate-800">TikTok Tool v1.2</span>
          </div>
          
          <p class="text-sm">© 2026 Premium Tool. Professional Video Solution.</p>
          
          <div class="flex gap-6 text-xs font-medium text-slate-500">
            <a href="#" class="hover:text-indigo-600 transition-colors">Hướng dẫn chi tiết</a>
            <a href="#" class="hover:text-indigo-600 transition-colors">Điều khoản</a>
            <a href="#" class="hover:text-indigo-600 transition-colors">Liên hệ</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Smooth global scrollbar */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-track {
  background: #f8fafc;
}
::-webkit-scrollbar-thumb {
  background: #e2e8f0;
  border-radius: 10px;
}
::-webkit-scrollbar-thumb:hover {
  background: #cbd5e1;
}

body {
  overflow-x: hidden;
  background-color: #f8fafc;
}
</style>
