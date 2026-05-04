<template>
  <div class="app-container">
    <section v-if="!welcomed" class="welcome-screen">
      <div class="start-card">
        <img :src="startImage" alt="Imagen de inicio" class="start-image" />
        <h1>Bienvenida al Test de Piel</h1>
        <p>Responde unas preguntas rápidas para descubrir tu tipo de piel y recibir recomendaciones personalizadas.</p>
        <button
          class="start-button"
          :disabled="!acceptedTerms"
          @click="goToLogin"
        >
          Iniciar Test
        </button>
        <label class="terms-label">
          <input type="checkbox" v-model="acceptedTerms" />
          Acepto Términos y condiciones
        </label>
      </div>
    </section>

    <section v-else-if="!loggedIn" class="login-screen">
      <div class="login-card">
        <h1>Iniciar Sesión</h1>
        <p>Ingresa tus datos para comenzar el test de tipo de piel.</p>
        <form @submit.prevent="handleLogin" class="login-form">
          <label>
            Nombre completo
            <input type="text" v-model="user.name" placeholder="Ej. Ana Pérez" required />
          </label>
          <label>
            Edad
            <input type="number" v-model.number="user.age" placeholder="Ej. 28" min="1" max="120" required />
          </label>
          <label>
            Teléfono
            <input type="tel" v-model="user.phone" placeholder="Ej. 1234567890" required />
          </label>
          <label>
            Correo electrónico
            <input type="email" v-model="user.email" placeholder="Ej. correo@ejemplo.com" required />
          </label>
          <p v-if="loginError" class="error-message">{{ loginError }}</p>
          <button type="submit" class="start-button">Continuar</button>
        </form>
      </div>
    </section>

    <section v-else class="questionnaire">
      <div v-if="!result">
        <h1>Test de Tipo de Piel</h1>
        <div class="question-step">
          <p>Pregunta {{ currentQuestion + 1 }} de {{ questions.length }}</p>
          <div class="question">
            <label>{{ questions[currentQuestion].text }}</label>
            <div v-for="(option, i) in questions[currentQuestion].options" :key="i" class="option-row">
              <input type="radio" :value="option.score" v-model="answers[currentQuestion]" required />
              <span>{{ option.text }}</span>
            </div>
          </div>
          <div class="navigation">
            <button v-if="currentQuestion > 0" @click="previousQuestion" class="nav-button">Anterior</button>
            <button v-if="currentQuestion < questions.length - 1" @click="nextQuestion" class="nav-button">Siguiente</button>
            <button v-else @click="submitForm" class="nav-button submit">Finalizar Test</button>
          </div>
        </div>
      </div>
      <div v-else class="result-box">
        <h2>Tu tipo de piel: {{ result.type }}</h2>
        <p>Score: {{ result.score }}</p>
        <p>Productos recomendados:</p>
        <ul>
          <li v-for="product in result.products" :key="product.name">
            <a :href="product.link" target="_blank">{{ product.name }}</a>
          </li>
        </ul>
      </div>
    </section>
  </div>
</template>

<script>
import startImage from './assets/start-image.svg';

export default {
  data() {
    return {
      welcomed: false,
      loggedIn: false,
      acceptedTerms: false,
      currentQuestion: 0,
      user: {
        name: '',
        age: null,
        phone: '',
        email: '',
      },
      loginError: '',
      questions: [
        { text: '¿Tu piel se enrojece fácilmente?', options: [ { text: 'Sí, muy fácilmente', score: 5 }, { text: 'A veces', score: 3 }, { text: 'Rara vez', score: 1 }, { text: 'Nunca', score: 0 } ] },
        { text: '¿Sientes tirantez en la piel después de lavarte la cara?', options: [ { text: 'Siempre', score: 5 }, { text: 'A menudo', score: 3 }, { text: 'Ocasionalmente', score: 1 }, { text: 'Nunca', score: 0 } ] },
        { text: '¿Tu piel brilla o se ve grasosa durante el día?', options: [ { text: 'Todo el día', score: 5 }, { text: 'Después del mediodía', score: 3 }, { text: 'Solo en la zona T', score: 1 }, { text: 'Nunca', score: 0 } ] },
        { text: '¿Tienes poros visibles o dilatados?', options: [ { text: 'Muchos y grandes', score: 5 }, { text: 'Algunos', score: 3 }, { text: 'Pocos', score: 1 }, { text: 'Ninguno', score: 0 } ] },
        { text: '¿Tu piel se descama o se siente áspera?', options: [ { text: 'Muy áspera', score: 5 }, { text: 'Un poco', score: 3 }, { text: 'Ligeramente', score: 1 }, { text: 'Suave', score: 0 } ] },
        { text: '¿Tienes arrugas o líneas finas prematuras?', options: [ { text: 'Muchas', score: 5 }, { text: 'Algunas', score: 3 }, { text: 'Pocas', score: 1 }, { text: 'Ninguna', score: 0 } ] }
      ],
      answers: new Array(6).fill(null),
      result: null,
      startImage,
    };
  },
  methods: {
    goToLogin() {
      if (!this.acceptedTerms) {
        return;
      }
      this.welcomed = true;
    },
    handleLogin() {
      this.loginError = '';
      const { name, age, phone, email } = this.user;
      const emailValid = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
      const phoneValid = /^\d{7,15}$/.test(phone.replace(/\D/g, ''));
      const ageValid = Number.isInteger(age) && age > 0 && age <= 120;
      if (!name.trim() || !ageValid || !phoneValid || !emailValid) {
        this.loginError = 'Por favor ingresa nombre completo, edad, teléfono y correo válidos.';
        return;
      }
      this.loggedIn = true;
    },
    submitForm() {
      const score = this.answers.reduce((total, answer) => total + (answer || 0), 0);
      let type, products;
      if (score <= 10) {
        type = 'Piel Sensible';
        products = [
          { name: 'CeraVe Hidratante Facial', link: 'https://www.cerave.com/skincare/moisturizers/hydrating-facial-moisturizer' },
          { name: 'La Roche-Posay Toleriane', link: 'https://www.laroche-posay.us/products/toleriane-ultra' },
          { name: 'Cetaphil DermaControl', link: 'https://www.cetaphil.com/us/products/moisturizers/dermacontrol-spf-30-oil-control-moisturizer-spf-30' }
        ];
      } else if (score <= 20) {
        type = 'Piel Seca';
        products = [
          { name: 'Eucerin Eczema Relief', link: 'https://www.eucerin.com/products/eczema-relief-body-cream' },
          { name: 'CeraVe Crema Hidratante', link: 'https://www.cerave.com/skincare/moisturizers/moisturizing-cream' },
          { name: 'Vanicream Free & Clear', link: 'https://www.vanicream.com/free-clear-moisturizing-cream' }
        ];
      } else if (score <= 25) {
        type = 'Piel Mixta';
        products = [
          { name: 'Neutrogena Hydro Boost', link: 'https://www.neutrogena.com/products/moisturizers/hydro-boost-water-gel' },
          { name: 'Clinique Dramatically Different', link: 'https://www.clinique.com/product/dramatically-different-moisturizing-gel' },
          { name: 'Bioderma Sebium Mat Control', link: 'https://www.bioderma.com/us/products/sebium-mat-control' }
        ];
      } else if (score <= 30) {
        type = 'Piel Normal';
        products = [
          { name: 'Cetaphil Moisturizer', link: 'https://www.cetaphil.com/us/products/moisturizers/derma-control-oil-control-moisturizer-spf-30' },
          { name: 'CeraVe Facial Moisturizer', link: 'https://www.cerave.com/skincare/moisturizers/hydrating-facial-moisturizer' },
          { name: 'La Roche-Posay Anthelios', link: 'https://www.laroche-posay.us/products/anthelios-melt-in-milk-sunscreen-spf-60' }
        ];
      } else {
        type = 'Piel Grasa';
        products = [
          { name: 'Neutrogena Oil-Free Acne Wash', link: 'https://www.neutrogena.com/products/cleansers/oil-free-acne-wash' },
          { name: 'Clinique Pore Minimizer', link: 'https://www.clinique.com/product/dramatically-different-moisturizing-jelly' },
          { name: 'La Roche-Posay Effaclar', link: 'https://www.laroche-posay.us/products/effaclar-medicated-gel-cleanser' }
        ];
      }
      this.result = {
        type,
        score,
        products,
      };
    },
    nextQuestion() {
      if (this.currentQuestion < this.questions.length - 1) {
        this.currentQuestion++;
      }
    },
    previousQuestion() {
      if (this.currentQuestion > 0) {
        this.currentQuestion--;
      }
    },
  },
};
</script>

<style scoped>
.app-container {
  font-family: Arial, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 24px;
  background: linear-gradient(135deg, #fdf4ff 0%, #f4f1ff 100%);
}

.welcome-screen,
.login-screen,
.start-screen {
  width: 100%;
  max-width: 760px;
}

.login-card,
.start-card {
  background: white;
  border-radius: 28px;
  box-shadow: 0 24px 60px rgba(138, 116, 240, 0.16);
  padding: 40px;
  text-align: center;
}

.login-card h1,
.start-card h1 {
  margin: 0 0 14px;
  font-size: 2rem;
  color: #473f8a;
}

.login-card p,
.start-card p {
  margin: 0 0 28px;
  color: #5f5a8a;
  line-height: 1.6;
}

.login-form {
  display: grid;
  gap: 18px;
  text-align: left;
}

.login-form label {
  display: block;
  font-weight: 700;
  color: #4d437d;
}

.login-form input {
  width: 100%;
  margin-top: 8px;
  padding: 12px 16px;
  border: 1px solid #d7d0f5;
  border-radius: 16px;
  font-size: 1rem;
  color: #333;
  background: #faf7ff;
}

.terms-label {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  margin-top: 18px;
  color: #5f5a8a;
  font-weight: 600;
}

.error-message {
  color: #d32f2f;
  margin: 0;
  font-size: 0.95rem;
  text-align: left;
}

.start-image {
  width: 100%;
  max-width: 420px;
  margin: 0 auto 24px;
  display: block;
}

.start-button,
button[type="submit"] {
  background: #7c4dff;
  border: none;
  border-radius: 999px;
  color: white;
  cursor: pointer;
  font-size: 1rem;
  padding: 14px 32px;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.start-button:disabled {
  background: #bbb4f6;
  cursor: not-allowed;
}

.start-button:hover:enabled,
button[type="submit"]:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 24px rgba(124, 77, 255, 0.24);
}

.questionnaire {
  width: 100%;
  max-width: 760px;
  background: white;
  border-radius: 24px;
  padding: 32px;
  box-shadow: 0 14px 40px rgba(50, 40, 100, 0.08);
}

.question-step {
  text-align: center;
}

.question-step p {
  margin-bottom: 20px;
  color: #5f5a8a;
  font-weight: 600;
}

.question {
  margin-bottom: 32px;
}

.option-row {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 10px;
  padding: 12px;
  border: 1px solid #e0e0e0;
  border-radius: 12px;
  transition: background-color 0.2s;
}

.option-row:hover {
  background-color: #f9f9f9;
}

.question label {
  display: block;
  margin-bottom: 16px;
  font-weight: 700;
  font-size: 1.2rem;
  color: #473f8a;
}

.question input {
  margin-right: 10px;
}

.navigation {
  display: flex;
  justify-content: space-between;
  gap: 16px;
}

.nav-button {
  flex: 1;
  background: #7c4dff;
  border: none;
  border-radius: 999px;
  color: white;
  cursor: pointer;
  font-size: 1rem;
  padding: 14px 32px;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.nav-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 24px rgba(124, 77, 255, 0.24);
}

.nav-button.submit {
  background: #4caf50;
}

.nav-button.submit:hover {
  box-shadow: 0 12px 24px rgba(76, 175, 80, 0.24);
}

.result-box {
  margin-top: 28px;
  padding: 20px;
  background: #f7f4ff;
  border-radius: 18px;
}

.result-box ul {
  margin: 12px 0 0;
  padding-left: 18px;
}

.result-box a {
  color: #7c4dff;
  text-decoration: none;
}
</style>
