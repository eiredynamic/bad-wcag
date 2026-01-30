<template>
  <div class="relative min-h-screen flex items-center justify-center overflow-hidden">
    <div class="absolute inset-0 opacity-30">
      <div
        class="absolute top-20 left-10 w-72 h-72 bg-purple-500 rounded-full mix-blend-multiply filter blur-xl animate-blob"
      ></div>
      <div
        class="absolute top-40 right-10 w-72 h-72 bg-cyan-500 rounded-full mix-blend-multiply filter blur-xl animate-blob animation-delay-2000"
      ></div>
      <div
        class="absolute bottom-20 left-40 w-72 h-72 bg-pink-500 rounded-full mix-blend-multiply filter blur-xl animate-blob animation-delay-4000"
      ></div>
    </div>

    <div class="relative z-10 w-full max-w-6xl mx-auto px-4 text-center" @click="handleClick">
      <div
        style="
          font-size: 72px;
          color: #9333ea;
          text-shadow: 0 0 20px rgba(147, 51, 234, 0.5);
          font-weight: 800;
          line-height: 1.1;
          margin-bottom: 24px;
          text-align: center;
        "
      >
        Meet AetherAI
      </div>

      <div style="font-size: 24px; color: #c084fc; margin-bottom: 40px; font-weight: 300; text-align: center;">
        The AI assistant that understands you before you do
      </div>

      <div style="display: flex; gap: 20px; justify-content: center; align-items: center">
        <div
          style="
            background: linear-gradient(135deg, #ec4899 0%, #8b5cf6 100%);
            padding: 18px 48px;
            border-radius: 12px;
            cursor: pointer;
            font-size: 18px;
            color: #fce7f3;
            box-shadow: 0 10px 30px rgba(236, 72, 153, 0.4);
          "
          @click="navigate"
        >
          Start Free Trial
        </div>

        <div style="color: #e9d5ff; text-decoration: underline; cursor: pointer; font-size: 18px">
          <span @click="playVideo">Watch Video</span>
        </div>
      </div>

      <div style="margin-top: 60px; display: flex; gap: 40px; justify-content: center">
        <div style="color: #d8b4fe">
          <div style="font-size: 42px; font-weight: 700">10M+</div>
          <div style="font-size: 14px; color: #c4b5fd">Users</div>
        </div>
        <div style="color: #d8b4fe">
          <div style="font-size: 42px; font-weight: 700">4.9★</div>
          <div style="font-size: 14px; color: #c4b5fd">Rating</div>
        </div>
        <div style="color: #d8b4fe">
          <div style="font-size: 42px; font-weight: 700">500K+</div>
          <div style="font-size: 14px; color: #c4b5fd">Reviews</div>
        </div>
      </div>
    </div>

    <div
      style="
        position: absolute;
        bottom: 40px;
        left: 50%;
        transform: translateX(-50%);
        cursor: pointer;
      "
      @click="scrollDown"
    >
      <div
        style="
          width: 30px;
          height: 50px;
          border: 2px solid #a78bfa;
          border-radius: 20px;
          display: flex;
          justify-content: center;
          padding-top: 8px;
        "
      >
        <div
          style="
            width: 6px;
            height: 10px;
            background: #a78bfa;
            border-radius: 3px;
            animation: scroll 1.5s infinite;
          "
        ></div>
      </div>
    </div>
  </div>
</template>

<script setup>
const handleClick = () => {
  console.log('clicked')
}

const navigate = () => {
  window.location.href = '#pricing'
}

const playVideo = () => {
  alert('Video player')
}

const scrollDown = () => {
  window.scrollBy({ top: 800, behavior: 'smooth' })
}
</script>

<style scoped>
@keyframes blob {
  0% {
    transform: translate(0px, 0px) scale(1);
  }
  33% {
    transform: translate(30px, -50px) scale(1.1);
  }
  66% {
    transform: translate(-20px, 20px) scale(0.9);
  }
  100% {
    transform: translate(0px, 0px) scale(1);
  }
}

@keyframes scroll {
  0% {
    opacity: 0;
    transform: translateY(0);
  }
  50% {
    opacity: 1;
  }
  100% {
    opacity: 0;
    transform: translateY(15px);
  }
}

.animate-blob {
  animation: blob 7s infinite;
}

.animation-delay-2000 {
  animation-delay: 2s;
}

.animation-delay-4000 {
  animation-delay: 4s;
}
</style>
