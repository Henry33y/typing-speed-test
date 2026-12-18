<script>
import data from "../data/data.json"

export default{
  data(){
    return{
      wpm: 0,
      accuracy: 0,
      correctChars: 0,
      incorrectChars: 0,
      time: 60,
      timer: null,
      selectedDifficulty: "hard",
      selectedMode: "timed",
      textData: "",
      started: false,
      userInput: "",
    }
  },
  methods: {
    getRandomNumber(min, max) {
      return Math.floor(Math.random() * (max - min + 1)) + min
    },
    handleDifficultySelect(difficulty){
      this.selectedDifficulty = difficulty
      this.textData = data[this.selectedDifficulty][this.getRandomNumber(0, data[this.selectedDifficulty].length - 1)]
      console.log(this.textData)
    },
    handleModeSelect(mode){
      this.selectedMode = mode
      this.time = mode == "timed" ? "60" : "00"  
    },
    handleStart(){
      if (this.timer !== null) return
      if (this.started) return
      
      this.started = true

      this.$nextTick(()=>{
        this.$refs.textArea.focus()
      })

      if(this.selectedMode === 'timed'){
        this.timer = setInterval(()=>{
          this.time--
          if (this.time <= 0) {
            this.time = 0
            this.handleTimeup()
          }
          
        }, 1000)
      }
    },
    handleStop(){
      clearInterval(this.timer)
      this.time = 60
      this.timer = null
      this.started = false
    },
    handleRestart(){
      this.handleReset()
      this.handleDifficultySelect(this.selectedDifficulty)
      this.handleStart()
    },
    handleInput(){
      const expectedText = this.textData.text
      const typedText = this.userInput

      this.correctChars = [...typedText].filter(
        (char, index) => char === expectedText[index]
      ).length
      this.incorrectChars = [...typedText].filter(
        (char, index) => char !== expectedText[index]
      ).length

      this.accuracy = typedText.length > 0 ? Math.round((this.correctChars/typedText.length) * 100) : 0

      const elapsedTime = 60 - this.time
      this.wpm = elapsedTime > 0 ? Math.round((this.correctChars / 5) / (elapsedTime / 60)) : 0

      if (
        this.selectedMode === "passage" &&
        this.userInput.length >= this.textData.text.length
      ) {
        this.handleTimeup()
      }
    },
    handleReset(){
      this.handleStop()

      this.userInput = ""
      this.wpm = 0
      this.accuracy = 0
      this.correctChars = 0
      this.incorrectChars = 0

      this.time = this.selectedMode == 'timed' ? 60 : 0
    },
    handleTimeup(){
      this.handleStop()
    }
  },
  mounted(){
    this.handleDifficultySelect(this.selectedDifficulty)
  },
  beforeUnmount(){
    this.handleStop()
  }
}
</script>

<template>
  <header class="space-between">
    <div class="logo-container">
      <img src="\assets\images\logo-large.svg" alt="logo">
    </div>
    <div class="personalBest-container">
      <img src="\assets\images\icon-personal-best.svg" alt="personal best icon" style="margin-right: 10px">
      <span class="grey">Personal best: <span class="small white-text">92 WPM</span></span>
    </div>
  </header>
  <main>
    <div class="d-flex space-between heading-options-container">
      <div class="d-flex w-35 space-between grey">
        <div class="grey">WPM: <span class="white-text weight-700 spPadding">{{wpm}}</span></div>|
        <div class="grey">Accuracy: <span class="white-text weight-700">{{accuracy}}%</span></div>|
        <div class="grey">Time: <span class="white-text weight-700">0:{{ time }}</span></div>
      </div>
      <div class="d-flex w-60 gap grey">
        <div class="grey">Difficulty: 
          <button @click="handleDifficultySelect('easy')" class="difficulty option-btn m-right" :class="{selected: selectedDifficulty == 'easy'}">Easy</button>
          <button @click="handleDifficultySelect('medium')" class="difficulty option-btn m-right" :class="{selected: selectedDifficulty == 'medium'}">Medium</button>
          <button @click="handleDifficultySelect('hard')" class="difficulty option-btn" :class="{selected: selectedDifficulty == 'hard'}">Hard</button>
        </div>|
        <div class="grey">Mode: 
          <button @click="handleModeSelect('timed')" class="mode option-btn m-right" :class="{selected: selectedMode == 'timed'}">Timed (60s)</button>
          <button @click="handleModeSelect('passage')" class="mode option-btn" :class="{selected: selectedMode == 'passage'}">Passage</button>
        </div>
      </div>
    </div>
    <div id="typingSection" class="">
      <div id="overlay" class="center-flex" v-show="!started">
        <div class="center-align white-text">
          <button class="white-text" id="startTyping-button" @click="handleStart">Start Typing Test</button>
          <p>Or click the text and start typing</p>
        </div>
      </div>
      <div id="typingText" class="white-text">
        <span v-for="(char, index) in textData.text" :key="index" :class="{
          correct: userInput[index] == char && index < userInput.length,
          incorrect: userInput[index] != char && index < userInput.length
        }">
          {{ char }}
        </span>
      </div>
      <div><textarea id="textArea" ref="textArea" autofocus v-model="userInput" @input="handleInput"></textarea></div>
      <div id="restartSection" class="center-flex">
        <button id="restartBtn" class="white-text" @click="handleRestart">Restart
          <img id="restartIcon" src="\assets\images\icon-restart.svg" alt="">
        </button>
      </div>
    </div>
  </main>

  

  

  <!-- Test Complete Start -->

  <!-- Test Complete!
  Solid run. Keep pushing to beat your high score. -->

  <!-- WPM: WPM -->
  <!-- Accuracy: Accuracy -->
  <!-- Characters: Correct/Incorrect -->

  <!-- Go Again -->
  
  <!-- Test Complete End -->
</template>

<style scoped>
  header{
    margin-bottom: 40px;
  }
  .heading-options-container{
    border-bottom: 1px solid var(--Neutral-800);
    padding-bottom: 30px;
  }
  #typingSection{
    padding: 30px 40px;
    position: relative;
  }
  #overlay{
    position: absolute;
    width: 100%;
    height: 100%;
    top: 0;
    left: 0;
    backdrop-filter: blur(3px);
    background-color: rgba(0, 0, 0, 0.10);
  }
  #startTyping-button{
    background-color: var(--Blue-600);
    border: 0;
    padding: 10px 16px;
    border-radius: 5px;
  }
  #typingText{
    font-size: 1.8em;
  }
  .option-btn{
    background-color: transparent;
    color: white;
    border: 1px solid var(--Neutral-500);
    padding: 4px 8px;
    border-radius: 3px;
    cursor: pointer;
  }
  .gap{
    gap: 10px;
  }
  .m-right{
    margin-right: 8px;
  }
  .selected{
    color: var(--Blue-600);
    border-color: var(--Blue-600);
  }
  #restartBtn{
    font-size: 1.05em;
    background-color: var(--Neutral-800);
    border: 0;
    padding: 10px 15px;
    border-radius: 5px;
  }
  #restartSection{
    border-top: 1px solid var(--Neutral-500);
    padding: 30px;
    margin-top: 40px;
  }
  #restartIcon{
    margin-left: 10px;
  }
  .correct{
    color: var(--Green-500);
  }
  .incorrect{
    color: var(--Red-500);
    text-decoration: underline;
  }
</style>
