<script setup>
import ProfileHeader from '../components/ProfileHeader.vue'
import SocialLinks from '../components/SocialLinks.vue'
import SupportCard from '../components/SupportCard.vue'
import TabNavigation from '../components/TabNavigation.vue'
import CreatorCard from '../components/CreatorCard.vue'
import GamingCard from '../components/GamingCard.vue'
import profileImage from '../assets/profile.png'
import supportImage from '../assets/support.png'
import yesStyleImage from '../assets/beauty/yesstyle.jpg'
import flowerKnowsImage from '../assets/beauty/flowerknows.jpg'
import sheinImage from '../assets/beauty/shein.jpg'
import gleGlowImage from '../assets/beauty/gleglow.jpeg'
import asphaltImage from '../assets/games/asphalt.jpg'
import valorantImage from '../assets/games/valorant.jpg'
import robloxImage from '../assets/games/roblox.png'
import narakaImage from '../assets/games/naraka.jpg'
import mlbbImage from '../assets/games/mlbb.jpg'
import genshinImage from '../assets/games/genshin.jpg'
import playstationImage from '../assets/games/playstation.jpg'
import nteImage from '../assets/games/NTE.png'
import pokemonImage from '../assets/games/pokemon.png'
import steamImage from '../assets/games/steam.jpeg'

import { ref } from 'vue'

const tabOrder = ['beauty', 'gaming']
const activeTab = ref('beauty')
const slideDirection = ref('forward')

const changeTab = (tab) => {
  if (tab === activeTab.value) return
  slideDirection.value = tabOrder.indexOf(tab) > tabOrder.indexOf(activeTab.value) ? 'forward' : 'back'
  activeTab.value = tab
}

const creatorCodes = [
  {
    name: 'YesStyle',
    background: yesStyleImage,
    links: [
      {
        text: 'Code: MOSHU87000',
        url: 'https://www.yesstyle.com/en/home.html?rco=MOSHU87000&utm_term=MOSHU87000&utm_medium=Influencer&utm_source=dynamic&mcg=influencer'
      },
      {
        text: 'Be a YesStyle Influencer ✨',
        url: 'https://www.yesstyle.com/en/influencers.html?irirco=MOSHU87000&utm_term=MOSHU87000&utm_medium=infreferral&mcg=influencer&utm_source=influencer&utm_campaign=iriprivate'
      }
    ]
  },

  {
    name: 'Flower Knows',
    background: flowerKnowsImage,
    links: [
      {
        text: 'Code: MOSHU87000',
        url: 'https://flowerknows.co/?ref=MOSHU87000'
      }
    ]
  },

  {
    name: 'SHEIN', background: sheinImage,
    links: [{ text: 'Code: MOSHU87000', url: 'https://ph.shein.com/ark/10830?test=5051&url_from=affiliate_koc_4014335675&scene=1&ad_type=KOC&language=en&siteuid=ph&version_bid=101804616,101804641&version_eid=100693341&landing_page_id=10830&ad_test_id=45475&campaign=picklist&koc_id=4014335675&picks_delivery_id=2412620&requestId=olw-5dbsviidw70k&tv_b=2&behaviorId=picklist.f7ac6599-7c83-4cf6-b6db-9ae1a4dbdd01&onelink=12/4p5fa4s91mcz&campaign_id=540' }]
  },
  {
    name: 'Gle Glow', background: gleGlowImage,
    links: [{ text: 'Shop with a discount', url: 'https://gleglow.com/?aff=2098' }]
  }
]

const gamingProfiles = [
  {
    name: 'Genshin Impact',
    background: genshinImage,
    information: [
      ['UID', '812241858'],
      ['Server', 'Asia']
    ],
    button: {
      text: 'View Showcase',
      url: 'https://enka.network/u/812241858/'
    }
  },
  {
    name: 'Playstation Profiles',
    background: playstationImage,
    links: [
      {
        text: 'moshzmanzu - ASIA',
        url: 'https://profile.playstation.com/moshzmanzu'
      },
      {
        text: 'umochz - US',
        url: 'https://profile.playstation.com/umochz'
      }
    ]
  },

  { name: 'Valorant', background: valorantImage, information: [['Riot ID', 'moshu#manzu'], ['Platform', 'PC']], button: { text: 'Tracker Profile', url: 'https://tracker.gg/valorant/profile/riot/moshu%23manzu/overview?platform=pc&playlist=competitive&season=4c4b8cff-43eb-13d3-8f14-96b783c90cd2' } },
  { name: 'Mobile Legends', background: mlbbImage, information: [['UID', '394809336(3818)'], ['IGN', 'Moshu']] },
  { name: 'Naraka: Bladepoint', background: narakaImage, information: [['ID', '1264200110178'], ['IGN', 'umochz'], ['Platform', 'PlayStation']] },
  { name: 'Asphalt Legends', background: asphaltImage, information: [['ID', 'u-02d731'], ['IGN', 'moshumanzu'], ['Platform', 'PlayStation']]},
  { name: 'Roblox', background: robloxImage, information: [['Username', 'Moshumanzu'], ['Platform', 'PlayStation']]},
  { name: 'NTE', background: nteImage, information: [['-', '-'], ['Platform', 'PlayStation']]},
  { name: 'Pokemon TCG Live', background: pokemonImage, information: [['-', '-'], ['-', '-']]},
  { name: 'Steam Profile', background: steamImage, information: [['-', '-'], ['-', '-']] }
]

const profile = { image: profileImage, name: 'MOSHU', handle: '@moshumanzu', bio: 'Sugar, Spice, and Everything Nice' }
const socialLinks = [
  { label: 'Instagram', short: 'IG', url: 'https://www.instagram.com/moshumanzu' },
  { label: 'TikTok', short: 'TT', url: 'https://www.tiktok.com/@moshumanzu' },
  { label: 'YouTube', short: 'YT', url: 'https://www.youtube.com/@moshumanzu' },
  { label: 'Twitch', short: 'TW', url: 'https://www.twitch.tv/moshumanzu' },
  { label: 'Discord', short: 'DC', url: 'https://discord.com/' }
]
</script>

<template>

  <main class="page-shell">

    <ProfileHeader :profile="profile" />

    <SupportCard :image="supportImage" />

    <SocialLinks :links="socialLinks" />

    <TabNavigation
      :active-tab="activeTab"
      @change="changeTab"
    />

    <Transition :name="`tab-slide-${slideDirection}`" mode="out-in">

    <section v-if="activeTab === 'beauty'" key="beauty">

      <div class="section-heading"><span class="eyebrow">01 / BEAUTY</span><h2>Creator codes</h2><p>Little perks from brands I use!</p></div>

      <div class="cards">
        <CreatorCard
          v-for="creator in creatorCodes"
          :key="creator.name"
          :creator="creator"
        />
      </div>

    </section>

    <section v-else-if="activeTab === 'gaming'" key="gaming">

      <div class="section-heading"><span class="eyebrow">02 / PLAY</span><h2>Gaming profiles</h2><p>Find me in the worlds I keep coming back to!</p></div>

      <div class="cards">
        <GamingCard
          v-for="game in gamingProfiles"
          :key="game.name"
          :game="game"
        />
      </div>

    </section>

    </Transition>

  </main>

</template>

<style scoped>
.page-shell {
  position: relative;
  z-index: 1;
  width: min(100% - 32px, 920px);
  margin: 0 auto;
  padding: 52px 0 80px;
}

.section-heading {
  margin: 68px 0 20px;
}

.eyebrow {
  color: var(--highlight);
  font: 500 11px 'DM Mono', monospace;
}

h2 {
  margin: 8px 0 4px;
  color: var(--text);
  font-size: clamp(28px, 5vw, 42px);
  line-height: 1;
}

.section-heading p {
  margin: 0;
  color: #e8a9b8;
  font-size: 14px;
}

.cards {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px;
}

/* Tab switch: the outgoing section slides out, the incoming one slides in
   from the direction of the tab that was picked, with its cards staggered. */
.tab-slide-forward-enter-active,
.tab-slide-back-enter-active {
  transition: opacity .32s ease, transform .32s cubic-bezier(.22, 1, .36, 1);
}

.tab-slide-forward-leave-active,
.tab-slide-back-leave-active {
  transition: opacity .18s ease, transform .18s ease-in;
}

.tab-slide-forward-enter-from,
.tab-slide-back-leave-to {
  opacity: 0;
  transform: translateX(28px);
}

.tab-slide-forward-leave-to,
.tab-slide-back-enter-from {
  opacity: 0;
  transform: translateX(-28px);
}

.tab-slide-forward-enter-active .cards > *,
.tab-slide-back-enter-active .cards > * {
  animation: card-rise .42s cubic-bezier(.22, 1, .36, 1) both;
}

.cards > :nth-child(2) { animation-delay: .05s; }
.cards > :nth-child(3) { animation-delay: .1s; }
.cards > :nth-child(4) { animation-delay: .15s; }
.cards > :nth-child(5) { animation-delay: .2s; }
.cards > :nth-child(6) { animation-delay: .25s; }

@keyframes card-rise {
  from {
    opacity: 0;
    transform: translateY(14px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (prefers-reduced-motion: reduce) {
  .tab-slide-forward-enter-active,
  .tab-slide-back-enter-active,
  .tab-slide-forward-leave-active,
  .tab-slide-back-leave-active {
    transition: opacity .15s ease;
  }

  .tab-slide-forward-enter-from,
  .tab-slide-forward-leave-to,
  .tab-slide-back-enter-from,
  .tab-slide-back-leave-to {
    transform: none;
  }

  .tab-slide-forward-enter-active .cards > *,
  .tab-slide-back-enter-active .cards > * {
    animation: none;
  }
}

@media (max-width: 620px) {
  .page-shell {
    padding-top: 28px;
  }

  .cards {
    grid-template-columns: 1fr;
  }

  .section-heading {
    margin-top: 52px;
  }
}
</style>