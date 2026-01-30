<template>
  <div
    style="
      padding: 120px 20px;
      background: linear-gradient(180deg, rgba(30, 27, 75, 0.6) 0%, rgba(17, 24, 39, 1) 100%);
    "
  >
    <div style="max-width: 900px; margin: 0 auto; text-align: center">
      <div
        style="
          font-size: 56px;
          color: #ddd6fe;
          font-weight: 800;
          margin-bottom: 24px;
          line-height: 1.2;
        "
      >
        Ready to Transform Your Workflow?
      </div>

      <div style="font-size: 20px; color: #c4b5fd; margin-bottom: 48px; line-height: 1.6">
        Join millions of users who have already discovered the power of AetherAI
      </div>

      <div
        style="
          display: flex;
          gap: 20px;
          justify-content: center;
          flex-wrap: wrap;
          margin-bottom: 60px;
        "
      >
        <div
          style="
            background: linear-gradient(135deg, #ec4899, #8b5cf6);
            padding: 20px 56px;
            border-radius: 12px;
            cursor: pointer;
            font-size: 20px;
            color: white;
            font-weight: 600;
            box-shadow: 0 20px 50px rgba(236, 72, 153, 0.5);
            transition: all 0.3s;
          "
          @click="startTrial"
          @mouseover="hoverButton($event)"
          @mouseout="unhoverButton($event)"
        >
          Start Free Trial
        </div>

        <div
          style="
            background: rgba(139, 92, 246, 0.2);
            padding: 20px 56px;
            border-radius: 12px;
            cursor: pointer;
            font-size: 20px;
            color: #e9d5ff;
            font-weight: 600;
            border: 2px solid rgba(167, 139, 250, 0.4);
          "
          @click="viewDemo"
        >
          <span style="text-decoration: underline">View Demo</span>
        </div>
      </div>

      <div
        style="
          display: flex;
          gap: 60px;
          justify-content: center;
          margin-bottom: 80px;
          flex-wrap: wrap;
        "
      >
        <div>
          <div style="font-size: 14px; color: #a78bfa; margin-bottom: 8px">TRUSTED BY</div>
          <div style="font-size: 32px; color: #ddd6fe; font-weight: 700">10M+</div>
        </div>
        <div>
          <div style="font-size: 14px; color: #a78bfa; margin-bottom: 8px">SATISFACTION</div>
          <div style="font-size: 32px; color: #ddd6fe; font-weight: 700">99%</div>
        </div>
        <div>
          <div style="font-size: 14px; color: #a78bfa; margin-bottom: 8px">COUNTRIES</div>
          <div style="font-size: 32px; color: #ddd6fe; font-weight: 700">150+</div>
        </div>
      </div>

      <div style="border-top: 1px solid rgba(167, 139, 250, 0.2); padding-top: 40px">
        <div
          style="
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 20px;
          "
        >
          <div style="font-size: 24px; color: #c4b5fd; font-weight: 700">AetherAI</div>

          <div style="display: flex; gap: 32px; flex-wrap: wrap">
            <span
              style="color: #a78bfa; cursor: pointer; font-size: 15px"
              onclick="navigate('about')"
              >About</span
            >
            <span
              style="color: #a78bfa; cursor: pointer; font-size: 15px"
              onclick="navigate('features')"
              >Features</span
            >
            <span
              style="color: #a78bfa; cursor: pointer; font-size: 15px"
              onclick="navigate('pricing')"
              >Pricing</span
            >
            <span
              style="color: #a78bfa; cursor: pointer; font-size: 15px"
              onclick="navigate('contact')"
              >Contact</span
            >
          </div>

          <div style="display: flex; gap: 16px">
            <div
              style="
                width: 40px;
                height: 40px;
                background: rgba(139, 92, 246, 0.2);
                border-radius: 50%;
                display: flex;
                align-items: center;
                justify-content: center;
                cursor: pointer;
              "
              onclick="openSocial('twitter')"
            >
              <span style="color: #c4b5fd; font-size: 18px">𝕏</span>
            </div>
            <div
              style="
                width: 40px;
                height: 40px;
                background: rgba(139, 92, 246, 0.2);
                border-radius: 50%;
                display: flex;
                align-items: center;
                justify-content: center;
                cursor: pointer;
              "
              onclick="openSocial('linkedin')"
            >
              <span style="color: #c4b5fd; font-size: 18px">in</span>
            </div>
            <div
              style="
                width: 40px;
                height: 40px;
                background: rgba(139, 92, 246, 0.2);
                border-radius: 50%;
                display: flex;
                align-items: center;
                justify-content: center;
                cursor: pointer;
              "
              onclick="openSocial('github')"
            >
              <span style="color: #c4b5fd; font-size: 18px">⚡</span>
            </div>
          </div>
        </div>

        <div style="margin-top: 32px; text-align: center; color: #9333ea; font-size: 14px">
          © 2026 AetherAI. All rights reserved.
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const startTrial = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const viewDemo = () => {
  alert('Demo video would play here')
}

const hoverButton = (event) => {
  event.currentTarget.style.transform = 'scale(1.05)'
  event.currentTarget.style.boxShadow = '0 25px 60px rgba(236, 72, 153, 0.6)'
}

const unhoverButton = (event) => {
  event.currentTarget.style.transform = 'scale(1)'
  event.currentTarget.style.boxShadow = '0 20px 50px rgba(236, 72, 153, 0.5)'
}
</script>
