<template>
  <div class="questionnaire">
    <h1>Skin Type Questionnaire</h1>
    <form @submit.prevent="submitForm">
      <div v-for="(question, index) in questions" :key="index" class="question">
        <label>{{ question.text }}</label>
        <div v-for="(option, i) in question.options" :key="i">
          <input type="radio" :value="option.score" v-model="answers[index]" required /> {{ option.text }}
        </div>
      </div>
      <button type="submit">Submit</button>
    </form>
    <div v-if="result">
      <h2>Your Skin Type: {{ result.type }}</h2>
      <p>Score: {{ result.score }}</p>
      <p>Recommended Products:</p>
      <ul>
        <li><a :href="result.link1">Product 1</a></li>
        <li><a :href="result.link2">Product 2</a></li>
        <li><a :href="result.link3">Product 3</a></li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      questions: [
        { text: 'Question 1?', options: [ { text: 'Option 1', score: 5 }, { text: 'Option 2', score: 0 } ] },
        { text: 'Question 2?', options: [ { text: 'Option 1', score: 5 }, { text: 'Option 2', score: 0 } ] },
        { text: 'Question 3?', options: [ { text: 'Option 1', score: 5 }, { text: 'Option 2', score: 0 } ] },
        { text: 'Question 4?', options: [ { text: 'Option 1', score: 5 }, { text: 'Option 2', score: 0 } ] },
        { text: 'Question 5?', options: [ { text: 'Option 1', score: 5 }, { text: 'Option 2', score: 0 } ] },
        { text: 'Question 6?', options: [ { text: 'Option 1', score: 5 }, { text: 'Option 2', score: 0 } ] }
      ],
      answers: new Array(6).fill(null),
      result: null,
    };
  },
  methods: {
    submitForm() {
      const score = this.answers.reduce((total, answer) => total + (answer || 0), 0);
      let type;
      if (score <= 7) {
        type = 'Piel Sensible';
      } else if (score <= 16) {
        type = 'Piel Seca';
      } else if (score <= 24) {
        type = 'Piel Mixta';
      } else if (score <= 32) {
        type = 'Piel Normal';
      } else {
        type = 'Piel Grasa';
      }
      this.result = {
        type,
        score,
        link1: '#',  // Replace with actual link
        link2: '#',  // Replace with actual link
        link3: '#',  // Replace with actual link
      };
    },
  },
};
</script>

<style scoped>
/* Add your styles here */
.questionnaire { font-family: Arial, sans-serif; }
.question { margin-bottom: 20px; }
button { cursor: pointer; }
</style>