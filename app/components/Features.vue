<template>
  <div
    style="
      padding: 120px 20px;
      background: linear-gradient(180deg, rgba(88, 28, 135, 0.3) 0%, rgba(30, 27, 75, 0.5) 100%);
    "
  >
    <div style="max-width: 1200px; margin: 0 auto">
      <div style="text-align: center; margin-bottom: 80px">
        <div style="font-size: 48px; color: #c4b5fd; font-weight: 700; margin-bottom: 16px">
          Powerful Features
        </div>
        <div style="font-size: 18px; color: #a78bfa">
          Everything you need to supercharge your workflow
        </div>
      </div>

      <div
        style="
          display: grid;
          grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
          gap: 30px;
        "
      >
        <div
          style="
            background: rgba(139, 92, 246, 0.1);
            padding: 40px;
            border-radius: 16px;
            backdrop-filter: blur(10px);
            cursor: pointer;
            transition: transform 0.3s;
          "
          @mouseover="hover($event)"
          @mouseout="unhover($event)"
          onclick="showFeature(1)"
        >
          <div
            style="
              width: 60px;
              height: 60px;
              background: linear-gradient(135deg, #8b5cf6, #ec4899);
              border-radius: 12px;
              margin-bottom: 24px;
            "
          ></div>
          <div style="font-size: 24px; color: #ddd6fe; font-weight: 600; margin-bottom: 12px">
            Neural Processing
          </div>
          <div style="font-size: 15px; color: #c4b5fd; line-height: 1.6">
            Advanced algorithms that learn from your behavior and adapt in real-time to provide
            personalized experiences
          </div>
        </div>

        <div
          style="
            background: rgba(139, 92, 246, 0.1);
            padding: 40px;
            border-radius: 16px;
            backdrop-filter: blur(10px);
            cursor: pointer;
            transition: transform 0.3s;
          "
          @mouseover="hover($event)"
          @mouseout="unhover($event)"
          onclick="showFeature(2)"
        >
          <div
            style="
              width: 60px;
              height: 60px;
              background: linear-gradient(135deg, #ec4899, #06b6d4);
              border-radius: 12px;
              margin-bottom: 24px;
            "
          ></div>
          <div style="font-size: 24px; color: #ddd6fe; font-weight: 600; margin-bottom: 12px">
            Quantum Speed
          </div>
          <div style="font-size: 15px; color: #c4b5fd; line-height: 1.6">
            Process millions of data points instantly with our revolutionary quantum-inspired
            architecture
          </div>
        </div>

        <div
          style="
            background: rgba(139, 92, 246, 0.1);
            padding: 40px;
            border-radius: 16px;
            backdrop-filter: blur(10px);
            cursor: pointer;
            transition: transform 0.3s;
          "
          @mouseover="hover($event)"
          @mouseout="unhover($event)"
          onclick="showFeature(3)"
        >
          <div
            style="
              width: 60px;
              height: 60px;
              background: linear-gradient(135deg, #06b6d4, #10b981);
              border-radius: 12px;
              margin-bottom: 24px;
            "
          ></div>
          <div style="font-size: 24px; color: #ddd6fe; font-weight: 600; margin-bottom: 12px">
            Mind Sync
          </div>
          <div style="font-size: 15px; color: #c4b5fd; line-height: 1.6">
            Seamlessly integrate with your thoughts and workflows across all your devices and
            platforms
          </div>
        </div>

        <div
          style="
            background: rgba(139, 92, 246, 0.1);
            padding: 40px;
            border-radius: 16px;
            backdrop-filter: blur(10px);
            cursor: pointer;
            transition: transform 0.3s;
          "
          @mouseover="hover($event)"
          @mouseout="unhover($event)"
          onclick="showFeature(4)"
        >
          <div
            style="
              width: 60px;
              height: 60px;
              background: linear-gradient(135deg, #f59e0b, #ef4444);
              border-radius: 12px;
              margin-bottom: 24px;
            "
          ></div>
          <div style="font-size: 24px; color: #ddd6fe; font-weight: 600; margin-bottom: 12px">
            Adaptive Intelligence
          </div>
          <div style="font-size: 15px; color: #c4b5fd; line-height: 1.6">
            Self-improving AI that gets smarter with every interaction, continuously evolving to
            meet your needs
          </div>
        </div>

        <div
          style="
            background: rgba(139, 92, 246, 0.1);
            padding: 40px;
            border-radius: 16px;
            backdrop-filter: blur(10px);
            cursor: pointer;
            transition: transform 0.3s;
          "
          @mouseover="hover($event)"
          @mouseout="unhover($event)"
          onclick="showFeature(5)"
        >
          <div
            style="
              width: 60px;
              height: 60px;
              background: linear-gradient(135deg, #8b5cf6, #06b6d4);
              border-radius: 12px;
              margin-bottom: 24px;
            "
          ></div>
          <div style="font-size: 24px; color: #ddd6fe; font-weight: 600; margin-bottom: 12px">
            Hyper Automation
          </div>
          <div style="font-size: 15px; color: #c4b5fd; line-height: 1.6">
            Automate complex workflows with natural language commands and watch productivity soar
          </div>
        </div>

        <div
          style="
            background: rgba(139, 92, 246, 0.1);
            padding: 40px;
            border-radius: 16px;
            backdrop-filter: blur(10px);
            cursor: pointer;
            transition: transform 0.3s;
          "
          @mouseover="hover($event)"
          @mouseout="unhover($event)"
          onclick="showFeature(6)"
        >
          <div
            style="
              width: 60px;
              height: 60px;
              background: linear-gradient(135deg, #ec4899, #8b5cf6);
              border-radius: 12px;
              margin-bottom: 24px;
            "
          ></div>
          <div style="font-size: 24px; color: #ddd6fe; font-weight: 600; margin-bottom: 12px">
            Secure Vault
          </div>
          <div style="font-size: 15px; color: #c4b5fd; line-height: 1.6">
            Military-grade encryption keeps your data safe while maintaining lightning-fast access
            speeds
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const hover = (event) => {
  event.currentTarget.style.transform = 'scale(1.05) translateY(-10px)'
  event.currentTarget.style.boxShadow = '0 20px 60px rgba(139, 92, 246, 0.4)'
}

const unhover = (event) => {
  event.currentTarget.style.transform = 'scale(1) translateY(0)'
  event.currentTarget.style.boxShadow = 'none'
}
</script>
