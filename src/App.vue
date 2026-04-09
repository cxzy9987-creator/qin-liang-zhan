<script setup lang="ts">
// 放飲料資料的地方（就像一個菜單清單）
const drinks = [
  // 原味茶系列
  { id: 1, name: '四季春青茶', price: 30, category: '原味茶', image: '🍵' },
  { id: 2, name: '桂花烏龍', price: 35, category: '原味茶', image: '🌸' },
  { id: 3, name: '茉莉綠茶', price: 30, category: '原味茶', image: '🥤' },
  { id: 4, name: '凍頂烏龍', price: 40, category: '原味茶', image: '☕' },
  
  // 果茶系列
  { id: 5, name: '翡翠檸檬', price: 45, category: '果茶', image: '🍋' },
  { id: 6, name: '百香多多', price: 50, category: '果茶', image: '🥭' },
  { id: 7, name: '柳橙綠茶', price: 50, category: '果茶', image: '🍊' },
  { id: 8, name: '葡萄柚綠', price: 55, category: '果茶', image: '🍇' },
  { id: 9, name: '莓果優格', price: 60, category: '果茶', image: '🫐' },
  
  // 奶茶系列
  { id: 10, name: '珍珠奶茶', price: 55, category: '奶茶', image: '🧋' },
  { id: 11, name: '椰果奶茶', price: 55, category: '奶茶', image: '🥛' },
  { id: 12, name: '芋泥波波', price: 60, category: '奶茶', image: '🍠' },
  { id: 13, name: '布丁奶茶', price: 60, category: '奶茶', image: '🍮' },
  { id: 14, name: '奶蓋紅茶', price: 55, category: '奶茶', image: '🧁' },
  
  // 特調系列
  { id: 15, name: '波霸奶茶', price: 60, category: '特調', image: '🫘' },
  { id: 16, name: '可可芭蕾', price: 65, category: '特調', image: '🍫' },
  { id: 17, name: '抹茶拿鐵', price: 60, category: '特調', image: '🍵' },
  { id: 18, name: '芋頭鮮奶', price: 65, category: '特調', image: '🥛' },
]

// 把飲料分類，方便顯示
const categories = ['全部', '原味茶', '果茶', '奶茶', '特調']
</script>

<template>
  <!-- 整個頁面從這裡開始 -->
  <div class="container">
    
    <!-- 頂部橫幅：店名 -->
    <header class="header">
      <h1>沁涼棧</h1>
      <p class="subtitle">清新每一天</p>
    </header>

    <!-- 飲料分類按鈕區 -->
    <nav class="categories">
      <!-- 用「開關」(v-for) 把每個分類變成按鈕 -->
      <button 
        v-for="cat in categories" 
        :key="cat"
        class="category-btn"
      >
        {{ cat }}
      </button>
    </nav>

    <!-- 飲料展示區 -->
    <main class="menu">
      <!-- 用「開關」(v-for) 把每杯飲料卡片生出來 -->
      <div 
        v-for="drink in drinks" 
        :key="drink.id"
        class="drink-card"
      >
        <div class="drink-image">{{ drink.image }}</div>
        <div class="drink-info">
          <h3>{{ drink.name }}</h3>
          <span class="category-tag">{{ drink.category }}</span>
          <p class="price">{{ drink.price }}元</p>
        </div>
      </div>
    </main>

    <!-- 底部版權 -->
    <footer class="footer">
      <p>沁涼棧 © 2026</p>
    </footer>

  </div>
</template>

<style>
/* 基本樣式設定 */
body {
  margin: 0;
  font-family: 'Microsoft JhengHei', sans-serif;
  background: linear-gradient(135deg, #e0f7fa 0%, #b2ebf2 100%);
  min-height: 100vh;
}

.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

/* 頂部橫幅樣式 */
.header {
  text-align: center;
  padding: 40px 0;
  color: #00838f;
}

.header h1 {
  font-size: 3rem;
  margin: 0;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
}

.subtitle {
  font-size: 1.2rem;
  color: #4dd0e1;
  margin-top: 10px;
}

/* 分類按鈕樣式 */
.categories {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-bottom: 30px;
  flex-wrap: wrap;
}

.category-btn {
  padding: 10px 25px;
  border: none;
  border-radius: 25px;
  background: white;
  color: #00838f;
  font-size: 1rem;
  cursor: pointer;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  transition: transform 0.2s;
}

.category-btn:hover {
  transform: scale(1.05);
}

/* 飲料卡片區 */
.menu {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
}

.drink-card {
  background: white;
  border-radius: 15px;
  padding: 20px;
  text-align: center;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  transition: transform 0.3s;
}

.drink-card:hover {
  transform: translateY(-5px);
}

.drink-image {
  font-size: 4rem;
  margin-bottom: 10px;
}

.drink-info h3 {
  margin: 10px 0 5px;
  color: #333;
}

.category-tag {
  display: inline-block;
  background: #e0f7fa;
  color: #00838f;
  padding: 3px 12px;
  border-radius: 12px;
  font-size: 0.85rem;
  margin-bottom: 10px;
}

.price {
  font-size: 1.3rem;
  font-weight: bold;
  color: #ff7043;
  margin: 0;
}

/* 底部 */
.footer {
  text-align: center;
  padding: 30px;
  color: #00838f;
}
</style>
