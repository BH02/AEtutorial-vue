<template>
  <div ref="swiperEl" class="swiper topPic">
    <div class="swiper-wrapper">
      <div v-for="pic in picList" :key="pic.id" class="swiper-slide">
        <img :src="pic.url">
      </div>
    </div>
    <div class="swiper-pagination"></div>
  </div>
</template>
<script>
import Swiper from 'swiper'
import { Autoplay, Pagination } from 'swiper/modules/index.mjs'
import 'swiper/swiper.css'
import 'swiper/modules/pagination.css'

export default {
  name: 'carrousel',
  data() {
    return {
      picList: [
        {
          id: '00',
          url: require('../assets/slide_1.gif')
        },
        {
          id: '01',
          url: require('../assets/loop2.png')
        },
        {
          id: '02',
          url: require('../assets/loop3.png')
        },
        {
          id: '03',
          url: require('../assets/slide_10.gif')
        },
        {
          id: '04',
          url: require('../assets/slide_7.gif')
        }
      ]
    }
  },
  mounted() {
    this.swiperInstance = new Swiper(this.$refs.swiperEl, {
      modules: [Autoplay, Pagination],
      loop: true,
      autoplay: { delay: 3000 },
      pagination: {
        el: this.$refs.swiperEl.querySelector('.swiper-pagination'),
        clickable: true
      }
    })
    this.swiperInstance.slideTo(3, 1000, false)
  },
  beforeDestroy() {
    if (this.swiperInstance) {
      this.swiperInstance.destroy(true, true)
      this.swiperInstance = null
    }
  }
}
</script>
<style scoped>
.topPic{
    width: 80%;
    height: 40vh;
    overflow: hidden;
    margin: 0 auto;
    border-radius: 1vw;
}
.swiper-slide{
    width: 100%;
}
.swiper-slide>img{
    width: 100%;
}
</style>
