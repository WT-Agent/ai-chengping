<template>
  <section class="glass-card showcase-container">
    <div class="showcase-header">
      <div class="showcase-title-group">
        <h2 class="showcase-title">城市点评演示案例库 (30 精选样例)</h2>
        <p class="showcase-subtitle">感受 Nomad 游民视角与九大佬激辩，点击“一键同款测评”即可即刻体验</p>
      </div>
      <div class="showcase-badge">游民宜居 · 免费体验</div>
    </div>

    <!-- 搜索与分类筛选 -->
    <div class="showcase-filter-bar">
      <div class="category-tabs">
        <button 
          v-for="cat in categories" 
          :key="cat"
          class="category-tab"
          :class="{ active: currentCategory === cat }"
          @click="currentCategory = cat"
        >
          {{ cat }}
        </button>
      </div>
      <div class="search-input-wrapper">
        <input 
          v-model="searchQuery"
          type="text"
          placeholder="搜索城市名称、点评流派或特色关键词..."
          class="search-input"
        />
      </div>
    </div>

    <!-- 样例列表格 Grid -->
    <div class="sample-grid">
      <div 
        v-for="sample in paginatedSamples" 
        :key="sample.id" 
        class="sample-card"
      >
        <div class="sample-card-header">
          <span class="topic-category-tag">{{ sample.category }}</span>
          <span class="city-name-tag">{{ sample.city }}</span>
        </div>
        <div class="sample-original">
          <span class="sample-label">游民评分：</span><span class="score-num">{{ sample.score }} / 5.0</span>
        </div>
        <div class="sample-style-tag-line">
          <span class="sample-label">点评视角：</span><span class="style-name">{{ sample.style }}</span>
        </div>
        <div class="sample-rewritten">
          <span class="sample-label">测评快报：</span>{{ sample.summary }}
        </div>
        <div class="sample-card-footer">
          <button class="use-sample-btn" @click="$emit('use-sample', sample.city)">
            一键同款测评
          </button>
        </div>
      </div>
    </div>

    <!-- 空状态提示 -->
    <div v-if="filteredSamples.length === 0" class="empty-showcase">
      未找到匹配的城市案例，请尝试切换分类或重置搜索关键词。
    </div>

    <!-- 分页组件 -->
    <div v-if="filteredSamples.length > pageSize" class="pagination-bar">
      <button 
        class="page-btn" 
        :disabled="currentPage === 1"
        @click="currentPage--"
      >
        上一页
      </button>
      <span class="page-info">第 {{ currentPage }} / {{ totalPages }} 页 (共 {{ filteredSamples.length }} 条)</span>
      <button 
        class="page-btn" 
        :disabled="currentPage === totalPages"
        @click="currentPage++"
      >
        下一页
      </button>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, computed, watch } from 'vue';

defineEmits<{
  (e: 'use-sample', text: string): void;
}>();

const categories = ['全部', '游民天堂', '国内热门', '毒舌避坑', '赛博霓虹', '市井烟火'];
const currentCategory = ref('全部');
const searchQuery = ref('');
const currentPage = ref(1);
const pageSize = 6;

interface CitySample {
  id: number;
  category: string;
  city: string;
  score: string;
  style: string;
  summary: string;
}

// 精选 30 条城市点评与测评案例
const raw30Samples: CitySample[] = [
  {
    id: 1,
    category: '游民天堂',
    city: '清迈 (Chiang Mai)',
    score: '4.8',
    style: '游民宜居测评',
    summary: '生活成本极低，联合办公空间遍布宁曼路，网速高达 300Mbps。堪称全球数字游民的初恋圣地。'
  },
  {
    id: 2,
    category: '赛博霓虹',
    city: '东京 (Tokyo)',
    score: '4.7',
    style: '赛博朋克游记',
    summary: '新宿的巨大霓虹招牌与雨后光影交织。极致高效的轨道交通网络，高科技与孤独感并存的近未来都市。'
  },
  {
    id: 3,
    category: '毒舌避坑',
    city: '巴黎 (Paris)',
    score: '3.2',
    style: '毒舌避坑指南',
    summary: '网红滤镜下是昂贵的咖啡和随时可能出现的扒手。老旧的地铁设施和高昂的房租会教每个游民做人。'
  },
  {
    id: 4,
    category: '国内热门',
    city: '成都',
    score: '4.6',
    style: '九巨擘圆桌会',
    summary: '马斯克与乔布斯论战：马斯克盛赞成都茶馆的松弛感是降解熵增的最佳场所，乔布斯认为锦里盖碗茶具备极简美学。'
  },
  {
    id: 5,
    category: '市井烟火',
    city: '重庆',
    score: '4.5',
    style: '市井烟火寻味',
    summary: '穿行于洪崖洞与老街防空洞火锅之间。8D 魔幻地形与麻辣鲜香的巷子小吃，呈现最真实的人间烟火。'
  },
  {
    id: 6,
    category: '游民天堂',
    city: '巴厘岛 (Canggu)',
    score: '4.7',
    style: '游民宜居测评',
    summary: '海浪、冲浪板与海边咖啡馆。全球 Web3 与 AI 创业者的聚落，极其适合平衡工作与健康生活。'
  },
  {
    id: 7,
    category: '国内热门',
    city: '大理',
    score: '4.4',
    style: '游民宜居测评',
    summary: '苍山洱海边的慢生活。数字游民社区成熟，气候宜人，适合逃离大厂焦虑、进行短期修养与创作。'
  },
  {
    id: 8,
    category: '赛博霓虹',
    city: '深圳',
    score: '4.3',
    style: '赛博朋克游记',
    summary: '华强北的电子元件海洋与南山高新园的夜间灯火。绝对效率导向的硬件创新圣地，运转速率极高。'
  },
  {
    id: 9,
    category: '毒舌避坑',
    city: '威尼斯 (Venice)',
    score: '2.9',
    style: '毒舌避坑指南',
    summary: '水上之城已被旅游团彻底占领。天价的贡多拉与溢价严重的餐馆，纯属一次性打卡景点，极不适合长期居住。'
  },
  {
    id: 10,
    category: '游民天堂',
    city: '里斯本 (Lisbon)',
    score: '4.6',
    style: '九巨擘圆桌会',
    summary: '贝索斯与比尔盖茨对话：欧洲最具性价比的游民首都。阳光海岸与低廉的创业签证吸引了大量跨国人才。'
  },
  {
    id: 11,
    category: '市井烟火',
    city: '广州',
    score: '4.5',
    style: '市井烟火寻味',
    summary: '晨起一盅两件早茶，夜宵深巷生滚粥。老荔湾的骑楼与包容性极强的生活成本，让人倍感温暖。'
  },
  {
    id: 12,
    category: '游民天堂',
    city: '麦德林 (Medellin)',
    score: '4.4',
    style: '游民宜居测评',
    summary: '南美四季如春的奇迹之城。性价比极高的共享公寓与热情的拉丁文化，已成为美洲游民的新宠。'
  },
  {
    id: 13,
    category: '毒舌避坑',
    city: '旧金山 (San Francisco)',
    score: '3.0',
    style: '毒舌避坑指南',
    summary: '硅谷的核心却伴随着天价房租与治安隐患。车窗随时可能被打碎，高昂的生活开销逼退无数初创团队。'
  },
  {
    id: 14,
    category: '赛博霓虹',
    city: '曼谷 (Bangkok)',
    score: '4.6',
    style: '赛博朋克游记',
    summary: '空中轻轨 BTS 在巨型商场与佛寺塔尖间穿梭。古老信仰与近未来商业高度交织，夜生活极其丰富。'
  },
  {
    id: 15,
    category: '国内热门',
    city: '杭州',
    score: '4.2',
    style: '九巨擘圆桌会',
    summary: '秦始皇与柏拉图激辩：西湖的自然水墨画卷与滨江电商集群的碰撞，既有江南韵味又有数字经济冲劲。'
  },
  {
    id: 16,
    category: '市井烟火',
    city: '西安',
    score: '4.4',
    style: '市井烟火寻味',
    summary: '城墙脚下听摇滚，回民街里吃泡馍。千年古都的厚重历史底蕴与接地气的北方面食文化完美融合。'
  },
  {
    id: 17,
    category: '游民天堂',
    city: '布达佩斯 (Budapest)',
    score: '4.5',
    style: '游民宜居测评',
    summary: '多瑙河畔的欧洲性价比之王。废墟酒吧文化与温泉浴场，为数字游民提供低成本的高品质生活体验。'
  },
  {
    id: 18,
    category: '毒舌避坑',
    city: '阿姆斯特丹 (Amsterdam)',
    score: '3.4',
    style: '毒舌避坑指南',
    summary: '风车与运河很美，但租房市场是一场噩梦。常年阴冷多雨的天气和高额消费税会消耗你的热情。'
  },
  {
    id: 19,
    category: '赛博霓虹',
    city: '首尔 (Seoul)',
    score: '4.3',
    style: '赛博朋克游记',
    summary: '江南区的地下高科技商城与 24 小时不熄灭的电竞房。超高速 5G 网络覆盖每一个角落。'
  },
  {
    id: 20,
    category: '国内热门',
    city: '厦门',
    score: '4.1',
    style: '游民宜居测评',
    summary: '环岛路的无敌海景与文艺小资咖啡馆。生活节奏舒适，适合追求精致生活与海边办公的远程工作者。'
  },
  {
    id: 21,
    category: '市井烟火',
    city: '长沙',
    score: '4.4',
    style: '市井烟火寻味',
    summary: '不夜城的不羁狂欢。茶颜悦色、臭豆腐与五一广场的凌晨拥挤人群，充斥着无尽的青春活力。'
  },
  {
    id: 22,
    category: '游民天堂',
    city: '班加罗尔 (Bangalore)',
    score: '4.0',
    style: '游民宜居测评',
    summary: '印度硅谷，全亚洲顶尖的代码与技术人才交汇地。咖啡馆创业氛围极其浓厚，性价比出众。'
  },
  {
    id: 23,
    category: '毒舌避坑',
    city: '伦敦 (London)',
    score: '3.5',
    style: '毒舌避坑指南',
    summary: '博物馆免费但房租贵到怀疑人生。日落极早的阴郁冬天与随时故障的古老地铁，考验游民的钱包与耐心。'
  },
  {
    id: 24,
    category: '赛博霓虹',
    city: '上海',
    score: '4.5',
    style: '赛博朋克游记',
    summary: '陆家嘴天际线的天空之城与梧桐区咖啡馆。国际化程度极高，商业效率与海派文化无缝结合。'
  },
  {
    id: 25,
    category: '市井烟火',
    city: '武汉',
    score: '4.3',
    style: '市井烟火寻味',
    summary: '热干面与长江大桥的豪迈。大江大湖大武汉，吉庆街的夜市与江湖气让人留连忘返。'
  },
  {
    id: 26,
    category: '游民天堂',
    city: '墨西哥城 (Mexico City)',
    score: '4.5',
    style: '游民宜居测评',
    summary: '拉丁美洲的艺术文化心脏。绚丽的街头壁画、顶级的美食名片与极其低廉的高品质租房。'
  },
  {
    id: 27,
    category: '国内热门',
    city: '青岛',
    score: '4.2',
    style: '游民宜居测评',
    summary: '红瓦绿树碧海蓝天。夏日喝着袋装鲜啤酒吃海鲜，冬日看雪后栈桥，极具德式建筑异域风情。'
  },
  {
    id: 28,
    category: '毒舌避坑',
    city: '纽约 (New York)',
    score: '3.3',
    style: '毒舌避坑指南',
    summary: '梦想之城也是金钱熔炉。老鼠横行的地铁与动辄上百刀的日均开销，唯有顶尖高薪族才能从容生存。'
  },
  {
    id: 29,
    category: '赛博霓虹',
    city: '新加坡 (Singapore)',
    score: '4.4',
    style: '赛博朋克游记',
    summary: '滨海湾花园的超级树与高度智能化的城市治理。秩序井然的花园城市，高效且治安极佳。'
  },
  {
    id: 30,
    category: '市井烟火',
    city: '泉州',
    score: '4.5',
    style: '市井烟火寻味',
    summary: '半城烟火半城仙。古不知名小巷里的闽南大厝与烧肉粽，呈现出最质朴的宗教文化与市井温情。'
  }
];

const samples = ref<CitySample[]>(raw30Samples);

const filteredSamples = computed(() => {
  return samples.value.filter(s => {
    const matchCat = currentCategory.value === '全部' || s.category === currentCategory.value;
    const matchQuery = !searchQuery.value.trim() || 
      s.city.includes(searchQuery.value) || 
      s.style.includes(searchQuery.value) || 
      s.summary.includes(searchQuery.value);
    return matchCat && matchQuery;
  });
});

const totalPages = computed(() => Math.ceil(filteredSamples.value.length / pageSize) || 1);

const paginatedSamples = computed(() => {
  const start = (currentPage.value - 1) * pageSize;
  return filteredSamples.value.slice(start, start + pageSize);
});

watch([currentCategory, searchQuery], () => {
  currentPage.value = 1;
});
</script>
