<template>
  <div class="login-page">
    <div class="login-box">
      <h2><i class="fa fa-bar-chart"></i>源境管理系统</h2>
      <div class="input-group">
        <label>账号</label>
        <input v-model="username" type="text" placeholder="请输入账号" />
      </div>
      <div class="input-group">
        <label>密码</label>
        <input v-model="password" type="password" placeholder="请输入密码" />
      </div>
      <button class="login-btn" @click="login">登录</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import axios from 'axios'

const router = useRouter()
const username = ref('')
const password = ref('')


const login = async () => {
  if (!username.value || !password.value) {
    alert('请输入账号密码')
    return
  }

    // 2. POST 调用后端登录接口
   await axios.post('http://192.168.101.187:8089/yj/user/login', {
     username: username.value,
   })

  // 账号密码验证逻辑
  if (username.value === 'manager' && password.value === 'yj123456') {
    // 管理员账号：拥有所有权限
    localStorage.setItem('loginTime', Date.now()) // 记录登录时间戳
    localStorage.setItem('token', 'login_success')
    localStorage.setItem('userRole', 'manager')
    localStorage.setItem('username', '管理员')
    router.push('/')
  } else if (username.value === 'admin' && password.value === '123456') {
    // 普通账号：仅查看权限，无增删改权限
    localStorage.setItem('loginTime', Date.now()) // 记录登录时间戳
    localStorage.setItem('token', 'login_success')
    localStorage.setItem('userRole', 'admin')
    localStorage.setItem('username', '普通用户')
    router.push('/')
  } else {
    alert('账号或密码错误')
  }
}
</script>

<style scoped>
.login-page {
  width: 100vw;
  height: 100vh;
  background: #f5f7fa;
  display: flex;
  align-items: center;
  justify-content: center;
}

.login-box {
  background: #fff;
  width: 400px;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.login-box h2 {
  text-align: center;
  margin-bottom: 30px;
  color: #2a3b56;
  font-size: 20px;
}

.input-group {
  margin-bottom: 20px;
}

.input-group label {
  display: block;
  margin-bottom: 6px;
  color: #666;
  font-size: 14px;
}

.input-group input {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  outline: none;
  font-size: 14px;
}

.login-btn {
  width: 100%;
  padding: 11px;
  background: #42a5f5;
  color: #fff;
  border: none;
  border-radius: 6px;
  font-size: 15px;
  cursor: pointer;
  margin-top: 10px;
}
</style>