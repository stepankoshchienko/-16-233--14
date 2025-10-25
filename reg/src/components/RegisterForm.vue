<script setup>
import { reactive, ref, computed, watch } from 'vue'

// 1) Данные формы
const form = reactive({
    name: '',
    email: '',
    age: null,
    role: 'student',
    password: '',
    password2: '',
    agree: false
})

// 2) Состояния touched
const touched = reactive({
    name: false,
    email: false,
    age: false,
    role: false,
    password: false,
    password2: false,
    agree: false
})

// 3) Асинхронная проверка email
const emailCheck = reactive({
    isLoading: false,
    isAvailable: true
})

let emailTimeout = null

watch(() => form.email, (newEmail) => {
    if (emailTimeout) clearTimeout(emailTimeout)
    
    if (!newEmail.trim() || !reEmail.test(newEmail)) {
        emailCheck.isLoading = false
        emailCheck.isAvailable = true
        return
    }

    emailCheck.isLoading = true
    
    emailTimeout = setTimeout(() => {
        // Фейковая проверка: email занят если домен @test.com
        emailCheck.isAvailable = !newEmail.toLowerCase().endsWith('@test.com')
        emailCheck.isLoading = false
    }, 500)
})

// 4) Валидации
const reEmail = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

const isEmailValid = computed(() => {
    if (!form.email.trim()) return false
    if (!reEmail.test(form.email)) return false
    if (!emailCheck.isAvailable) return false
    return true
})

const isAgeValid = computed(() => typeof form.age === 'number' && form.age >= 16 && form.age <= 120)
const isPasswordStrong = computed(() => form.password.trim().length >= 8)
const isPasswordsMatch = computed(() => form.password === form.password2)
const isAgree = computed(() => form.agree === true)

// 5) Errors
const errors = computed(() => {
    return {
        name: form.name.trim() ? '' : 'Укажите имя',
        email: form.email.trim() ? 
            (reEmail.test(form.email) ? 
                (emailCheck.isLoading ? 'Проверка...' : 
                 (!emailCheck.isAvailable ? 'Этот email уже занят' : '')) 
                : 'Неверный формат email') 
            : 'Укажите email',
        age: form.age === null || form.age === '' ? 'Укажите возраст' : 
            (isAgeValid.value ? '' : 'Возраст должен быть от 16 до 120 лет'),
        role: form.role ? '' : 'Выберите тип аккаунта',
        password: isPasswordStrong.value ? '' : 'Пароль — минимум 8 символов',
        password2: isPasswordsMatch.value ? '' : 'Пароли не совпадают',
        agree: isAgree.value ? '' : 'Тогда че ты тут делаешь?'
    }
})

const isValid = computed(() => Object.values(errors.value).every(e => e === '') && !emailCheck.isLoading)

// 6) Хелперы
function onBlur(field) {
    touched[field] = true
}

function inputClass(field) {
    if (!touched[field]) return ''
    return errors.value[field] && errors.value[field] !== 'Проверка...' ? 'is-invalid' : 'is-valid'
}

function onSubmit(e) {
    e.preventDefault()
    Object.keys(touched).forEach(k => touched[k] = true)
    
    if (!isValid.value) return
    
    // Имитация отправки
    alert('Форма валидна! Данные готовы к отправке в API.')
}
</script>
<template>
    <form @submit="onSubmit" novalidate class="form">
        <!-- Имя -->
        <label for="name">Имя *</label>
        <input
            id="name"
            type="text"
            v-model.trim="form.name"
            @blur="onBlur('name')"
            :class="inputClass('name')"
            required
            minlength="2"
            maxlength="50"
            pattern="[A-Za-zА-Яа-яЁё\s]+"
            title="Только буквы и пробелы"
            placeholder="Иван"
        />
        <p v-if="touched.name && errors.name" class="error">{{ errors.name }}</p>

        <!-- Email -->
        <label for="email">Email *</label>
        <input
            id="email"
            type="email"
            v-model.trim="form.email"
            @blur="onBlur('email')"
            :class="inputClass('email')"
            required
            pattern="[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}$"
            title="Введите корректный email адрес"
            placeholder="user@example.com"
        />
        <p v-if="touched.email && errors.email" class="error">
            <span v-if="emailCheck.isLoading">⏳ Проверка доступности email...</span>
            <span v-else>{{ errors.email }}</span>
        </p>

        <!-- Возраст -->
        <label for="age">Возраст *</label>
        <input
            id="age"
            type="number"
            v-model.number="form.age"
            @blur="onBlur('age')"
            :class="inputClass('age')"
            required
            min="16"
            max="120"
            step="1"
            title="Возраст от 16 до 120 лет"
            placeholder="например, 18"
        />
        <small>Тип данных: {{ typeof form.age }}, значение: {{ form.age }}</small>
        <p v-if="touched.age && errors.age" class="error">{{ errors.age }}</p>

        <!-- Роль -->
        <label for="role">Выберите тип аккаунта *</label>
        <select
            id="role"
            v-model="form.role"
            @blur="onBlur('role')"
            :class="inputClass('role')"
            required
        >
            <option value="">-- Выберите --</option>
            <option value="student">Студент</option>
            <option value="business">Бизнес</option>
        </select>
        <p v-if="touched.role && errors.role" class="error">{{ errors.role }}</p>

        <!-- Пароль -->
        <label for="password">Пароль *</label>
        <input
            id="password"
            type="password"
            v-model.lazy="form.password"
            @blur="onBlur('password')"
            :class="inputClass('password')"
            required
            minlength="8"
            maxlength="32"
            pattern="^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$"
            title="Минимум 8 символов, включая заглавные и строчные буквы и цифры"
            placeholder="минимум 8 символов, буквы и цифры"
        />
        <p v-if="touched.password && errors.password" class="error">{{ errors.password }}</p>

        <!-- Подтверждение пароля -->
        <label for="password2">Подтверждение пароля *</label>
        <input
            id="password2"
            type="password"
            v-model.lazy="form.password2"
            @blur="onBlur('password2')"
            :class="inputClass('password2')"
            required
            minlength="8"
            maxlength="32"
            placeholder="повторите пароль"
        />
        <p v-if="touched.password2 && errors.password2" class="error">{{ errors.password2 }}</p>

        <!-- Согласие -->
        <label class="agree">
            <input 
                type="checkbox" 
                v-model="form.agree" 
                @blur="onBlur('agree')" 
                required
            />
            Я согласен с правилами и условиями *
        </label>
        <p v-if="touched.agree && errors.agree" class="error">{{ errors.agree }}</p>
        <!-- Кнопка -->
        <button type="submit">Отправить</button>
        <!-- Для самопроверки -->
        <pre class="debug">{{ form }}</pre>
    </form>
</template>
<style scoped>
.form { max-width: 520px; display: grid; gap: .5rem; }
input, select, textarea { padding: .7rem; border: 1px solid #00f7ff; border-radius: .7rem; }
.is-invalid { border-color: #ef4444; outline-color: #ef4444; }
.is-valid { border-color: #22c55e; outline-color: #22c55e; }
.error { color: #b91c1c; font-size: .9rem; }
.agree { display: flex; gap: .5rem; align-items: center; }
.debug { background: #0400ff; color: #e2e8f0; padding: .5rem; border-radius: .5rem; }
button:disabled {background: #9ca3af; cursor: not-allowed;}
</style>