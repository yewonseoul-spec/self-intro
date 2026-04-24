<template>
  <div class="container">
    <h1>🙋‍♀️ 자기소개3</h1>

    <section class="profile">
      <h2>{{ name }}</h2>
      <p>{{ intro }}</p>
    </section>

    <section class="info">
      <h3>📌 기본 정보</h3>
      <ul>
        <li><strong>이름:</strong> {{ name }}</li>
        <li><strong>이메일:</strong> {{ email }}</li>
      </ul>
    </section>

    <section class="skills">
      <h3>💻 기술 스택</h3>
      <ul>
        <li v-for="skill in skills" :key="skill">{{ skill }}</li>
      </ul>
    </section>

    <section class="links">
      <h3>🔗 링크</h3>
      <a :href="github" target="_blank">GitHub</a>
    </section>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('서예원')
const intro = ref('안녕하세요! 프론트엔드 개발자를 꿈꾸고 있습니다.')
const email = ref('yewonseoul@gmail.com')

const skills = ref(['HTML', 'CSS', 'JavaScript', 'Vue'])

const github = ref('https://github.com/your-id')
</script>

<style scoped>
.container {
  max-width: 600px;
  margin: auto;
  padding: 20px;
  font-family: sans-serif;
}

.profile {
  text-align: center;
}

.profile img {
  width: 120px;
  border-radius: 50%;
  margin-bottom: 10px;
}

section {
  margin-top: 20px;
}

h1 {
  text-align: center;
}
</style>
