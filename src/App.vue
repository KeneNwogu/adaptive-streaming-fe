<script setup lang="ts">
import { onMounted, ref } from 'vue';
import Hls from 'hls.js';

const isPlaying = ref(false);

const videoRef = ref<HTMLVideoElement | null>(null);
const liveStreamHandler = new Hls();
const availableQuality = ref<Hls.Level[]>([]);

onMounted(() => {
  liveStreamHandler.loadSource('http://localhost:4000/hls/test_325833af62c64d9a_master.m3u8');
  liveStreamHandler.attachMedia(videoRef.value!);

  liveStreamHandler.on(Hls.Events.MANIFEST_PARSED,function() {
    // videoRef.value!.play();
    liveStreamHandler.levels.forEach(l => console.log(l))
    availableQuality.value = liveStreamHandler.levels;
  });
});

const togglePlay = () => {
  if (videoRef.value) {
    if (isPlaying.value) {
      videoRef.value.pause();
    } else {
      videoRef.value.play();
    }
    isPlaying.value = !isPlaying.value;
  }
};

const setQuality = (level: number) => {
  liveStreamHandler.currentLevel = level;
};
</script>

<template>
  <div class="min-h-screen bg-[#202124] flex text-white">
    <div class="w-1/2 bg-black flex items-center justify-center">
      <video 
        ref="videoRef" class="w-full h-auto object-cover"
        alt="video"
        poster="https://placehold.co/1280x720/000000/FFFFFF?text=Loading+Video..."
        @click="togglePlay"
      />
      <button
        v-if="!isPlaying"
        @click="togglePlay"
        class="absolute bg-white bg-opacity-75 rounded-full p-4 hover:bg-opacity-100 transition-opacity cursor-pointer"
      >
        <svg class="w-12 h-12 text-black" fill="currentColor" viewBox="0 0 24 24">
          <path d="M8 5v14l11-7z" />
        </svg>
      </button>
    </div>
    <div class="w-1/2 p-8">
      <h1 class="text-4xl font-bold mb-4 text-red-50">Adaptive Bitrate Streaming</h1>
      <p class="text-lg">
        This is a demonstration of Adaptive Bitrate Streaming (ABS) using HLS.js.
        The video player will automatically adjust the quality of the video based on the network conditions.
        This ensures a smooth viewing experience with the best possible quality for your connection.
      </p>
      <div class="mt-8">
        <h2 class="text-2xl font-bold mb-4">Select Quality</h2>
        <div class="flex flex-wrap gap-4">
          <button
            v-for="(quality, index) in availableQuality"
            :key="quality.urlId"
            @click="setQuality(index)"
            class="px-4 py-2 bg-gray-700 rounded hover:bg-gray-600 resolution-item"
          >
            {{ quality.height }}p
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.resolution-item {
  @apply transition-transform duration-200;
}

.resolution-item:hover {
  @apply transform scale-[1.02];
}

.resolution-item:active {
  @apply transform scale-[0.98];
}
</style>
