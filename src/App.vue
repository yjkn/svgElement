<script setup>
import { computed, ref } from 'vue'
import ScadaPrimitives from './components/ScadaPrimitives.vue'

const menuTree = [
  '35kV唐忠321线',
  '10kV新宝152线',
  '10kV新宝155线',
  '10kV新宝143线',
  '10kV新宝163线',
  '10kV新宝162线',
  '10kV新宝138线',
  '10kV新宝169线',
  '10kV万宝153线',
  '10kV新宝139线'
]

const feeders = Array.from({ length: 14 }, (_, i) => ({
  id: i + 1,
  x: 80 + i * 66,
  tag: `${700 + i}`,
  status: i % 5 === 0 ? '接地' : '正常'
}))

const rightFeeders = [
  { id: '301', y: 220, name: '3013' },
  { id: '302', y: 290, name: '3023' },
  { id: '322', y: 360, name: '3225' },
  { id: '323', y: 430, name: '323' },
  { id: '324', y: 500, name: '324' }
]

const now = ref(new Date())
setInterval(() => {
  now.value = new Date()
}, 1000)

const timeText = computed(() => now.value.toLocaleString('zh-CN', { hour12: false }))
</script>

<template>
  <div class="page">
    <ScadaPrimitives />
    <header class="top-header">
      <div class="logo">国家电网 · 配电自动化主站系统</div>
      <div class="title-wave">MAIN STATION SYSTEM OF DISTRIBUTION AUTOMATION</div>
      <div class="right-tools">{{ timeText }}</div>
    </header>

    <div class="content">
      <aside class="sidebar">
        <div class="side-title">导航树</div>
        <input class="search" value="10kV唐忠I164线" readonly />
        <ul>
          <li v-for="name in menuTree" :key="name">{{ name }}</li>
        </ul>
      </aside>

      <main class="board-wrap">
        <div class="toolbar">文件操作 · 图形工具 · 告警查询</div>
        <svg viewBox="0 0 1400 760" class="board">
          <rect width="1400" height="760" fill="#000" />

          <text x="355" y="62" fill="#92fff4" font-size="44" font-weight="700">金城变</text>

          <line x1="280" y1="125" x2="830" y2="125" stroke="#ff0000" stroke-width="4" />
          <line x1="280" y1="260" x2="830" y2="260" stroke="#00ff39" stroke-width="3" />

          <g v-for="(x, idx) in [340,420,500,580,660,740,820]" :key="idx">
            <line :x1="x" y1="125" :x2="x" y2="260" stroke="#ff0000" stroke-width="3" />
            <use href="#disconnect-switch" :x="x - 14" y="155" />
            <use href="#breaker" :x="x - 12" y="220" />
            <text :x="x - 14" y="205" fill="#fff" font-size="14">{{ 2600 + idx }}</text>
          </g>

          <line x1="390" y1="260" x2="390" y2="410" stroke="#ff3a3a" stroke-width="3" />
          <line x1="620" y1="260" x2="620" y2="410" stroke="#ff3a3a" stroke-width="3" />

          <use href="#transformer" x="360" y="410" />
          <use href="#transformer" x="590" y="410" />
          <text x="385" y="402" fill="#fff" font-size="24">1号主变</text>
          <text x="615" y="402" fill="#fff" font-size="24">2号主变</text>

          <line x1="366" y1="466" x2="366" y2="610" stroke="#16aaff" stroke-width="4" />
          <line x1="596" y1="466" x2="596" y2="610" stroke="#16aaff" stroke-width="4" />
          <line x1="366" y1="610" x2="596" y2="610" stroke="#16aaff" stroke-width="4" />

          <line x1="160" y1="620" x2="940" y2="620" stroke="#00f53b" stroke-width="4" />
          <line x1="160" y1="500" x2="940" y2="500" stroke="#00f53b" stroke-width="4" />

          <g v-for="f in feeders" :key="f.id">
            <line :x1="f.x" y1="500" :x2="f.x" y2="620" stroke="#20b8ff" stroke-width="3" />
            <use href="#breaker" :x="f.x - 12" y="560" />
            <text :x="f.x - 10" y="548" fill="#bde8ff" font-size="14">{{ f.tag }}</text>
            <text :x="f.x - 16" y="690" fill="#fff" font-size="16">{{ f.status }}</text>
            <use href="#ground" :x="f.x" y="625" />
          </g>

          <line x1="1080" y1="60" x2="1080" y2="700" stroke="#00e83d" stroke-width="3" />
          <line x1="1260" y1="60" x2="1260" y2="700" stroke="#00e83d" stroke-width="3" />

          <g v-for="r in rightFeeders" :key="r.id">
            <line x1="1080" :y1="r.y" x2="1260" :y2="r.y" stroke="#18db4b" stroke-width="3" />
            <line x1="1260" :y1="r.y" x2="1340" :y2="r.y-20" stroke="#18db4b" stroke-width="2" />
            <text x="1030" :y="r.y + 6" fill="#fff" font-size="16">{{ r.id }}</text>
            <text x="980" :y="r.y - 6" fill="#fff" font-size="14">{{ r.name }}</text>
          </g>

          <foreignObject x="1020" y="50" width="350" height="230">
            <div class="float-card">
              <h3>动态数据</h3>
              <div class="item"><span>厂站名称</span><span>江苏金城变</span></div>
              <div class="item"><span>设备名称</span><span>35kV Ⅰ段母线</span></div>
              <div class="item"><span>值班员</span><span>线电压</span></div>
              <div class="item"><span>数值</span><span>37.60</span></div>
              <div class="item"><span>状态</span><span>可短时/实时</span></div>
            </div>
          </foreignObject>
        </svg>
      </main>
    </div>
  </div>
</template>

<style scoped>
:global(body) {
  margin: 0;
  font-family: 'Microsoft YaHei', sans-serif;
  background: #0a3675;
}

.page {
  min-height: 100vh;
  color: #fff;
}

.top-header {
  height: 84px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  background: linear-gradient(90deg, #0c2d77, #1952b1);
  border-bottom: 2px solid #02b8ff;
}

.logo {
  font-size: 30px;
  font-weight: 800;
}

.title-wave {
  flex: 1;
  margin: 0 30px;
  letter-spacing: 1px;
  color: #b5d8ff;
}

.right-tools {
  font-size: 18px;
  color: #9bffd6;
}

.content {
  height: calc(100vh - 84px);
  display: grid;
  grid-template-columns: 320px 1fr;
}

.sidebar {
  background: linear-gradient(180deg, #0c3b8d, #072d6d);
  border-right: 2px solid #00a5ff;
  padding: 14px;
}

.side-title {
  border: 1px solid #4cb2ff;
  padding: 8px;
  margin-bottom: 10px;
}

.search {
  width: 100%;
  background: #0a2f72;
  color: #b8e9ff;
  border: 1px solid #4cb2ff;
  padding: 8px;
}

.sidebar ul {
  list-style: none;
  margin: 10px 0 0;
  padding: 0;
  max-height: calc(100vh - 180px);
  overflow: auto;
}

.sidebar li {
  border-bottom: 1px dashed #2f71be;
  padding: 7px 4px;
  color: #9ed5ff;
}

.board-wrap {
  background: #0a142d;
  padding: 8px;
}

.toolbar {
  height: 36px;
  background: #ececec;
  color: #111;
  padding: 8px 14px;
}

.board {
  width: 100%;
  height: calc(100% - 36px);
  display: block;
  border: 2px solid #00b6ff;
}

.float-card {
  box-sizing: border-box;
  width: 100%;
  height: 100%;
  border: 2px solid #4bffd4;
  background: rgba(14, 115, 99, 0.85);
  color: #d4fff8;
  padding: 10px;
  box-shadow: 0 0 12px rgba(84, 255, 223, 0.65);
}

.float-card h3 {
  margin: 0 0 8px;
  border-bottom: 1px solid #53ffe1;
  padding-bottom: 6px;
}

.item {
  display: flex;
  justify-content: space-between;
  border-bottom: 1px solid rgba(80, 252, 224, 0.35);
  padding: 4px 0;
}
</style>
