<template>
  <section
    class="wm-section w-full bg-[#FAFBFC] desktop:bg-white flex flex-col items-start desktop:items-center tablet:px-[16px] laptop:px-[32px]"
    aria-label="公众号 Markdown 排版展示区">

    <div
      class="flex flex-row w-full !items-center module-warpper tablet:mt-[30px] laptop:mt-[58px] desktop:mt-[160px] tablet:mb-[16px] laptop:mb-[34px] desktop:mb-[80px]">
      <h2 class="font-medium large-title vivo-blod-font" id="wechat-markdown-title">公众号排版</h2>
    </div>

    <article
      class="wm-intro w-full desktop:w-[1200px] mb-[16px] laptop:mb-[32px] desktop:mb-[60px] bg-white rounded-[20px] desktop:rounded-[30px] p-[24px] laptop:p-[40px] desktop:p-[60px]"
      role="article" aria-labelledby="wechat-markdown-intro-title">
      <div class="flex flex-col desktop:flex-row items-center gap-[30px] laptop:gap-[50px]">
        <div class="flex-1 text-left desktop:my-auto">
          <h3
            class="tablet:text-[20px] text-[48px] laptop:text-[58px] tablet:leading-[32px] leading-[1.2] vivo-blod-font font-medium mb-[16px] laptop:mb-[20px] desktop:mb-[24px] text-[#1D1D1F]"
            id="wechat-markdown-intro-title">
            <a class="gradient-text" href="https://wechat.jeffjade.com/" target="_blank" rel="noopener noreferrer"
              aria-label="访问公众号 Markdown 排版">
              WeChat Markdown
            </a>
          </h3>
          <div
            class="tablet:text-[14px] text-[18px] laptop:text-[20px] tablet:leading-[24px] leading-[36px] text-[#86868B] desktop:text-[#666666]">
            免费网页编辑器：用 Markdown 写公众号文章，右侧即时预览近似微信的排版，再一键复制到公众号后台。也支持知乎与稀土掘金。无需账号，全程在浏览器完成。
          </div>
          <div class="flex flex-wrap gap-[12px] mt-[24px]">
            <span class="wm-tag">免费 · 无需账号</span>
            <span class="wm-tag">一键复制到公众号</span>
            <span class="wm-tag">微信 / 知乎 / 掘金</span>
            <span class="wm-tag">主题与代码高亮</span>
          </div>
        </div>

        <div class="flex items-center justify-center flex-1 wm-visual" aria-hidden="true">
          <div class="wm-editor">
            <div class="wm-chrome">
              <span class="wm-dot wm-dot-red"></span>
              <span class="wm-dot wm-dot-amber"></span>
              <span class="wm-dot wm-dot-green"></span>
              <span class="wm-chrome-title">Markdown → 公众号</span>
              <span class="wm-copy">复制</span>
            </div>
            <div class="wm-panes">
              <div class="wm-source">
                <p class="wm-source-line wm-line-1">
                  <span class="wm-token-h">#</span>
                  心中无尘
                </p>
                <p class="wm-source-line wm-line-2">
                  <span class="wm-token-b">**</span>专注内容
                  <span class="wm-token-b">**</span>
                </p>
                <p class="wm-source-line wm-line-3">
                  <span class="wm-token-li">-</span>
                  一键排版
                </p>
                <p class="wm-source-line wm-line-4">
                  <span class="wm-token-q">&gt;</span>
                  码字入神
                  <span class="wm-caret"></span>
                </p>
              </div>
              <div class="wm-preview">
                <p class="wm-preview-line wm-preview-h wm-line-1">心中无尘</p>
                <p class="wm-preview-line wm-preview-p wm-line-2"><strong>专注内容</strong></p>
                <p class="wm-preview-line wm-preview-li wm-line-3">一键排版</p>
                <p class="wm-preview-line wm-preview-q wm-line-4">码字入神</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </article>

    <div class="wm-grid-container w-full desktop:w-[1200px] mb-[16px] laptop:mb-[32px] desktop:mb-[160px]">
      <div class="wm-grid">
        <a
          v-for="(entry, index) in entries"
          :key="entry.name"
          class="wm-card"
          :class="`wm-card-${index + 1}`"
          :href="entry.url"
          target="_blank"
          rel="noopener noreferrer"
          :aria-label="`前往${entry.name}：${entry.badge}`">
          <div class="wm-card-accent" :style="{ background: entry.accent }"></div>
          <div class="wm-card-body">
            <div class="wm-card-header">
              <span class="wm-card-icon" aria-hidden="true">{{ entry.icon }}</span>
              <span class="wm-card-count">{{ entry.badge }}</span>
            </div>
            <strong class="wm-card-name">{{ entry.name }}</strong>
            <span class="wm-card-name-en">{{ entry.nameEn }}</span>
            <p class="wm-card-desc">{{ entry.desc }}</p>
          </div>
        </a>
      </div>
    </div>
  </section>
</template>

<script>
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger.js'
import { isSmallerScreen } from '../helper/utils'
gsap.registerPlugin(ScrollTrigger)

const ENTRIES = [
  {
    name: '打开编辑器',
    nameEn: 'Editor',
    icon: '✎',
    badge: '即开即写',
    desc: '左侧撰写 Markdown，右侧即时预览公众号排版，浏览器内完成。',
    url: 'https://wechat.jeffjade.com/',
    accent: 'linear-gradient(135deg, #07C160 0%, #34D399 100%)'
  },
  {
    name: '使用指南',
    nameEn: 'Guide',
    icon: '☰',
    badge: '三分钟',
    desc: '打开、撰写、换主题、复制粘贴到公众号后台，大约三分钟上手。',
    url: 'https://wechat.jeffjade.com/guide.html',
    accent: 'linear-gradient(135deg, #0ea5e9 0%, #38bdf8 100%)'
  },
  {
    name: '常见问题',
    nameEn: 'FAQ',
    icon: '?',
    badge: '问答',
    desc: '外链、图片、列表层级与粘贴兼容性：发布前把坑先看清楚。',
    url: 'https://wechat.jeffjade.com/faq.html',
    accent: 'linear-gradient(135deg, #f59e0b 0%, #fbbf24 100%)'
  },
  {
    name: '主题样式',
    nameEn: 'Themes',
    icon: '◇',
    badge: '可换肤',
    desc: '自定义排版主题与代码高亮，让预览更贴近最终发布效果。',
    url: 'https://wechat.jeffjade.com/',
    accent: 'linear-gradient(135deg, #8b5cf6 0%, #c4b5fd 100%)'
  },
  {
    name: '多平台复制',
    nameEn: 'Platforms',
    icon: '⇢',
    badge: '三端',
    desc: '微信公众号、知乎、稀土掘金：切换预览后一键复制到对应编辑器。',
    url: 'https://wechat.jeffjade.com/about.html',
    accent: 'linear-gradient(135deg, #ff4582 0%, #fb7185 100%)'
  },
  {
    name: '开源仓库',
    nameEn: 'GitHub',
    icon: '</>',
    badge: '开源',
    desc: '基于 markdown-nice 独立部署与维护，代码在 GitHub 开源。',
    url: 'https://github.com/nicejade/markdown-nice',
    accent: 'linear-gradient(135deg, #334155 0%, #64748b 100%)'
  }
]

export default {
  name: 'WechatMarkdown',

  data() {
    return {
      entries: Object.freeze(ENTRIES)
    }
  },

  created() {
    this.$nextTick(() => {
      if (isSmallerScreen()) return
      this.addDynamicAnimate()
    })
  },

  methods: {
    addDynamicAnimate() {
      gsap.from('.wm-intro', {
        scrollTrigger: {
          trigger: '.wm-intro',
          markers: false,
          start: 'top 80%',
          end: 'bottom 200px',
          toggleActions: 'restart none none reverse'
        },
        duration: 0.8,
        y: 80,
        opacity: 0,
        ease: 'power2.out'
      })

      const editorTl = gsap.timeline({
        scrollTrigger: {
          trigger: '.wm-editor',
          markers: false,
          start: 'top 80%',
          end: 'bottom 200px',
          toggleActions: 'restart none none reverse'
        }
      })

      editorTl.from('.wm-editor', {
        duration: 0.7,
        y: 36,
        scale: 0.92,
        opacity: 0,
        ease: 'back.out(1.4)'
      })

      gsap.from('.wm-tag', {
        scrollTrigger: {
          trigger: '.wm-intro',
          markers: false,
          start: 'top 80%',
          end: 'bottom 200px',
          toggleActions: 'restart none none reverse'
        },
        duration: 0.45,
        y: 16,
        opacity: 0,
        stagger: 0.08,
        delay: 0.25,
        ease: 'power2.out'
      })

      const cards = gsap.utils.toArray('.wm-card')
      cards.forEach((card, index) => {
        const row = Math.floor(index / 3)
        const col = index % 3
        const originX = (col - 1) * 18
        const originY = row === 0 ? -36 : 36

        gsap.from(card, {
          scrollTrigger: {
            trigger: card,
            markers: false,
            start: 'top 88%',
            end: 'bottom 200px',
            toggleActions: 'restart none none reverse'
          },
          duration: 0.7,
          y: originY,
          x: originX,
          opacity: 0,
          scale: 0.88,
          ease: 'back.out(1.4)',
          delay: index * 0.07
        })
      })
    }
  }
}
</script>

<style scoped lang="scss">
.wm-section {
  isolation: isolate;
}

.wm-intro {
  border: 1px solid rgba(15, 23, 42, 0.06);
  box-shadow: 0 10px 30px rgba(17, 24, 39, 0.06);
  transition: box-shadow 0.3s ease, transform 0.3s ease, border-color 0.2s ease;

  &:hover {
    transform: translateY(-4px);
    border-color: rgba(7, 193, 96, 0.22);
    box-shadow: 0 24px 50px rgba(7, 193, 96, 0.12);
  }
}

.wm-tag {
  display: inline-block;
  padding: 6px 14px;
  background: #f5f5f7;
  color: #5f6368;
  border-radius: 999px;
  font-size: 13px;
  font-weight: 500;
  cursor: default;
  border: 1px solid rgba(15, 23, 42, 0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease, background 0.2s ease, color 0.2s ease;

  &:hover {
    transform: translateY(-2px);
    background: #eefbf4;
    color: #067d40;
    box-shadow: 0 6px 16px rgba(7, 193, 96, 0.12);
  }
}

.wm-visual {
  min-height: 200px;
  width: 100%;
}

.wm-editor {
  width: 100%;
  max-width: 420px;
  border-radius: 18px;
  overflow: hidden;
  background: #ffffff;
  border: 1px solid rgba(15, 23, 42, 0.08);
  box-shadow:
    0 18px 40px rgba(17, 24, 39, 0.1),
    0 0 0 1px rgba(7, 193, 96, 0.06);
}

.wm-chrome {
  display: flex;
  align-items: center;
  gap: 6px;
  height: 36px;
  padding: 0 12px;
  background: linear-gradient(180deg, #f8faf9, #eef4f0);
  border-bottom: 1px solid rgba(15, 23, 42, 0.06);
}

.wm-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

.wm-dot-red {
  background: #ff5f57;
}

.wm-dot-amber {
  background: #febc2e;
}

.wm-dot-green {
  background: #28c840;
}

.wm-chrome-title {
  flex: 1;
  margin-left: 8px;
  font-size: 11px;
  letter-spacing: 0.04em;
  color: #86868b;
}

.wm-copy {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 22px;
  padding: 0 10px;
  border-radius: 999px;
  background: #07c160;
  color: #ffffff;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.04em;
  box-shadow: 0 4px 10px rgba(7, 193, 96, 0.28);
  animation: wm-copy-pulse 2.8s ease-in-out infinite;
}

.wm-panes {
  display: grid;
  grid-template-columns: 1fr 1fr;
  min-height: 168px;
}

.wm-source {
  padding: 14px 12px;
  background:
    linear-gradient(180deg, #fbfdfb, #f4f7f5);
  border-right: 1px dashed rgba(15, 23, 42, 0.08);
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 12px;
  line-height: 1.7;
  color: #334155;
}

.wm-source-line,
.wm-preview-line {
  margin: 0 0 8px;
  white-space: nowrap;
  animation: wm-line-in 0.45s ease-out both;
}

.wm-line-1 {
  animation-delay: 0.15s;
}

.wm-line-2 {
  animation-delay: 0.4s;
}

.wm-line-3 {
  animation-delay: 0.65s;
}

.wm-line-4 {
  animation-delay: 0.9s;
}

@keyframes wm-line-in {
  from {
    opacity: 0;
    transform: translateY(6px);
  }

  to {
    opacity: 1;
    transform: none;
  }
}

.wm-token-h {
  color: #0ea5e9;
  font-weight: 700;
  margin-right: 4px;
}

.wm-token-b {
  color: #ff4582;
}

.wm-token-li {
  color: #07c160;
  font-weight: 700;
  margin-right: 6px;
}

.wm-token-q {
  color: #86868b;
  margin-right: 6px;
}

.wm-caret {
  display: inline-block;
  width: 1.5px;
  height: 12px;
  margin-left: 3px;
  background: #07c160;
  vertical-align: -1px;
  animation: wm-caret-blink 1s steps(1) infinite;
}

.wm-preview {
  position: relative;
  padding: 14px 14px 14px 16px;
  background: #ffffff;
}

.wm-preview::before {
  content: '';
  position: absolute;
  left: 0;
  top: 12px;
  bottom: 12px;
  width: 3px;
  border-radius: 999px;
  background: linear-gradient(180deg, #07c160, #34d399);
}

.wm-preview-line {
  margin: 0 0 8px;
}

.wm-preview-h {
  font-size: 15px;
  font-weight: 700;
  color: #1d1d1f;
  letter-spacing: 0.02em;
}

.wm-preview-p {
  font-size: 12px;
  color: #3d3d3d;
}

.wm-preview-li {
  position: relative;
  padding-left: 12px;
  font-size: 12px;
  color: #3d3d3d;
}

.wm-preview-li::before {
  content: '';
  position: absolute;
  left: 0;
  top: 6px;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #07c160;
}

.wm-preview-q {
  margin: 0;
  padding: 4px 8px;
  font-size: 12px;
  color: #5f6368;
  background: #f5f5f7;
  border-left: 2px solid #07c160;
  border-radius: 0 6px 6px 0;
}

@keyframes wm-caret-blink {
  0%,
  49% {
    opacity: 1;
  }

  50%,
  100% {
    opacity: 0;
  }
}

@keyframes wm-copy-pulse {
  0%,
  100% {
    transform: scale(1);
    box-shadow: 0 4px 10px rgba(7, 193, 96, 0.28);
  }

  50% {
    transform: scale(1.05);
    box-shadow: 0 6px 16px rgba(7, 193, 96, 0.4);
  }
}

.wm-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 16px;

  @media screen and (min-width: 768px) {
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
  }
}

.wm-card {
  position: relative;
  overflow: hidden;
  background: #ffffff;
  border: 1px solid rgba(15, 23, 42, 0.06);
  border-radius: 20px;
  box-shadow: 0 8px 24px rgba(17, 24, 39, 0.05);
  cursor: pointer;
  text-decoration: none;
  color: inherit;
  display: block;
  transition:
    transform 0.32s cubic-bezier(0.34, 1.56, 0.64, 1),
    box-shadow 0.32s ease,
    border-color 0.2s ease;

  &:hover {
    transform: translateY(-6px);
    box-shadow: 0 20px 44px rgba(7, 193, 96, 0.14);
    border-color: rgba(7, 193, 96, 0.2);

    .wm-card-accent {
      height: 4px;
    }

    .wm-card-icon {
      transform: scale(1.12);
      color: #067d40;
    }
  }

  &:focus-visible {
    outline: 2px solid rgba(7, 193, 96, 0.5);
    outline-offset: 2px;
  }
}

.wm-card-accent {
  height: 3px;
  width: 100%;
  transition: height 0.3s ease;
}

.wm-card-body {
  padding: 20px 18px 22px;

  @media screen and (min-width: 1440px) {
    padding: 22px 20px 26px;
  }
}

.wm-card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 14px;
}

.wm-card-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 32px;
  height: 32px;
  font-size: 16px;
  font-weight: 700;
  color: #067d40;
  background: #eefbf4;
  border-radius: 10px;
  letter-spacing: -0.04em;
  transition: transform 0.3s ease, color 0.2s ease;
}

.wm-card-count {
  font-size: 13px;
  font-weight: 600;
  color: #86868b;
  background: #f5f5f7;
  padding: 3px 10px;
  border-radius: 999px;
  letter-spacing: 0.02em;
}

.wm-card-name {
  display: block;
  font-size: 18px;
  font-weight: 700;
  color: #1d1d1f;
  line-height: 1.3;
  margin-bottom: 2px;
  font-family: 'VIVO-FONT-WEB-BOLD', sans-serif;

  @media screen and (min-width: 1440px) {
    font-size: 20px;
  }
}

.wm-card-name-en {
  display: block;
  font-size: 12px;
  color: #86868b;
  letter-spacing: 0.04em;
  margin-bottom: 10px;
}

.wm-card-desc {
  font-size: 13px;
  line-height: 1.6;
  color: #86868b;
  margin: 0;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;

  @media screen and (min-width: 1440px) {
    font-size: 14px;
  }
}

@media screen and (max-width: 767px) {
  .wm-section {
    background: #fafbfc;
  }

  .wm-card {
    border-radius: 16px;
  }

  .wm-card-body {
    padding: 16px 14px 18px;
  }

  .wm-editor {
    max-width: 100%;
    border-radius: 14px;
  }

  .wm-panes {
    min-height: 132px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .wm-caret,
  .wm-copy,
  .wm-source-line,
  .wm-preview-line {
    animation: none;
  }

  .wm-intro,
  .wm-card,
  .wm-tag {
    transition: none;
  }
}
</style>
