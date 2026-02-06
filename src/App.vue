<script setup>

import { computed, onMounted, ref, watch } from 'vue';

import JSConfetti from 'js-confetti'

const jsConfetti = new JSConfetti()

let intervalId = null

const colors = ref(null)

const board = ref(null)

const score = ref(0)

const finish = ref(false)

const highScore = ref(localStorage.getItem('color-game-vito-high-score') || 0)

const time = ref(10)

const changeColor = (color, amount) => color >= 128 ? color - amount : color + amount

const genColors = () => {
    const goodColor = [Math.floor(Math.random() * 256), Math.floor(Math.random() * 256), Math.floor(Math.random() * 256)]

    console.log(getFactor.value)

    const wrongColor = [...goodColor.map(color => changeColor(color, getFactor.value))]

    return {
        goodColor: `rgb(${goodColor[0]}, ${goodColor[1]}, ${goodColor[2]})`,
        wrongColor: `rgb(${wrongColor[0]}, ${wrongColor[1]}, ${wrongColor[2]})`
    }
}

const genBoard = (length) => {
    let board = []

    const randomIndex = Math.floor(Math.random() * length)

    for (let index = 0; index < length; index++) {
        board.push(
            {
                id: `cell-${index}`,
                color: index === randomIndex ? colors.value.wrongColor : colors.value.goodColor
            }
        )
    }

    return board
}

const newRound = () => {
    time.value = 10

    colors.value = genColors()

    board.value = genBoard(getLength.value)

    countDown()
}

const endGame = () => {
    clearInterval(intervalId)
    if (parseInt(highScore.value) < score.value) {
            highScore.value = score.value
            localStorage.setItem('color-game-vito-high-score', score.value)
            jsConfetti.addConfetti()
        }
    finish.value = true
}

const handleClick = (clickedId) => {
    if (board.value.find(cell => cell.id === clickedId).color === colors.value.wrongColor) {
        score.value += 1

        newRound()
    }

    else {
        endGame()
    }
}

const reset = () => {
    score.value = 0

    finish.value = false

    time.value = 0

    newRound()
}

const countDown = () => {
    clearInterval(intervalId)
    intervalId = setInterval(() => {
        time.value -= 1
    }, 1_000)
}

const boardGrid = computed(() => `grid-template-columns: repeat(${Math.sqrt(getLength.value)}, auto); grid-template-rows: repeat(${Math.sqrt(getLength.value)}, auto);`)

const getFactor = computed(() => 20 + 50 * Math.exp(-0.15 * score.value))

const getLength = computed(() => score.value >= 20 ? 16 : score.value < 10 ? 4 : 9)

watch(
    time,
    (newVal) => {
        if(newVal === 0) {
            endGame()
        }
    }
)

onMounted(() => {
    newRound()
})

</script>

<template>
    <template v-if="!finish">
        <div style="display: flex; align-items: center; justify-content: space-between; width: 100%; padding-bottom: 40px;">
            <b>Score : {{ score }}</b>

            <b>Timer : {{ time }}</b>
        </div>

        <div class="board" :style="boardGrid">
            <div
                v-for="cell in board"
                :key="`${cell.id}-${score}`"
                @click="handleClick(cell.id)"
                class="cell"
                :style="`background-color: ${cell.color};`"
            />
        </div>
    </template>

    <template v-if="finish">
        <h1>Score : {{ score }}</h1>

        <h2>High score : {{ highScore }}</h2>

        <button style="width: 100%;" @click="reset">Recommencer</button>
    </template>
</template>

<style>

.board {
    display: grid;
    gap: 12px;
    justify-content: center;
    margin: 0 auto;
}

.cell {
    width: 80px;
    height: 80px;
    border-radius: 1000px;
    animation: pop-in 0.4s cubic-bezier(0.34, 1.56, 0.64, 1) both;
    cursor: pointer;
}

@keyframes pop-in {
    0% {
        transform: scale(0);
        opacity: 0;
    }
    100% {
        transform: scale(1);
        opacity: 1;
    }
}

</style>
