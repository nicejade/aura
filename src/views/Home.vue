<template>
  <main class="page-container" role="main">
    <Banner />
    <GainMore />
    <Wechats />
    <ScrollReveal />
    <NiceShare />
    <AgentRoam />
    <WisdomAtlas />
    <GPTWordbook />
    <LifeSpent />
    <PlayArcade />
    <BlueOSDocs />
    <ScrollZoom />
    <WechatMarkdown />
    <OpenSource />
    <HorizontalScroll />
    <FAQSection />
    <Elevator />
    <Footer />
  </main>
</template>

<script>
import Banner from './../components/Banner.vue'
import GainMore from '../components/GainMore.vue'
import ScrollReveal from '../components/ScrollReveal.vue'
import Wechats from '../components/Wechats.vue'
import GPTWordbook from './../components/GPTWordbook.vue'
import WisdomAtlas from '../components/WisdomAtlas.vue'
import LifeSpent from '../components/LifeSpent.vue'
import PlayArcade from '../components/PlayArcade.vue'
import BlueOSDocs from '../components/BlueOSDocs.vue'
import ScrollZoom from './../components/ScrollZoom.vue'
import WechatMarkdown from '../components/WechatMarkdown.vue'
import OpenSource from '../components/OpenSource.vue'
import HorizontalScroll from '../components/HorizontalScroll.vue'
import NiceShare from '../components/NiceShare.vue'
import AgentRoam from '../components/AgentRoam.vue'
import FAQSection from './../components/FAQSection.vue'
import Elevator from './../components/Elevator.vue'
import Footer from './../components/Footer.vue'

export default {
  name: 'Home',

  data() {
    return {}
  },

  components: {
    Banner,
    GainMore,
    ScrollReveal,
    ScrollZoom,
    WechatMarkdown,
    Wechats,
    OpenSource,
    HorizontalScroll,
    NiceShare,
    AgentRoam,
    LifeSpent,
    PlayArcade,
    BlueOSDocs,
    Footer,
    Elevator,
    GPTWordbook,
    WisdomAtlas,
    FAQSection
  },

  computed: {},

  methods: {}
}
</script>
