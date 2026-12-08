<template>
  <section id="gainmore" class="gm" aria-labelledby="gainmore-title">
    <div class="gm-wash" aria-hidden="true">
      <span class="gm-orb gm-orb-a"></span>
      <span class="gm-orb gm-orb-b"></span>
    </div>

    <div class="gm-inner">
      <header class="gm-head">
        <p class="gm-kicker">商业产品</p>
        <div class="gm-lockup">
          <img class="gm-mark" src="/images/gainmore-mark.webp" alt="" width="84" height="84" />
          <h2 id="gainmore-title" class="gm-title vivo-blod-font">GainMore</h2>
        </div>
        <p class="gm-tagline">
          洞悉财富，
          <em class="gm-em">获得更多</em>
          <svg
            class="gm-underline"
            viewBox="0 0 240 18"
            preserveAspectRatio="none"
            aria-hidden="true">
            <path
              d="M2 10C48 15 108 14 162 8C192 5 218 2 238 2C224 6 198 11 164 13C98 18 34 17 2 10Z" />
          </svg>
        </p>
      </header>

      <div class="gm-stage">
        <div class="gm-copy">
          <p class="gm-lead">低维护的个人财富行动系统</p>
          <p class="gm-body">
            看清资金现状，设定目标，付诸行动，并获得基于您真实数据的 AI
            洞察。在同一个私密工作区整理资产、目标与笔记，追踪周期性支出，把财务事实变成下一步值得做的事。
          </p>
          <ul class="gm-principles">
            <li v-for="item in principles" :key="item">{{ item }}</li>
          </ul>
          <div class="gm-actions">
            <a
              class="gm-btn gm-btn-primary"
              href="https://gainmore.ai/zh"
              target="_blank"
              rel="noopener noreferrer">
              了解 GainMore
            </a>
            <a
              class="gm-btn gm-btn-ghost"
              href="https://app.gainmore.ai/login"
              target="_blank"
              rel="noopener noreferrer">
              免费开始
            </a>
          </div>
          <p class="gm-trust">
            免费开始 · 无需连接银行 ·
            <a href="https://gainmore.ai/" target="_blank" rel="noopener noreferrer">English</a>
          </p>
        </div>

        <figure class="gm-panel" aria-label="GainMore 产品示例，数字并非真实账户">
          <figcaption class="gm-panel-top">
            <span>示例</span>
            <span>净值</span>
          </figcaption>
          <p class="gm-figure">{{ demo.netWorth }}</p>
          <p class="gm-delta">{{ demo.change }}</p>
          <svg class="gm-spark" viewBox="0 0 320 80" preserveAspectRatio="none" aria-hidden="true">
            <path class="gm-spark-fill" d="M0 68C70 64 110 50 160 40C210 30 260 16 320 8V80H0Z" />
            <path class="gm-spark-line" d="M0 68C70 64 110 50 160 40C210 30 260 16 320 8" />
          </svg>
          <dl class="gm-stats">
            <div>
              <dt>周期性支出</dt>
              <dd>
                {{ demo.recurring }}
                <span>/ 月</span>
              </dd>
            </div>
            <div>
              <dt>目标</dt>
              <dd>
                {{ demo.goalNow }}
                <span>/ {{ demo.goalTarget }}</span>
              </dd>
            </div>
          </dl>
          <div class="gm-bar" aria-hidden="true">
            <span class="gm-bar-fill"></span>
          </div>
          <div class="gm-ai">
            <span>AI 洞察</span>
            <p>三项周期性支出功能重叠。合并之后，有机会更早达成目标。建议始终只是建议。</p>
          </div>
          <p class="gm-note">示例数据 — 并非真实</p>
        </figure>
      </div>

      <ol class="gm-cycle">
        <li v-for="(step, index) in steps" :key="step.title" class="gm-step">
          <span class="gm-step-index">0{{ index + 1 }}</span>
          <strong>{{ step.title }}</strong>
          <p>{{ step.desc }}</p>
        </li>
      </ol>

      <ul class="gm-features">
        <li v-for="feature in features" :key="feature.key" class="gm-feature">
          <span class="gm-feature-icon" aria-hidden="true">
            <svg
              v-if="feature.key === 'wealth'"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8">
              <path d="M4 19V7a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v12" />
              <path d="M8 15v-4M12 15V9M16 15v-2" />
            </svg>
            <svg
              v-else-if="feature.key === 'expenses'"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8">
              <rect x="4" y="5" width="16" height="16" rx="2" />
              <path d="M4 10h16M8 3v4M16 3v4" />
            </svg>
            <svg
              v-else-if="feature.key === 'goals'"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8">
              <circle cx="12" cy="12" r="8" />
              <circle cx="12" cy="12" r="3" />
              <path d="M12 2v2M12 20v2M2 12h2M20 12h2" />
            </svg>
            <svg
              v-else-if="feature.key === 'actions'"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8">
              <path d="M8 7h12M8 12h12M8 17h12" />
              <path d="M4 7.2 5.2 8.5 7 6.2M4 12.2 5.2 13.5 7 11.2M4 17.2 5.2 18.5 7 16.2" />
            </svg>
            <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
              <path d="M12 3l1.2 3.6L17 8l-3.8 1.4L12 13l-1.2-3.6L7 8l3.8-1.4L12 3z" />
              <path d="M18.5 13.5l.7 2 2.1.8-2.1.8-.7 2-.7-2-2.1-.8 2.1-.8.7-2z" />
            </svg>
          </span>
          <strong>{{ feature.title }}</strong>
          <p>{{ feature.desc }}</p>
        </li>
      </ul>
    </div>
  </section>
</template>

<script>
  import { gsap } from 'gsap'
  import { ScrollTrigger } from 'gsap/ScrollTrigger.js'
  import { isSmallerScreen } from '../helper/utils'

  gsap.registerPlugin(ScrollTrigger)

  // Public landing demo, formatted as zh-CN. Not a real account.
  const DEMO = Object.freeze({
    netWorth: '¥16,888.68',
    change: '+12.36%',
    recurring: '¥3,689.78',
    goalNow: '¥12,000',
    goalTarget: '¥18,000',
  })

  const PRINCIPLES = Object.freeze(['无需连接银行', '不投放广告', '数据不被出售', 'AI 不替您决定'])

  const STEPS = Object.freeze([
    { title: '记录事实', desc: '记下资产账户和周期性支出。余额变了就更新，没变也可以确认。' },
    { title: '发现机会', desc: '浮现最有影响力的下一步。依据是规则，不是直觉。' },
    { title: '采取行动', desc: '完成、推迟或忽略。每个决定都和依据一起留下。' },
    { title: '回顾与学习', desc: '月度回顾比较前后变化，再决定要调整什么。' },
  ])

  const FEATURES = Object.freeze([
    {
      key: 'wealth',
      title: '洞悉财富',
      desc: '记录跨账户、跨币种的余额。净值、配置和变化，每次更新都留下一份快照。',
    },
    {
      key: 'expenses',
      title: '周期性支出',
      desc: '房租和一笔笔会回来的账单放在一处。看清这个月要付多少，哪些续费即将到来。',
    },
    {
      key: 'goals',
      title: '管理目标',
      desc: '设定金额和日期。进度对照已经记录的余额，不用另做一张表。',
    },
    {
      key: 'actions',
      title: '行动计划',
      desc: '一次只给一个优先的下一步，并附上依据。完成、推迟或忽略，都由您决定。',
    },
    {
      key: 'ai',
      title: 'AI 洞察',
      desc: '整理事实并给出建议。只在您点击后运行，绝不会交易、取消或代替您行动。',
    },
  ])

  export default {
    name: 'GainMore',

    data() {
      return {
        demo: DEMO,
        principles: PRINCIPLES,
        steps: STEPS,
        features: FEATURES,
      }
    },

    mounted() {
      this.$nextTick(() => {
        if (isSmallerScreen()) return
        if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return
        this.addDynamicAnimate()
      })
    },

    methods: {
      addDynamicAnimate() {
        gsap.from('.gm-head', {
          scrollTrigger: {
            trigger: '.gm-head',
            start: 'top 86%',
            toggleActions: 'restart none none reverse',
          },
          duration: 0.8,
          y: 48,
          opacity: 0,
          ease: 'power3.out',
        })

        gsap.from('.gm-stage', {
          scrollTrigger: {
            trigger: '.gm-stage',
            start: 'top 84%',
            toggleActions: 'restart none none reverse',
          },
          duration: 0.9,
          y: 56,
          opacity: 0,
          ease: 'power2.out',
        })

        gsap.from('.gm-step', {
          scrollTrigger: {
            trigger: '.gm-cycle',
            start: 'top 86%',
            toggleActions: 'restart none none reverse',
          },
          duration: 0.6,
          y: 28,
          opacity: 0,
          stagger: 0.08,
          ease: 'power2.out',
        })

        gsap.from('.gm-feature', {
          scrollTrigger: {
            trigger: '.gm-features',
            start: 'top 88%',
            toggleActions: 'restart none none reverse',
          },
          duration: 0.6,
          y: 24,
          opacity: 0,
          stagger: 0.06,
          ease: 'power2.out',
        })
      },
    },
  }
</script>

<style scoped lang="scss">
  .gm {
    position: relative;
    isolation: isolate;
    overflow: hidden;
    background: #fdfaf7;
    color: #3c3a39;
  }

  .gm::after {
    content: '';
    position: absolute;
    left: 0;
    right: 0;
    bottom: 0;
    height: 72px;
    background: linear-gradient(to bottom, rgba(253, 250, 247, 0), #ffffff);
    pointer-events: none;
  }

  .gm-wash {
    position: absolute;
    inset: 0;
    pointer-events: none;
  }

  .gm-orb {
    position: absolute;
    border-radius: 50%;
    filter: blur(80px);
  }

  .gm-orb-a {
    width: 420px;
    height: 420px;
    top: -120px;
    right: -80px;
    background: rgba(253, 222, 181, 0.55);
    animation: gm-drift 18s ease-in-out infinite;
  }

  .gm-orb-b {
    width: 360px;
    height: 360px;
    left: -100px;
    bottom: 12%;
    background: rgba(245, 158, 11, 0.12);
    animation: gm-drift 22s ease-in-out infinite reverse;
  }

  @keyframes gm-drift {
    0%,
    100% {
      transform: translate3d(0, 0, 0);
    }

    50% {
      transform: translate3d(24px, 18px, 0);
    }
  }

  .gm-inner {
    position: relative;
    z-index: 1;
    width: min(1200px, 100%);
    margin: 0 auto;
    padding: 72px 20px 64px;
  }

  .gm-kicker {
    margin: 0 0 18px;
    font-size: 13px;
    font-weight: 600;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    color: #8a8580;
  }

  .gm-lockup {
    display: flex;
    align-items: center;
    gap: 14px;
  }

  .gm-mark {
    width: 56px;
    height: 56px;
    flex: none;
    display: block;
    border-radius: 12px;
  }

  .gm-title {
    margin: 0;
    color: #3c3a39;
    font-size: 40px;
    line-height: 1;
    letter-spacing: -0.03em;
  }

  .gm-tagline {
    position: relative;
    display: inline-block;
    margin: 18px 0 0;
    font-size: 22px;
    line-height: 1.35;
    font-weight: 600;
    color: #3c3a39;
  }

  .gm-em {
    position: relative;
    display: inline-block;
    margin-left: 0.15em;
    font-family: 'Songti SC', 'Noto Serif SC', 'Source Han Serif SC', 'STSong', serif;
    font-style: normal;
    font-weight: 700;
    color: #9a6209;
  }

  .gm-underline {
    position: absolute;
    left: auto;
    right: 0;
    bottom: -6px;
    width: 5.2em;
    height: 10px;
    fill: #f59e0b;
  }

  .gm-stage {
    display: grid;
    gap: 28px;
    margin-top: 36px;
  }

  .gm-lead {
    margin: 0;
    font-size: 20px;
    line-height: 1.45;
    font-weight: 600;
    color: #3c3a39;
  }

  .gm-body {
    margin: 12px 0 0;
    max-width: 38em;
    font-size: 16px;
    line-height: 1.75;
    color: #666666;
  }

  .gm-principles {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin: 22px 0 0;
    padding: 0;
    list-style: none;
  }

  .gm-principles li {
    padding: 6px 12px;
    border-radius: 999px;
    border: 1px solid rgba(60, 58, 57, 0.12);
    background: rgba(255, 255, 255, 0.7);
    font-size: 13px;
    font-weight: 500;
    color: #3c3a39;
  }

  .gm-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    margin-top: 28px;
  }

  .gm-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 48px;
    padding: 0 22px;
    border-radius: 999px;
    font-size: 15px;
    font-weight: 600;
    letter-spacing: 0.02em;
    text-decoration: none;
    transition:
      transform 0.2s ease,
      background-color 0.2s ease,
      border-color 0.2s ease;
  }

  .gm-btn:focus-visible {
    outline: 2px solid #9a6209;
    outline-offset: 3px;
  }

  .gm-btn-primary {
    background: #171717;
    color: #fafafa;
  }

  .gm-btn-primary:hover {
    background: #000000;
    transform: translateY(-1px);
  }

  .gm-btn-ghost {
    background: transparent;
    color: #3c3a39;
    border: 1px solid rgba(60, 58, 57, 0.2);
  }

  .gm-btn-ghost:hover {
    border-color: rgba(60, 58, 57, 0.45);
    transform: translateY(-1px);
  }

  .gm-trust {
    margin: 14px 0 0;
    font-size: 13px;
    color: #8a8580;
  }

  .gm-trust a {
    color: #3c3a39;
    text-underline-offset: 3px;
  }

  .gm-trust a:hover {
    color: #9a6209;
  }

  .gm-panel {
    margin: 0;
    padding: 22px 22px 18px;
    border-radius: 28px;
    background:
      radial-gradient(120% 80% at 100% 0%, rgba(245, 158, 11, 0.16), transparent 46%), #1a1816;
    color: #f5f0ea;
    box-shadow: 0 24px 60px rgba(26, 24, 22, 0.18);
  }

  .gm-panel-top,
  .gm-stats div {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 12px;
  }

  .gm-panel-top {
    font-size: 12px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: #a39890;
  }

  .gm-figure {
    margin: 10px 0 0;
    font-family: ui-monospace, 'SF Mono', Menlo, Consolas, monospace;
    font-size: 36px;
    line-height: 1.1;
    font-weight: 500;
    letter-spacing: -0.03em;
    font-variant-numeric: tabular-nums;
  }

  .gm-delta {
    margin: 6px 0 0;
    font-family: ui-monospace, 'SF Mono', Menlo, Consolas, monospace;
    font-size: 14px;
    font-variant-numeric: tabular-nums;
    color: #b7d7c3;
  }

  .gm-spark {
    display: block;
    width: 100%;
    height: 72px;
    margin-top: 6px;
  }

  .gm-spark-fill {
    fill: rgba(245, 158, 11, 0.2);
  }

  .gm-spark-line {
    fill: none;
    stroke: #f59e0b;
    stroke-width: 2;
    stroke-linecap: round;
    vector-effect: non-scaling-stroke;
  }

  .gm-stats {
    margin: 8px 0 0;
  }

  .gm-stats div + div {
    margin-top: 10px;
  }

  .gm-stats dt {
    font-size: 13px;
    color: #c4b8ae;
  }

  .gm-stats dd {
    margin: 0;
    font-family: ui-monospace, 'SF Mono', Menlo, Consolas, monospace;
    font-size: 15px;
    font-variant-numeric: tabular-nums;
  }

  .gm-stats dd span {
    color: #a39890;
    font-size: 12px;
  }

  .gm-bar {
    height: 4px;
    margin-top: 12px;
    border-radius: 999px;
    background: rgba(245, 240, 234, 0.12);
    overflow: hidden;
  }

  .gm-bar-fill {
    display: block;
    width: 66.7%;
    height: 100%;
    border-radius: inherit;
    background: #f59e0b;
  }

  .gm-ai {
    margin-top: 16px;
    padding: 14px 14px 12px;
    border-radius: 16px;
    background: #221f1c;
    border: 1px solid rgba(245, 240, 234, 0.08);
  }

  .gm-ai span {
    font-size: 12px;
    letter-spacing: 0.06em;
    color: #f59e0b;
  }

  .gm-ai p {
    margin: 6px 0 0;
    font-size: 14px;
    line-height: 1.65;
    color: #f5f0ea;
  }

  .gm-note {
    margin: 12px 0 0;
    font-size: 12px;
    color: #8a827a;
  }

  .gm-cycle,
  .gm-features {
    margin: 28px 0 0;
    padding: 0;
    list-style: none;
  }

  .gm-cycle {
    display: grid;
    gap: 12px;
  }

  .gm-step {
    padding: 18px 16px 16px;
    border-radius: 18px;
    background: rgba(255, 255, 255, 0.72);
    border: 1px solid rgba(60, 58, 57, 0.08);
  }

  .gm-step-index {
    display: block;
    font-family: ui-monospace, 'SF Mono', Menlo, Consolas, monospace;
    font-size: 12px;
    letter-spacing: 0.08em;
    color: #9a6209;
  }

  .gm-step strong,
  .gm-feature strong {
    display: block;
    margin-top: 8px;
    font-size: 16px;
    font-weight: 600;
    color: #3c3a39;
  }

  .gm-step p,
  .gm-feature p {
    margin: 6px 0 0;
    font-size: 14px;
    line-height: 1.65;
    color: #666666;
  }

  .gm-features {
    display: grid;
    gap: 12px;
  }

  .gm-feature {
    padding: 18px 16px 16px;
    border-radius: 18px;
    background: #ffffff;
    border: 1px solid rgba(60, 58, 57, 0.08);
  }

  .gm-feature-icon {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 36px;
    height: 36px;
    border-radius: 10px;
    background: rgba(60, 58, 57, 0.06);
    color: #3c3a39;
  }

  .gm-feature-icon svg {
    width: 18px;
    height: 18px;
  }

  @media screen and (min-width: 768px) {
    .gm-inner {
      padding: 108px 32px 80px;
    }

    .gm-mark {
      width: 72px;
      height: 72px;
      border-radius: 16px;
    }

    .gm-title {
      font-size: 64px;
    }

    .gm-tagline {
      font-size: 28px;
    }

    .gm-lockup {
      gap: 18px;
    }

    .gm-cycle {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .gm-features {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .gm-figure {
      font-size: 42px;
    }
  }

  @media screen and (min-width: 1100px) {
    .gm-stage {
      grid-template-columns: minmax(0, 1.08fr) minmax(340px, 0.92fr);
      gap: 56px;
      align-items: center;
      margin-top: 48px;
    }

    .gm-cycle {
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 16px;
      margin-top: 48px;
    }

    .gm-features {
      grid-template-columns: repeat(6, minmax(0, 1fr));
      gap: 16px;
      margin-top: 16px;
    }

    .gm-feature:nth-child(-n + 2) {
      grid-column: span 3;
    }

    .gm-feature:nth-child(n + 3) {
      grid-column: span 2;
    }
  }

  @media screen and (min-width: 1440px) {
    .gm-inner {
      padding: 140px 0 88px;
    }

    .gm-mark {
      width: 84px;
      height: 84px;
    }

    .gm-lockup {
      gap: 22px;
    }

    .gm-title {
      font-size: 84px;
    }

    .gm-tagline {
      margin-top: 22px;
      font-size: 32px;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .gm-orb,
    .gm-btn {
      animation: none;
      transition: none;
    }
  }
</style>
