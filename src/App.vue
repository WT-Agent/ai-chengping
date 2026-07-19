<template>
  <div class="app-container">
    <!-- 顶部生成成功浮动 Toast -->
    <transition name="fade">
      <div v-if="showSuccessToast" class="top-success-toast">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="20 6 9 17 4 12"></polyline>
        </svg>
        <span>城市点评测评报告生成成功！</span>
      </div>
    </transition>

    <!-- 右上角常驻分享按钮 -->
    <button class="floating-share-btn" @click="showShareGuide = true">
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="share-icon">
        <circle cx="18" cy="5" r="3"></circle>
        <circle cx="6" cy="12" r="3"></circle>
        <circle cx="18" cy="19" r="3"></circle>
        <line x1="8.59" y1="13.51" x2="15.42" y2="17.49"></line>
        <line x1="15.41" y1="6.51" x2="8.59" y2="10.49"></line>
      </svg>
      <span>分享</span>
    </button>

    <!-- 顶部 App Header (已移除未登录额度提示栏) -->
    <header>
      <h1>{{ appTitle }}</h1>
      <p>智能 AI 体验引擎 · 数字游民城市互动测评</p>
    </header>

    <!-- 活跃动态与使用人数轮播 -->
    <UserTicker />

    <!-- 核心卡片 / 结果与历史记录展示 -->
    <main class="glass-card input-group">
      <div class="card-tabs">
        <button class="tab-btn" :class="{ active: !showHistory }" @click="showHistory = false">
          城市测评
        </button>
        <button class="tab-btn" :class="{ active: showHistory }" @click="showHistory = true">
          历史记录 ({{ historyList.length }})
        </button>
      </div>

      <!-- 本地历史记录视图 -->
      <div v-if="showHistory" class="history-view">
        <div class="history-header">
          <span>本地游民测评历史</span>
          <button v-if="historyList.length > 0" class="clear-all-btn" @click="clearAllHistory">清空全部</button>
        </div>

        <div v-if="historyList.length === 0" class="empty-state">
          <p>暂无历史测评记录</p>
        </div>

        <div v-else class="history-grid">
          <div v-for="item in historyList" :key="item.id" class="history-card">
            <div class="h-card-header">
              <span class="h-card-style">{{ item.styleLabel }}</span>
              <span class="h-card-time">{{ item.timestamp }}</span>
            </div>
            
            <div class="h-card-body">
              <div class="h-card-nomad-title">
                <span class="h-city-tag">城市: {{ item.city }}</span>
                <span class="h-score-badge">综合评分: {{ getAverageScore(item) }}</span>
              </div>

              <!-- 迷你指标条 (已移除 Emoji) -->
              <div class="h-mini-metrics">
                <div class="h-mini-item">生活成本: {{ item.userScores.cost }}/5</div>
                <div class="h-mini-item">网络速度: {{ item.userScores.wifi }}/5</div>
              </div>

              <p class="h-card-excerpt"><strong>测评报告：</strong>{{ cleanExcerpt(item.output) }}</p>
            </div>

            <div class="h-card-actions">
              <button class="h-action-btn load-btn" @click="selectHistoryItem(item)">
                加载详情
              </button>
              <button class="h-action-btn delete-btn" @click="deleteHistoryRecord(item.id)">
                删除
              </button>
            </div>
          </div>
        </div>
      </div>

      <div v-else>
        <!-- 主测评输入区域 -->
        <div v-if="!result" class="divination-setup">
          <div class="selector-group">
            <label class="selector-label">输入要求点评的城市名称</label>
            <input 
              type="text" 
              v-model="inquiryCity" 
              class="city-text-input" 
              placeholder="例如：清迈、巴厘岛、成都、大理、东京..."
            />
          </div>

          <div class="selector-group">
            <label class="selector-label">请滑动评估您对该城市的初始评分 (1-5分)</label>
            <div class="score-sliders">
              <div class="slider-group-item">
                <div class="slider-header">
                  <span class="slider-title">生活成本 (Cost)</span>
                  <span class="slider-value">{{ userScores.cost }} / 5</span>
                </div>
                <input type="range" min="1" max="5" step="1" v-model.number="userScores.cost" class="range-slider" />
              </div>

              <div class="slider-group-item">
                <div class="slider-header">
                  <span class="slider-title">网络速度 (Wi-Fi)</span>
                  <span class="slider-value">{{ userScores.wifi }} / 5</span>
                </div>
                <input type="range" min="1" max="5" step="1" v-model.number="userScores.wifi" class="range-slider" />
              </div>

              <div class="slider-group-item">
                <div class="slider-header">
                  <span class="slider-title">天气气候 (Weather)</span>
                  <span class="slider-value">{{ userScores.weather }} / 5</span>
                </div>
                <input type="range" min="1" max="5" step="1" v-model.number="userScores.weather" class="range-slider" />
              </div>

              <div class="slider-group-item">
                <div class="slider-header">
                  <span class="slider-title">安全系数 (Safety)</span>
                  <span class="slider-value">{{ userScores.safety }} / 5</span>
                </div>
                <input type="range" min="1" max="5" step="1" v-model.number="userScores.safety" class="range-slider" />
              </div>

              <div class="slider-group-item">
                <div class="slider-header">
                  <span class="slider-title">游民友好度 (Friendliness)</span>
                  <span class="slider-value">{{ userScores.nomad }} / 5</span>
                </div>
                <input type="range" min="1" max="5" step="1" v-model.number="userScores.nomad" class="range-slider" />
              </div>
            </div>
          </div>

          <div class="selector-group">
            <label class="selector-label">输入您的个人经历或印象 (选填)</label>
            <textarea 
              v-model="userInput" 
              placeholder="请输入您对该城市的具体感受，例如：古城氛围很棒，咖啡馆遍地，但夏天的天气有点闷热..."
              rows="4"
            ></textarea>
          </div>

          <div class="selector-group">
            <label class="selector-label">选择点评维度与视角流派</label>
            <select v-model="activeStyle" class="style-select">
              <option 
                v-for="style in styleOptions" 
                :key="style.value" 
                :value="style.value"
              >
                {{ style.label }}
              </option>
            </select>
          </div>

          <button 
            class="action-btn" 
            :disabled="loading || !inquiryCity.trim()" 
            @click="handleGenerate"
          >
            {{ loading ? '城市数据精算中...' : '开始一键生成城市点评' }}
          </button>

          <!-- 异常提示 -->
          <div v-if="errorMsg" class="error-banner">
            {{ errorMsg }}
          </div>
        </div>

        <!-- 测评结果展现 -->
        <div v-else class="divination-result">
          <!-- 双轨游民数据对比看板 -->
          <div v-if="aiScores" class="nomad-dashboard">
            <div class="dashboard-header">
              <span class="d-title">城市指标数据对比看板</span>
              <span class="d-sub">用户打分 vs AI 共识</span>
            </div>

            <div class="nomad-metrics-list">
              <div class="nomad-metric-item">
                <div class="m-label-line">
                  <span class="m-name">生活成本 (Cost)</span>
                  <span class="m-comp">{{ userScores.cost }}/5 <span class="vs-divider">|</span> AI: {{ aiScores.cost }}/5</span>
                </div>
                <div class="m-bar-track">
                  <div class="m-bar-user" :style="{ width: (userScores.cost * 20) + '%' }"></div>
                  <div class="m-bar-ai" :style="{ width: (aiScores.cost * 20) + '%' }"></div>
                </div>
              </div>

              <div class="nomad-metric-item">
                <div class="m-label-line">
                  <span class="m-name">网络速度 (Wi-Fi)</span>
                  <span class="m-comp">{{ userScores.wifi }}/5 <span class="vs-divider">|</span> AI: {{ aiScores.wifi }}/5</span>
                </div>
                <div class="m-bar-track">
                  <div class="m-bar-user" :style="{ width: (userScores.wifi * 20) + '%' }"></div>
                  <div class="m-bar-ai" :style="{ width: (aiScores.wifi * 20) + '%' }"></div>
                </div>
              </div>

              <div class="nomad-metric-item">
                <div class="m-label-line">
                  <span class="m-name">天气气候 (Weather)</span>
                  <span class="m-comp">{{ userScores.weather }}/5 <span class="vs-divider">|</span> AI: {{ aiScores.weather }}/5</span>
                </div>
                <div class="m-bar-track">
                  <div class="m-bar-user" :style="{ width: (userScores.weather * 20) + '%' }"></div>
                  <div class="m-bar-ai" :style="{ width: (aiScores.weather * 20) + '%' }"></div>
                </div>
              </div>

              <div class="nomad-metric-item">
                <div class="m-label-line">
                  <span class="m-name">安全系数 (Safety)</span>
                  <span class="m-comp">{{ userScores.safety }}/5 <span class="vs-divider">|</span> AI: {{ aiScores.safety }}/5</span>
                </div>
                <div class="m-bar-track">
                  <div class="m-bar-user" :style="{ width: (userScores.safety * 20) + '%' }"></div>
                  <div class="m-bar-ai" :style="{ width: (aiScores.safety * 20) + '%' }"></div>
                </div>
              </div>

              <div class="nomad-metric-item">
                <div class="m-label-line">
                  <span class="m-name">游民友好度 (Friendliness)</span>
                  <span class="m-comp">{{ userScores.nomad }}/5 <span class="vs-divider">|</span> AI: {{ aiScores.nomad }}/5</span>
                </div>
                <div class="m-bar-track">
                  <div class="m-bar-user" :style="{ width: (userScores.nomad * 20) + '%' }"></div>
                  <div class="m-bar-ai" :style="{ width: (aiScores.nomad * 20) + '%' }"></div>
                </div>
              </div>
            </div>
          </div>

          <div class="result-header">
            <div class="result-title-group">
              <span class="result-title">城市点评测评报告</span>
              <span class="success-badge">生成成功</span>
            </div>
            <div class="button-actions">
              <button class="icon-btn" @click="copyText">
                {{ copied ? '已复制' : '复制报告' }}
              </button>
              <button class="icon-btn highlight" @click="showShareCard = true">
                生成分享卡片
              </button>
              <button class="icon-btn restart-btn" @click="resetForm">
                重新测评
              </button>
            </div>
          </div>

          <!-- 加载中骨架屏 -->
          <div v-if="loading" class="skeleton">
            <div class="skeleton-line" style="width: 80%"></div>
            <div class="skeleton-line" style="width: 95%"></div>
            <div class="skeleton-line" style="width: 60%"></div>
            <div class="skeleton-line" style="width: 75%"></div>
          </div>

          <!-- 渲染回复 -->
          <div v-else-if="result" class="output-content">
            {{ displayResultText }}
          </div>
        </div>
      </div>
    </main>

    <!-- 演示案例区组件 (模块三：30 条城市点评精选案例展示) -->
    <DemoShowcase @use-sample="handleUseSample" />

    <!-- 底部隐私与服务条款链接 -->
    <footer class="footer-links">
      <button class="footer-link-btn" @click="showPrivacy = true">Privacy Policy</button>
      <button class="footer-link-btn" @click="showTerms = true">Terms of Service</button>
      <button class="footer-link-btn" @click="showContact = true">Contact Us</button>
    </footer>

    <!-- 隐私政策弹窗 -->
    <div v-if="showPrivacy" class="modal-overlay" @click.self="showPrivacy = false">
      <div class="modal-content">
        <h3>Privacy Policy</h3>
        <div class="modal-text-content modal-scroll-area">
          <p>我们非常重视您的隐私。您在本应用中输入的城市名称与评价仅用于实时大模型城市点评生成，我们不会在服务器端进行永久存储或记录。</p>
          <p>为了记录您的测评历史与免费额度，本应用会在您的浏览器本地（localStorage）保存相关数据。</p>
        </div>
        <button class="modal-btn" @click="showPrivacy = false">关闭</button>
      </div>
    </div>

    <!-- 服务条款弹窗 -->
    <div v-if="showTerms" class="modal-overlay" @click.self="showTerms = false">
      <div class="modal-content">
        <h3>Terms of Service</h3>
        <div class="modal-text-content modal-scroll-area">
          <p>欢迎使用我们的 AI 城市点评微应用。本应用仅提供城市生活体验与旅游避坑参考，点评内容不作为任何投资或定居政策的唯一依据。</p>
        </div>
        <button class="modal-btn" @click="showTerms = false">关闭</button>
      </div>
    </div>

    <!-- 联系我们弹窗 (自适应高度 + weixin.png & dingtalk.png 展示) -->
    <div v-if="showContact" class="modal-overlay" @click.self="showContact = false">
      <div class="modal-content contact-modal-content">
        <h3>Contact Us</h3>
        <div class="modal-text-content contact-card-body">
          <p>如果您在使用过程中遇到任何问题，或有合作意向，可以通过以下方式联系我们：</p>
          <div class="contact-qr-container">
            <div class="contact-qr-card">
              <img :src="weixinImg" alt="微信联系" class="contact-qr-img" />
              <span class="contact-qr-label">微信联系</span>
            </div>
            <div class="contact-qr-card">
              <img :src="dingtalkImg" alt="钉钉交流" class="contact-qr-img" />
              <span class="contact-qr-label">钉钉交流</span>
            </div>
          </div>
          <p class="contact-email">反馈邮箱: <span style="color: var(--primary-color);">us@wuxian.xyz</span></p>
        </div>
        <button class="modal-btn" @click="showContact = false">关闭</button>
      </div>
    </div>

    <!-- 裂变拦截弹窗 (模块四：裂变机制) -->
    <FissionModal 
      :visible="showFission" 
      :wechat-id="wechatId"
      @unlocked="handleUnlocked"
    />

    <!-- 分享卡片弹窗 (模块二扩展) -->
    <ShareCardModal
      :visible="showShareCard"
      :content="displayResultText"
      :wechat-id="wechatId"
      @close="showShareCard = false"
    />

    <!-- 微信 H5 分享引导浮层 -->
    <div v-if="showShareGuide" class="share-guide-overlay" @click="handleShareClose">
      <div class="share-guide-arrow">↗</div>
      <div class="share-guide-content">
        <p>点击右上角菜单 <strong>•••</strong></p>
        <p>选择 <strong>「分享到朋友圈」</strong></p>
        <p class="share-guide-sub">分享这款高效率的 AI 智能微应用</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';
import UserTicker from './components/UserTicker.vue';
import FissionModal from './components/FissionModal.vue';
import DemoShowcase from './components/DemoShowcase.vue';
import ShareCardModal from './components/ShareCardModal.vue';
import appConfig from './config.json';
import weixinImg from '../asset/weixin.png';
import dingtalkImg from '../asset/dingtalk.png';

const appTitle = ref(appConfig.title || '网腾无限AI 城市点评');
const wechatId = ref(appConfig.wechatId || 'ai_wuxian_xyz');
const promptTopic = ref(appConfig.promptTopic || '');

const inquiryCity = ref('清迈');
const userInput = ref('');
const loading = ref(false);
const errorMsg = ref('');
const result = ref('');
const copied = ref(false);
const showSuccessToast = ref(false);
const showFission = ref(false);
const showPrivacy = ref(false);
const showTerms = ref(false);
const showContact = ref(false);
const showShareGuide = ref(false);
const showShareCard = ref(false);

const userScores = ref({
  cost: 4,
  wifi: 4,
  weather: 4,
  safety: 4,
  nomad: 5
});

const aiScores = ref<{ cost: number; wifi: number; weather: number; safety: number; nomad: number; } | null>(null);

const styleOptions = [
  { label: '九巨擘圆桌会 (9大科技巨擘跨时空论战)', value: '九巨擘圆桌会' },
  { label: '赛博朋克游记 (近未来霓虹高科技视角)', value: '赛博朋克游记' },
  { label: '毒舌避坑指南 (辛辣爆笑撕开网红滤镜)', value: '毒舌避坑指南' },
  { label: '市井烟火寻味 (深入街巷感受人间风味)', value: '市井烟火寻味' },
  { label: '游民宜居测评 (专业数字游民性价比硬核打分)', value: '游民宜居测评' }
];

const activeStyle = ref(styleOptions[0].value);

interface HistoryItem {
  id: string;
  timestamp: string;
  city: string;
  input: string;
  styleLabel: string;
  userScores: { cost: number; wifi: number; weather: number; safety: number; nomad: number; };
  aiScores: { cost: number; wifi: number; weather: number; safety: number; nomad: number; } | null;
  output: string;
}

const historyList = ref<HistoryItem[]>([]);
const showHistory = ref(false);

const loadHistory = () => {
  try {
    const raw = localStorage.getItem('chengping_history_records');
    historyList.value = raw ? JSON.parse(raw) : [];
  } catch (e) {
    historyList.value = [];
  }
};

const saveHistory = () => {
  localStorage.setItem('chengping_history_records', JSON.stringify(historyList.value));
};

const addHistoryRecord = () => {
  const matched = styleOptions.find(o => o.value === activeStyle.value);
  const styleLabel = matched ? matched.label : '点评视角';

  const newItem: HistoryItem = {
    id: Date.now().toString(),
    timestamp: new Date().toLocaleString(),
    city: inquiryCity.value,
    input: userInput.value,
    styleLabel,
    userScores: { ...userScores.value },
    aiScores: aiScores.value ? { ...aiScores.value } : null,
    output: result.value
  };
  historyList.value.unshift(newItem);
  saveHistory();
};

const deleteHistoryRecord = (id: string) => {
  historyList.value = historyList.value.filter(item => item.id !== id);
  saveHistory();
};

const clearAllHistory = () => {
  if (confirm('确认清空所有历史城市测评记录吗？此操作不可恢复。')) {
    historyList.value = [];
    saveHistory();
  }
};

const selectHistoryItem = (item: HistoryItem) => {
  inquiryCity.value = item.city;
  userInput.value = item.input;
  userScores.value = { ...item.userScores };
  aiScores.value = item.aiScores ? { ...item.aiScores } : null;
  result.value = item.output;
  showHistory.value = false;
};

const getAverageScore = (item: HistoryItem) => {
  const s = item.aiScores || item.userScores;
  const avg = (s.cost + s.wifi + s.weather + s.safety + s.nomad) / 5;
  return avg.toFixed(1);
};

const parseAIScores = (text: string) => {
  const match = text.match(/\[AI_SCORES\](.*?)\[\/AI_SCORES\]/);
  if (match) {
    const scoreStr = match[1].trim();
    const scores: Record<string, number> = {};
    scoreStr.split(',').forEach(item => {
      const [key, val] = item.split(':');
      if (key && val) {
        scores[key.trim()] = Math.min(5, Math.max(1, parseInt(val.trim(), 10) || 3));
      }
    });
    return {
      cost: scores.cost || 3,
      wifi: scores.wifi || 3,
      weather: scores.weather || 3,
      safety: scores.safety || 3,
      nomad: scores.nomad || 3
    };
  }
  return null;
};

const cleanResponseText = (text: string) => {
  return text.replace(/\[AI_SCORES\][\s\S]*?\[\/AI_SCORES\]/gi, '').trim();
};

const displayResultText = computed(() => {
  return cleanResponseText(result.value);
});

const cleanExcerpt = (text: string) => {
  const cleaned = cleanResponseText(text);
  return cleaned.length > 80 ? cleaned.slice(0, 80) + '...' : cleaned;
};

onMounted(() => {
  loadHistory();
});

const handleShareClose = () => {
  showShareGuide.value = false;
  localStorage.setItem('shared_fission', 'true');
};

const isLimitReached = computed(() => {
  const uses = parseInt(localStorage.getItem('free_uses') || '0', 10);
  const shared = localStorage.getItem('shared_fission') === 'true';
  return uses >= 3 && !shared;
});

const apiEndpoint = import.meta.env.DEV
  ? '/api/local/generate'
  : (import.meta.env.VITE_API_ENDPOINT || 'https://api.wuxian.xyz/api/v1/generate');

const triggerSuccessToast = () => {
  showSuccessToast.value = true;
  setTimeout(() => {
    showSuccessToast.value = false;
  }, 3000);
};

const handleGenerate = async () => {
  if (isLimitReached.value) {
    showFission.value = true;
    return;
  }

  loading.value = true;
  errorMsg.value = '';
  result.value = '';
  aiScores.value = null;

  try {
    const fullPrompt = `【目标城市】：${inquiryCity.value}。${userInput.value.trim() ? '个人经历与印象：' + userInput.value : ''}\n【用户打分】：生活成本:${userScores.value.cost}, 网速:${userScores.value.wifi}, 天气:${userScores.value.weather}, 安全:${userScores.value.safety}, 游民友好:${userScores.value.nomad}\n【选定流派】：${activeStyle.value}\n${promptTopic.value}`;

    const response = await fetch(apiEndpoint, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      credentials: 'include',
      body: JSON.stringify({
        taskType: 'text',
        prompt: fullPrompt,
        style: activeStyle.value
      })
    });

    const data = await response.json();
    if (data.error) {
      errorMsg.value = data.error;
    } else {
      result.value = data.result;
      aiScores.value = parseAIScores(data.result);
      addHistoryRecord();
      triggerSuccessToast();
      
      const currentUses = parseInt(localStorage.getItem('free_uses') || '0', 10);
      localStorage.setItem('free_uses', (currentUses + 1).toString());
    }
  } catch (err: any) {
    errorMsg.value = '请求接口失败，请检查网络或本地代理服务。';
  } finally {
    loading.value = false;
  }
};

const resetForm = () => {
  result.value = '';
  aiScores.value = null;
};

const handleUseSample = (sampleCity: string) => {
  inquiryCity.value = sampleCity;
  showHistory.value = false;
  window.scrollTo({ top: 0, behavior: 'smooth' });
};

const handleUnlocked = () => {
  showFission.value = false;
  handleGenerate();
};

const copyText = async () => {
  try {
    await navigator.clipboard.writeText(displayResultText.value);
    copied.value = true;
    setTimeout(() => {
      copied.value = false;
    }, 2000);
  } catch (err) {
    errorMsg.value = '复制失败，请手动选择复制。';
  }
};
</script>
