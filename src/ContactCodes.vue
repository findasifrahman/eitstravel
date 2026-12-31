<script setup>
defineEmits(['expand'])
const codes = [
  { name: 'WeChat', src: '/assets/wechat.jpg', width: '120%', top: '-45%' },
  { name: 'WhatsApp', src: '/assets/whatsapp.png', width: '171%', top: '-63%' },
]
</script>

<template>
  <div class="codes">
    <button v-for="code in codes" :key="code.name" type="button"
      :aria-label="'Enlarge ' + code.name + ' QR code'"
      @click="$emit('expand', code.src, code.name)">
      <span>
        <img :src="code.src" alt="" :style="{ width: code.width, top: code.top }" />
      </span>
      {{ code.name }}
    </button>
  </div>
</template>

<style scoped>
.codes {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
button {
  width: 144px;
  padding: 0 0 8px;
  background: white;
  border: 1px solid var(--line);
  border-radius: 12px;
  overflow: hidden;
  color: var(--deep-red);
  font-weight: 700;
  cursor: zoom-in;
}
button:hover { border-color: var(--red); }
span {
  display: block;
  position: relative;
  aspect-ratio: 1;
  overflow: hidden;
}
span img {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
  max-width: none;
  height: auto;
}
</style>
