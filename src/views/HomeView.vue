<script setup>
import {onMounted, onUnmounted, shallowRef} from "vue";
import {FontAwesomeIcon} from "@fortawesome/vue-fontawesome";

// Listed in card order, PA01 to PA20
const actions = [
  {action: '+3', discard: null},
  {action: '+3', discard: null},
  {action: '+2', discard: null},
  {action: '+2', discard: null},
  {action: '+1', discard: 2},
  {action: '+1', discard: 2},
  {action: '+3', discard: 1},
  {action: '+3', discard: 1},
  {action: '-2<', discard: null},
  {action: '-2>', discard: null},
  {action: '-3<', discard: null},
  {action: '-3>', discard: null},
  {action: '-3<', discard: 1},
  {action: '-3>', discard: 1},
  {action: '-1<', discard: 1},
  {action: '-1<', discard: 1},
  {action: '-1<', discard: 1},
  {action: '-1>', discard: 1},
  {action: '-1>', discard: 1},
  {action: '-1>', discard: 1},
]

let deck = []
const currentAction = shallowRef(null)

function next() {
  if (deck.length === 0)
    deck = [...actions]
  const index = Math.floor(Math.random() * deck.length)
  currentAction.value = deck.splice(index, 1)[0]
}

onMounted(() => document.addEventListener('keydown', next))
onUnmounted(() => document.removeEventListener('keydown', next))

next()
</script>

<template>
  <div class="wrapper user-select-none" @click="next">
    <div class="game-card rounded-4">
      <div class="game-card-text">
        {{ currentAction.action }}
      </div>
      <div class="discard rounded-3" v-if="currentAction.discard">
        <span>{{ currentAction.discard }}</span>
        <div class="cross">
          <font-awesome-icon icon="circle-xmark"/>
        </div>
      </div>
    </div>
    <div class="footer w-100 text-light justify-content-center align-items-center">
      <div class="d-flex justify-content-center"><a href="https://glaures.github.io/forestshuffle/?distributed=true" target="_new" class="link-light">{{$t('scoringApp')}}</a></div>
      <div class="d-flex justify-content-center mt-2"><router-link to="/imprint" class="link-light">{{$t('imprint')}}</router-link></div>
    </div>
  </div>
</template>


<style scoped>
.wrapper {
  position: fixed;
  display: flex;
  justify-content: center;
  align-items: center;
  top: 0;
  left: 0;
  z-index: -2;
  min-height: 100vh;
  height: 100vh;
  min-width: 100vw;
  width: 100vw;
  padding: 3vw 3vh;
  background-image: url("/img/wood.png");
  background-repeat: repeat;
  font-family: varela-round, sans-serif;
  font-weight: bold;
  color: white;
}

@font-face {
  font-family: 'varela-round';
  src: url('@/assets/fonts/VarelaRound-Regular.ttf') format('truetype');
  font-weight: normal;
  font-style: normal;
}

.game-card {
  display: flex;
  justify-content: center;
  align-items: center;
  position: absolute;
  bottom: 10vh;
  width: 94vw;
  min-width: 94vw;
  max-width: 94vw;
  height: 85vh;
  min-height: 85vh;
  max-height: 85vh;
  background-image: url("/img/card-bg.png");
  background-repeat: no-repeat;
  background-size: cover;
  box-shadow: 0 6px 8px rgba(0, 0, 0, 1),
  0 6px 20px rgba(0, 0, 0, 0.19);
  transition: all 0.3s ease;
}

.game-card-text {
  position: relative;
  display: flex;
  justify-content: center;
  text-shadow: 4px 4px black;
  font-size: 12rem;
  width: 100%
}

.discard {
  position: absolute;
  display: flex;
  justify-content: center;
  align-items: center;
  bottom: 25%;
  color: white;
  border: 4px solid white;
  min-width: 50px;
  width: 50px;
  max-width: 50px;
  min-height: 70px;
  max-height: 70px;
  font-size: 35px;
  font-weight: bold;
}

.cross {
  position: absolute;
  bottom: -25px;
  right: -24px;
  font-size: 30px;
}

.footer {
  display: block;
  position: fixed;
  bottom: 10px;
  text-wrap: nowrap;
  font-size: 11px;
  text-decoration: none;
}
</style>
