<template>
  <div
    id="pricing"
    style="
      padding: 120px 20px;
      background: linear-gradient(180deg, rgba(17, 24, 39, 0.8) 0%, rgba(30, 27, 75, 0.6) 100%);
    "
  >
    <div style="max-width: 1200px; margin: 0 auto">
      <div style="text-align: center; margin-bottom: 80px">
        <div style="font-size: 48px; color: #c4b5fd; font-weight: 700; margin-bottom: 16px">
          Simple Pricing
        </div>
        <div style="font-size: 18px; color: #a78bfa">Choose the perfect plan for your needs</div>
      </div>

      <div
        style="
          display: grid;
          grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
          gap: 30px;
          margin-bottom: 60px;
        "
      >
        <div
          style="
            background: rgba(139, 92, 246, 0.1);
            padding: 40px;
            border-radius: 20px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(167, 139, 250, 0.2);
          "
        >
          <div style="font-size: 24px; color: #e9d5ff; font-weight: 600; margin-bottom: 8px">
            Starter
          </div>
          <div style="font-size: 48px; color: #c4b5fd; font-weight: 700; margin-bottom: 24px">
            $29<span style="font-size: 18px; color: #a78bfa">/mo</span>
          </div>
          <div style="margin-bottom: 32px">
            <div style="color: #d8b4fe; margin-bottom: 12px; font-size: 15px">
              ✓ 100 AI requests/day
            </div>
            <div style="color: #d8b4fe; margin-bottom: 12px; font-size: 15px">
              ✓ Basic neural processing
            </div>
            <div style="color: #d8b4fe; margin-bottom: 12px; font-size: 15px">✓ 5GB storage</div>
            <div style="color: #d8b4fe; margin-bottom: 12px; font-size: 15px">✓ Email support</div>
          </div>
          <div
            style="
              background: linear-gradient(135deg, #8b5cf6, #ec4899);
              padding: 14px;
              border-radius: 10px;
              text-align: center;
              cursor: pointer;
              color: #fce7f3;
              font-weight: 600;
            "
            onclick="selectPlan('starter')"
          >
            Get Started
          </div>
        </div>

        <div
          style="
            background: linear-gradient(135deg, rgba(139, 92, 246, 0.2), rgba(236, 72, 153, 0.2));
            padding: 40px;
            border-radius: 20px;
            backdrop-filter: blur(10px);
            border: 2px solid rgba(236, 72, 153, 0.5);
            transform: scale(1.05);
            position: relative;
          "
        >
          <div
            style="
              position: absolute;
              top: -15px;
              right: 20px;
              background: linear-gradient(135deg, #ec4899, #f97316);
              padding: 6px 16px;
              border-radius: 20px;
              font-size: 12px;
              color: white;
              font-weight: 700;
            "
          >
            POPULAR
          </div>
          <div style="font-size: 24px; color: #fce7f3; font-weight: 600; margin-bottom: 8px">
            Pro
          </div>
          <div style="font-size: 48px; color: #fbcfe8; font-weight: 700; margin-bottom: 24px">
            $99<span style="font-size: 18px; color: #f9a8d4">/mo</span>
          </div>
          <div style="margin-bottom: 32px">
            <div style="color: #fce7f3; margin-bottom: 12px; font-size: 15px">
              ✓ Unlimited AI requests
            </div>
            <div style="color: #fce7f3; margin-bottom: 12px; font-size: 15px">
              ✓ Advanced neural processing
            </div>
            <div style="color: #fce7f3; margin-bottom: 12px; font-size: 15px">✓ 100GB storage</div>
            <div style="color: #fce7f3; margin-bottom: 12px; font-size: 15px">
              ✓ Priority support
            </div>
            <div style="color: #fce7f3; margin-bottom: 12px; font-size: 15px">✓ Quantum speed</div>
            <div style="color: #fce7f3; margin-bottom: 12px; font-size: 15px">✓ Mind sync</div>
          </div>
          <div
            style="
              background: linear-gradient(135deg, #ec4899, #f97316);
              padding: 14px;
              border-radius: 10px;
              text-align: center;
              cursor: pointer;
              color: white;
              font-weight: 600;
              box-shadow: 0 10px 30px rgba(236, 72, 153, 0.4);
            "
            onclick="selectPlan('pro')"
          >
            Get Started
          </div>
        </div>

        <div
          style="
            background: rgba(139, 92, 246, 0.1);
            padding: 40px;
            border-radius: 20px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(167, 139, 250, 0.2);
          "
        >
          <div style="font-size: 24px; color: #e9d5ff; font-weight: 600; margin-bottom: 8px">
            Enterprise
          </div>
          <div style="font-size: 48px; color: #c4b5fd; font-weight: 700; margin-bottom: 24px">
            Custom
          </div>
          <div style="margin-bottom: 32px">
            <div style="color: #d8b4fe; margin-bottom: 12px; font-size: 15px">
              ✓ Everything in Pro
            </div>
            <div style="color: #d8b4fe; margin-bottom: 12px; font-size: 15px">
              ✓ Dedicated account manager
            </div>
            <div style="color: #d8b4fe; margin-bottom: 12px; font-size: 15px">
              ✓ Custom integrations
            </div>
            <div style="color: #d8b4fe; margin-bottom: 12px; font-size: 15px">✓ SLA guarantee</div>
            <div style="color: #d8b4fe; margin-bottom: 12px; font-size: 15px">
              ✓ On-premise deployment
            </div>
          </div>
          <div
            style="
              background: linear-gradient(135deg, #8b5cf6, #ec4899);
              padding: 14px;
              border-radius: 10px;
              text-align: center;
              cursor: pointer;
              color: #fce7f3;
              font-weight: 600;
            "
            onclick="selectPlan('enterprise')"
          >
            Contact Sales
          </div>
        </div>
      </div>

      <div
        style="
          max-width: 500px;
          margin: 0 auto;
          background: rgba(139, 92, 246, 0.1);
          padding: 40px;
          border-radius: 20px;
          backdrop-filter: blur(10px);
        "
      >
        <div
          style="
            font-size: 24px;
            color: #e9d5ff;
            font-weight: 600;
            margin-bottom: 24px;
            text-align: center;
          "
        >
          Start Your Free Trial
        </div>
        <form @submit.prevent="handleSubmit">
          <div style="margin-bottom: 20px">
            <input
              type="text"
              placeholder="Name"
              style="
                width: 100%;
                padding: 14px;
                background: rgba(139, 92, 246, 0.2);
                border: 1px solid rgba(167, 139, 250, 0.3);
                border-radius: 8px;
                color: #e9d5ff;
                font-size: 16px;
              "
            />
          </div>
          <div style="margin-bottom: 20px">
            <input
              type="text"
              placeholder="Email"
              style="
                width: 100%;
                padding: 14px;
                background: rgba(139, 92, 246, 0.2);
                border: 1px solid rgba(167, 139, 250, 0.3);
                border-radius: 8px;
                color: #e9d5ff;
                font-size: 16px;
              "
            />
          </div>
          <div style="margin-bottom: 20px">
            <input
              type="text"
              placeholder="Company"
              style="
                width: 100%;
                padding: 14px;
                background: rgba(139, 92, 246, 0.2);
                border: 1px solid rgba(167, 139, 250, 0.3);
                border-radius: 8px;
                color: #e9d5ff;
                font-size: 16px;
              "
            />
          </div>
          <div style="margin-bottom: 24px; display: flex; align-items: center; gap: 8px">
            <input type="checkbox" style="width: 18px; height: 18px; cursor: pointer" />
            <span style="color: #c4b5fd; font-size: 14px">I agree to terms</span>
          </div>
          <button
            type="submit"
            style="
              width: 100%;
              background: linear-gradient(135deg, #ec4899, #8b5cf6);
              padding: 16px;
              border-radius: 10px;
              color: white;
              font-weight: 600;
              font-size: 16px;
              cursor: pointer;
              border: none;
              box-shadow: 0 10px 30px rgba(236, 72, 153, 0.4);
            "
          >
            Start Free Trial
          </button>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>
const handleSubmit = () => {
  alert('Form submitted!')
}
</script>
