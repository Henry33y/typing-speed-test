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
      selectedDifficulty: "medium",
      selectedMode: "timed",
      textData: "",
      started: false,
      userInput: "",
      personalBest: {wpm: 0, accuracy: 0},
      testCompleted: false,
      elapsedTime: 0,
      timeRemaining: 0,
      enableBackspace: false,
      showPersonalBest: false,
      showBaseline: false,
      hasBaseline: false,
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

      this.timer = setInterval(()=>{
        this.elapsedTime++
          
        if(this.selectedMode === 'timed'){
          this.time--
          if (this.time <= 0) {
            this.time = 0
            this.handleTimeup()
          }
          
        }
      }, 1000)
    },
    handleStop(){
      clearInterval(this.timer)
      this.timer = null
      this.started = false
    },
    handleRestart(){
      this.handleReset()
      this.handleDifficultySelect(this.selectedDifficulty)
      this.handleStart()
    },
    calculatewpm(){
      this.wpm = this.elapsedTime > 0 ? Math.round((this.correctChars / 5) / (this.elapsedTime / 60)) : 0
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

      this.calculatewpm()
      
      if (this.userInput.length >= this.textData.text.length) {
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

      this.elapsedTime = 0
      this.time = this.selectedMode == 'timed' ? 60 : 0

      this.testCompleted = false
      this.showBaseline = false
      this.showPersonalBest = false
    },
    handleTimeup(){
      this.calculatewpm()

      if (!this.hasBaseline) {
        this.showBaseline = true
      }
      else if (this.wpm > this.personalBest.wpm) {
        this.showPersonalBest = true
      }
      else {
        this.showPersonalBest = false
        this.showBaseline = false
      }

      if (!this.hasBaseline || this.wpm > this.personalBest.wpm) {
        this.personalBest = {
          wpm: this.wpm,
          accuracy: this.accuracy
        }

        localStorage.setItem(
          'typingPersonalBest',
          JSON.stringify(this.personalBest)
        )

        this.hasBaseline = true
      }

      this.timeRemaining = this.time
      this.handleStop()
      this.testCompleted = true
    },
    keepFocus(){
      if(this.started && !this.testCompleted){
        this.$refs.textArea.focus()
      }
    },
    handleBackspacePress(e){
      if(e.key === "Backspace" && !this.enableBackspace){
        e.preventDefault()
      }
    },
    handleOutsideClick(e){
      if(e.target.id === 'overlay'){
        this.handleStart()
      }
    }
  },
  mounted(){
    this.handleDifficultySelect(this.selectedDifficulty)

    const savedBest = localStorage.getItem('typingPersonalBest')

    if (savedBest) {
      this.personalBest = JSON.parse(savedBest)
      this.hasBaseline = true
    }

    window.addEventListener('click', this.handleOutsideClick)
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
      <span class="grey">Personal best: <span class="small white-text">{{personalBest.wpm}} WPM</span></span>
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
        <div class="grey switch">
          <span>Backspace</span>
          <input type="checkbox" name="" id="backSpaceToggleBtn" v-model="enableBackspace">
          <span id="slider"></span>
        </div>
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
      <div><textarea id="textArea" ref="textArea" autofocus :disabled="testCompleted" @blur="keepFocus" v-model="userInput" @input="handleInput" @keydown="handleBackspacePress"></textarea></div>
      <div id="restartSection" class="center-flex">
        <button id="restartBtn" class="white-text" @click="handleRestart">Restart
          <img id="restartIcon" src="\assets\images\icon-restart.svg" alt="">
        </button>
      </div>
    </div>
    <div id="resultsContainer" v-show="testCompleted && !showPersonalBest && !showBaseline" class="center-flex">
      <div><img src="\assets\images\icon-completed.svg" alt="completed icon"></div>
      <div>
        <h1 class="white-text">Test Complete!</h1>
        <p class="grey">Solid run. Keep pushing to beat your high score.</p>
      </div>
      <div id="statContainer" class="d-flex gap">
        <div class="statCard"><p class="grey">WPM:</p><p class="white-text weight-700">{{wpm}}</p></div>
        <div class="statCard"><p class="grey">Accuracy:</p><p class="white-text weight-700">{{accuracy}}%</p></div>
        <div class="statCard"><p class="grey">Characters</p><p class="grey weight-700"><span class="green-text">{{correctChars}}</span>/<span class="red-text">{{incorrectChars}}</span></p></div>
        <div class="statCard" v-show="selectedMode === 'timed'"><p class="grey">Time Remaining:</p><p class="white-text weight-700">{{timeRemaining}}s</p></div>
      </div>
      <div><button class="goAgainBtn d-flex gap" @click="handleRestart">Go Again 
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" fill="none" viewBox="0 0 20 20"><path fill="hsl(0, 0%, 7%)" d="M1.563 1.281h.949c.246 0 .422.211.422.457l-.07 3.446a8.6 8.6 0 0 1 7.277-3.868c4.816 0 8.718 3.938 8.718 8.72-.035 4.816-3.937 8.683-8.718 8.683a8.86 8.86 0 0 1-5.871-2.215.446.446 0 0 1 0-.633l.703-.703c.14-.14.386-.14.562 0 1.23 1.09 2.813 1.723 4.606 1.723A6.88 6.88 0 0 0 17.03 10c0-3.797-3.093-6.89-6.89-6.89-2.813 0-5.203 1.687-6.293 4.078l4.43-.106c.245 0 .456.176.456.422v.95c0 .245-.21.421-.421.421h-6.75a.406.406 0 0 1-.422-.422v-6.75c0-.21.175-.422.422-.422"/></svg>
      </button></div>
    </div>
    <div id="showPersonalBestContainer" v-show="testCompleted && showPersonalBest && !showBaseline" class="center-flex">
      <div><img src="\assets\images\icon-completed.svg" alt="completed icon"></div>
      <div>
        <h1 class="white-text">High Score Smashed!</h1>
        <p class="grey">You're getting faster. That was incredible typing.</p>
      </div>
      <div id="statContainer2" class="d-flex gap">
        <div class="statCard"><p class="grey">WPM:</p><p class="white-text weight-700">{{wpm}}</p></div>
        <div class="statCard"><p class="grey">Accuracy:</p><p class="white-text weight-700">{{accuracy}}%</p></div>
        <div class="statCard"><p class="grey">Characters</p><p class="grey weight-700"><span class="green-text">{{correctChars}}</span>/<span class="red-text">{{incorrectChars}}</span></p></div>
        <div class="statCard" v-show="selectedMode === 'timed'"><p class="grey">Time Remaining:</p><p class="white-text weight-700">{{timeRemaining}}s</p></div>
      </div>
      <div><button class="goAgainBtn d-flex gap" @click="handleRestart">Beat this Score 
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" fill="none" viewBox="0 0 20 20"><path fill="hsl(0, 0%, 7%)" d="M1.563 1.281h.949c.246 0 .422.211.422.457l-.07 3.446a8.6 8.6 0 0 1 7.277-3.868c4.816 0 8.718 3.938 8.718 8.72-.035 4.816-3.937 8.683-8.718 8.683a8.86 8.86 0 0 1-5.871-2.215.446.446 0 0 1 0-.633l.703-.703c.14-.14.386-.14.562 0 1.23 1.09 2.813 1.723 4.606 1.723A6.88 6.88 0 0 0 17.03 10c0-3.797-3.093-6.89-6.89-6.89-2.813 0-5.203 1.687-6.293 4.078l4.43-.106c.245 0 .456.176.456.422v.95c0 .245-.21.421-.421.421h-6.75a.406.406 0 0 1-.422-.422v-6.75c0-.21.175-.422.422-.422"/></svg>
      </button></div>
    </div>
    <div id="showBaselineContainer" v-show="testCompleted && showBaseline" class="center-flex">
      <div><img src="\assets\images\icon-completed.svg" alt="completed icon"></div>
      <div>
        <h1 class="white-text">Baseline Established!</h1>
        <p class="grey">You've set the bar. Now the real challenge begins-time to beat it.</p>
      </div>
      <div id="statContainer2" class="d-flex gap">
        <div class="statCard"><p class="grey">WPM:</p><p class="white-text weight-700">{{wpm}}</p></div>
        <div class="statCard"><p class="grey">Accuracy:</p><p class="white-text weight-700">{{accuracy}}%</p></div>
        <div class="statCard"><p class="grey">Characters</p><p class="grey weight-700"><span class="green-text">{{correctChars}}</span>/<span class="red-text">{{incorrectChars}}</span></p></div>
        <div class="statCard" v-show="selectedMode === 'timed'"><p class="grey">Time Remaining:</p><p class="white-text weight-700">{{timeRemaining}}s</p></div>
      </div>
      <div><button class="goAgainBtn d-flex gap" @click="handleRestart">Beat this Score 
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" fill="none" viewBox="0 0 20 20"><path fill="hsl(0, 0%, 7%)" d="M1.563 1.281h.949c.246 0 .422.211.422.457l-.07 3.446a8.6 8.6 0 0 1 7.277-3.868c4.816 0 8.718 3.938 8.718 8.72-.035 4.816-3.937 8.683-8.718 8.683a8.86 8.86 0 0 1-5.871-2.215.446.446 0 0 1 0-.633l.703-.703c.14-.14.386-.14.562 0 1.23 1.09 2.813 1.723 4.606 1.723A6.88 6.88 0 0 0 17.03 10c0-3.797-3.093-6.89-6.89-6.89-2.813 0-5.203 1.687-6.293 4.078l4.43-.106c.245 0 .456.176.456.422v.95c0 .245-.21.421-.421.421h-6.75a.406.406 0 0 1-.422-.422v-6.75c0-.21.175-.422.422-.422"/></svg>
      </button></div>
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
  main{
    position: relative;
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
  #resultsContainer{
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: var(--Neutral-900);
    flex-direction: column;
    text-align: center;
  }
  #showPersonalBestContainer{
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: var(--Neutral-900);
    flex-direction: column;
    text-align: center;
  }
  #showBaselineContainer{
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: var(--Neutral-900);
    flex-direction: column;
    text-align: center;
  }
  .goAgainBtn{
    font-size: 1.05em;
    background-color: var(--Neutral-0);
    border: 0;
    padding: 10px 15px;
    border-radius: 5px;
    margin-top: 25px;
  }
  .statCard{
    border: 1px solid var(--Neutral-800);
    border-radius: 10px;
  }
  #textArea{
    position: absolute;
    top: 0;
    left: 0;
    width: 1px;
    height: 1px;
    opacity: 0;
  }
  
</style>
