<template>
  <div class="app-container">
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

    <header>
      <h1>{{ appTitle }}</h1>
      <p>智能 AI 体验引擎 · 数字游民城市互动测评</p>
    </header>

    <!-- 活跃动态 -->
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
                <span class="h-city-tag">📍 {{ item.city }}</span>
                <span class="h-score-badge">🚀 Score: {{ getAverageScore(item) }}</span>
              </div>

              <!-- 迷你指标条 -->
              <div class="h-mini-metrics">
                <div class="h-mini-item">💰 Cost: {{ item.userScores.cost }}/5</div>
                <div class="h-mini-item">📶 Wi-Fi: {{ item.userScores.wifi }}/5</div>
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
            <label class="selector-label">请滑动给出您的初始评分</label>
            <div class="score-sliders">
              <div class="slider-group-item">
                <div class="slider-header">
                  <span class="slider-title">💰 生活成本 (Cost)</span>
                  <span class="slider-value">{{ userScores.cost }} / 5</span>
                </div>
                <input type="range" min="1" max="5" step="1" v-model.number="userScores.cost" class="range-slider" />
              </div>

              <div class="slider-group-item">
                <div class="slider-header">
                  <span class="slider-title">📶 网络状况 (Wi-Fi)</span>
                  <span class="slider-value">{{ userScores.wifi }} / 5</span>
                </div>
                <input type="range" min="1" max="5" step="1" v-model.number="userScores.wifi" class="range-slider" />
              </div>

              <div class="slider-group-item">
                <div class="slider-header">
                  <span class="slider-title">☀️ 天气气候 (Weather)</span>
                  <span class="slider-value">{{ userScores.weather }} / 5</span>
                </div>
                <input type="range" min="1" max="5" step="1" v-model.number="userScores.weather" class="range-slider" />
              </div>

              <div class="slider-group-item">
                <div class="slider-header">
                  <span class="slider-title">🛡️ 安全系数 (Safety)</span>
                  <span class="slider-value">{{ userScores.safety }} / 5</span>
                </div>
                <input type="range" min="1" max="5" step="1" v-model.number="userScores.safety" class="range-slider" />
              </div>

              <div class="slider-group-item">
                <div class="slider-header">
                  <span class="slider-title">☕ 游民友好 (Friendliness)</span>
                  <span class="slider-value">{{ userScores.nomad }} / 5</span>
                </div>
                <input type="range" min="1" max="5" step="1" v-model.number="userScores.nomad" class="range-slider" />
              </div>
            </div>
          </div>

          <div class="selector-group">
            <label class="selector-label">输入您的游玩经历或个人印象 (选填)</label>
            <textarea 
              v-model="userInput" 
              placeholder="请输入真实的体验感受，AI将结合这些经历和评分给出针对性的测评和AI共识对比（如：物价确实便宜，但咖啡馆插座较少，夜间网速有点卡）..."
            ></textarea>
          </div>

          <div class="selector-group">
            <label class="selector-label">选择测评流派与视角</label>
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
            :disabled="!inquiryCity.trim() || loading" 
            @click="handleGenerate"
          >
            {{ loading ? '测评计算中...' : '提交城市测评' }}
          </button>
        </div>

        <!-- 测评结果展现 -->
        <div v-else class="divination-result">
          <!-- 数据对比看板 -->
          <div v-if="aiScores" class="comparison-dashboard">
            <h3 class="dashboard-title">📊 游民数据指标对比 (用户评分 vs AI共识)</h3>
            <div class="comparison-grid">
              <div v-for="metric in metricsList" :key="metric.key" class="comparison-row">
                <div class="metric-info">
                  <span class="metric-label">{{ metric.icon }} {{ metric.label }}</span>
                  <span class="metric-scores-text">
                    用户评分: <strong style="color: var(--primary-color)">{{ userScores[metric.key] }}</strong> | 
                    AI共识: <strong style="color: var(--accent-color)">{{ aiScores[metric.key] }}</strong>
                  </span>
                </div>
                <div class="comparison-bars">
                  <!-- 用户评分条 (紫色) -->
                  <div class="bar-container">
                    <span class="bar-label">用户</span>
                    <div class="bar-bg">
                      <div class="bar-fill user-fill" :style="{ width: userScores[metric.key] * 20 + '%' }"></div>
                    </div>
                  </div>
                  <!-- AI评分条 (青色) -->
                  <div class="bar-container">
                    <span class="bar-label">AI</span>
                    <div class="bar-bg">
                      <div class="bar-fill ai-fill" :style="{ width: aiScores[metric.key] * 20 + '%' }"></div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="result-header">
            <span class="result-title">📍 {{ inquiryCity }} 测评报告</span>
            <div class="button-actions">
              <button class="icon-btn" @click="copyText">
                {{ copied ? '已复制' : '复制测评' }}
              </button>
              <button class="icon-btn" @click="showShareGuide = true">
                分享朋友圈
              </button>
              <button class="icon-btn" @click="resetReview">
                重新测评
              </button>
            </div>
          </div>

          <div class="ai-response-wrapper">
            <div class="output-content" style="text-align: left;">{{ cleanResponseText(result) }}</div>
          </div>
        </div>

        <!-- 加载状态 -->
        <div v-if="loading" class="ai-loading">
          <div class="spinner"></div>
          <p>大模型正在综合您的打分与全球游民数据库，精算共识得分并撰写深度报告...</p>
        </div>

        <!-- 异常提示 -->
        <div v-if="errorMsg" style="color: var(--accent-color); font-size: 0.85rem; text-align: center; margin-top: 0.5rem;">
          {{ errorMsg }}
        </div>
      </div>
    </main>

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
          <p>我们非常重视您的隐私。您在本应用中输入的所有城市名称、游玩经历评分与感受均仅用于实时大模型分析，我们不会在服务器端进行永久性存储。</p>
          <p>为了保存您的历史测评卡片并记录免费试用次数，本应用会使用浏览器本地存储（localStorage）保存相关历史数据。</p>
        </div>
        <button class="modal-btn" @click="showPrivacy = false">关闭</button>
      </div>
    </div>

    <!-- 服务条款弹窗 -->
    <div v-if="showTerms" class="modal-overlay" @click.self="showTerms = false">
      <div class="modal-content">
        <h3>Terms of Service</h3>
        <div class="modal-text-content modal-scroll-area">
          <p>欢迎使用我们的 AI 城市点评与测评服务。使用本应用即代表您同意并承诺遵守当地有关人工智能生成内容的法律法规。</p>
          <p>测评中包含的各项评分和分析报告均由 AI 模型计算推演产生，仅供数字游民及旅游出行参考、交流使用，不构成任何硬性的落户、投资、购房或专业决策依据。</p>
        </div>
        <button class="modal-btn" @click="showTerms = false">关闭</button>
      </div>
    </div>

    <!-- 联系我们弹窗 -->
    <div v-if="showContact" class="modal-overlay" @click.self="showContact = false">
      <div class="modal-content" style="max-width: 420px;">
        <h3>Contact Us</h3>
        <div class="modal-text-content">
          <p>如果您在使用过程中遇到任何问题，或有合作意向，可以通过微信或钉钉联系我们：</p>
          <div style="display: flex; gap: 1rem; justify-content: center; margin-top: 0.5rem; margin-bottom: 0.5rem; flex-wrap: wrap;">
            <div style="text-align: center;">
              <img :src="weixinImg" alt="微信二维码" style="width: 130px; height: 130px; border-radius: 8px; border: 1px solid rgba(255,255,255,0.1);" />
              <div style="font-size: 0.75rem; margin-top: 0.25rem; color: var(--text-secondary);">微信</div>
            </div>
            <div style="text-align: center;">
              <img :src="dingtalkImg" alt="钉钉二维码" style="width: 130px; height: 130px; border-radius: 8px; border: 1px solid rgba(255,255,255,0.1);" />
              <div style="font-size: 0.75rem; margin-top: 0.25rem; color: var(--text-secondary);">钉钉</div>
            </div>
          </div>
        </div>
        <button class="modal-btn" @click="showContact = false">关闭</button>
      </div>
    </div>

    <!-- 裂变拦截弹窗 -->
    <FissionModal 
      :visible="showFission" 
      :wechat-id="wechatId"
      @unlocked="handleUnlocked"
    />

    <!-- 分享引导浮层 -->
    <div v-if="showShareGuide" class="share-guide-overlay" @click="handleShareClose">
      <div class="share-guide-arrow">↗</div>
      <div class="share-guide-content">
        <p>点击右上角菜单 <strong>•••</strong></p>
        <p>选择 <strong>「分享到朋友圈」</strong></p>
        <p class="share-guide-sub">让好友一起探索全球城市的游民宜居度</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';
import UserTicker from './components/UserTicker.vue';
import FissionModal from './components/FissionModal.vue';
import appConfig from './config.json';
import weixinImg from '../asset/weixin.png';
import dingtalkImg from '../asset/dingtalk.png';

// 读取动态配置
const appTitle = ref(appConfig.title || '网腾无限AI 城市点评');
const wechatId = ref(appConfig.wechatId || 'ai_wuxian_xyz');
const promptTopic = ref(appConfig.promptTopic || '');

const inquiryCity = ref('');
const userInput = ref('');
const loading = ref(false);
const errorMsg = ref('');
const result = ref('');
const copied = ref(false);
const showFission = ref(false);
const showPrivacy = ref(false);
const showTerms = ref(false);
const showContact = ref(false);
const showShareGuide = ref(false);

const userScores = ref({
  cost: 3,
  wifi: 3,
  weather: 3,
  safety: 3,
  nomad: 3
});

const aiScores = ref<{ cost: number; wifi: number; weather: number; safety: number; nomad: number; } | null>(null);

const styleOptions = [
  { label: '九巨擘圆桌会', value: '九巨擘圆桌会流派：马斯克、比尔盖茨、扎克伯格、贝索斯、乔布斯、柏拉图、爱因斯坦、特斯拉、秦始皇共9人针对该城市展开激烈论辩。' },
  { label: '赛博朋克游记', value: '赛博朋克流派：把城市重构为高科技低生活的近未来霓虹科幻境。' },
  { label: '毒舌避坑指南', value: '毒舌避坑流派：撕开滤镜，辛辣幽默，爆笑吐槽槽点。' },
  { label: '市井烟火寻味', value: '市井烟火流派：文艺温暖，侧重街巷美食和老街生活温度。' },
  { label: '游民宜居测评', value: '游民宜居流派：硬核对比咖啡馆、联合办公、签证、总体性价比及治安。' }
];

const activeStyle = ref(styleOptions[0].value);

const metricsList = [
  { key: 'cost', label: '生活成本 (Cost)', icon: '💰' },
  { key: 'wifi', label: '网络速度 (Wi-Fi)', icon: '📶' },
  { key: 'weather', label: '天气气候 (Weather)', icon: '☀️' },
  { key: 'safety', label: '安全系数 (Safety)', icon: '🛡' },
  { key: 'nomad', label: '游民友好 (Friendliness)', icon: '☕' }
] as const;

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
  const styleLabel = matched ? matched.label : '测评流派';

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
  if (confirm('确认清空所有历史测评记录吗？此操作不可恢复。')) {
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

const cleanExcerpt = (text: string) => {
  const cleaned = cleanResponseText(text);
  return cleaned.length > 80 ? cleaned.slice(0, 80) + '...' : cleaned;
};

// 从大模型返回的回复中提取 AI 判定评分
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
  return text.replace(/\[AI_SCORES\].*?\[\/AI_SCORES\]/g, '').trim();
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
    const response = await fetch(apiEndpoint, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        taskType: 'text',
        prompt: `起卦主题：${promptTopic.value}。要求点评的城市名称：${inquiryCity.value}。用户初始评分：生活成本 ${userScores.value.cost}分，网速 ${userScores.value.wifi}分，天气 ${userScores.value.weather}分，安全 ${userScores.value.safety}分，游民友好度 ${userScores.value.nomad}分。用户补充经历感受：${userInput.value}。流派倾向：${activeStyle.value}`,
        style: activeStyle.value
      })
    });

    const data = await response.json();
    if (data.error) {
      errorMsg.value = data.error;
    } else {
      result.value = data.result;
      
      // 解析 AI 判定评分并落盘
      const parsed = parseAIScores(data.result);
      if (parsed) {
        aiScores.value = parsed;
      } else {
        // 如果AI没输出，则默认使用用户打分
        aiScores.value = { ...userScores.value };
      }

      // 自动存储历史
      addHistoryRecord();
      
      // 累加免费次数
      const currentUses = parseInt(localStorage.getItem('free_uses') || '0', 10);
      localStorage.setItem('free_uses', (currentUses + 1).toString());
    }
  } catch (err: any) {
    errorMsg.value = '请求接口失败，请检查网络或本地代理服务。';
  } finally {
    loading.value = false;
  }
};

const handleUnlocked = () => {
  showFission.value = false;
  handleGenerate();
};

const resetReview = () => {
  userInput.value = '';
  inquiryCity.value = '';
  result.value = '';
  aiScores.value = null;
  errorMsg.value = '';
  userScores.value = { cost: 3, wifi: 3, weather: 3, safety: 3, nomad: 3 };
};

const copyText = async () => {
  try {
    const cleanedText = cleanResponseText(result.value);
    await navigator.clipboard.writeText(cleanedText);
    copied.value = true;
    setTimeout(() => {
      copied.value = false;
    }, 2000);
  } catch (err) {
    errorMsg.value = '复制失败，请手动选择复制。';
  }
};
</script>

<style scoped>
.city-text-input {
  width: 100%;
  padding: 0.75rem 1rem;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  color: var(--text-primary);
  font-family: inherit;
  font-size: 0.9rem;
  outline: none;
  transition: all 0.3s ease;
}

.city-text-input:focus {
  border-color: var(--primary-color);
  box-shadow: 0 0 10px rgba(168, 85, 247, 0.2);
}

/* 评分滑块 */
.score-sliders {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.25rem;
  margin-bottom: 0.5rem;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.04);
  padding: 1.25rem;
  border-radius: 12px;
}

.slider-group-item {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  text-align: left;
}

.slider-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.8rem;
  color: var(--text-secondary);
}

.slider-title {
  font-weight: 500;
}

.slider-value {
  color: var(--primary-color);
  font-weight: bold;
}

.range-slider {
  -webkit-appearance: none;
  width: 100%;
  height: 6px;
  border-radius: 3px;
  background: rgba(255, 255, 255, 0.1);
  outline: none;
  cursor: pointer;
  transition: background 0.3s;
}

.range-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: var(--primary-color);
  cursor: pointer;
  box-shadow: 0 0 10px rgba(168, 85, 247, 0.5);
  transition: transform 0.1s ease;
}

.range-slider::-webkit-slider-thumb:hover {
  transform: scale(1.2);
}

/* 对比看板 */
.comparison-dashboard {
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 12px;
  padding: 1.25rem;
  margin-bottom: 1.5rem;
  text-align: left;
}

.dashboard-title {
  font-size: 0.95rem;
  margin-top: 0;
  margin-bottom: 1.25rem;
  color: var(--text-primary);
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  padding-bottom: 0.5rem;
}

.comparison-grid {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.comparison-row {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.metric-info {
  display: flex;
  justify-content: space-between;
  font-size: 0.85rem;
  font-weight: 500;
}

.metric-label {
  color: var(--text-primary);
}

.metric-scores-text {
  color: var(--text-secondary);
}

.comparison-bars {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}

.bar-container {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.bar-label {
  font-size: 0.7rem;
  color: var(--text-secondary);
  width: 25px;
}

.bar-bg {
  flex: 1;
  height: 8px;
  background: rgba(255, 255, 255, 0.08);
  border-radius: 4px;
  overflow: hidden;
}

.bar-fill {
  height: 100%;
  border-radius: 4px;
  transition: width 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.user-fill {
  background: linear-gradient(90deg, #a855f7 0%, #d946ef 100%);
  box-shadow: 0 0 8px rgba(168, 85, 247, 0.4);
}

.ai-fill {
  background: linear-gradient(90deg, #06b6d4 0%, #3b82f6 100%);
  box-shadow: 0 0 8px rgba(6, 182, 212, 0.4);
}

/* 历史卡片定制：Nomad Style */
.h-card-nomad-title {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.5rem;
}

.h-city-tag {
  font-size: 1.1rem;
  font-weight: bold;
  color: var(--text-primary);
}

.h-score-badge {
  background: rgba(16, 185, 129, 0.15);
  color: #10b981;
  padding: 0.2rem 0.5rem;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: bold;
}

.h-mini-metrics {
  display: flex;
  gap: 0.75rem;
  margin-bottom: 0.5rem;
}

.h-mini-item {
  font-size: 0.75rem;
  color: var(--text-secondary);
  background: rgba(255, 255, 255, 0.04);
  padding: 0.15rem 0.4rem;
  border-radius: 4px;
  border: 1px solid rgba(255, 255, 255, 0.04);
}

/* 分享样式与浮层 */
.share-guide-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(17, 14, 36, 0.9);
  z-index: 1000;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  padding: 2rem;
  box-sizing: border-box;
  color: #fff;
  cursor: pointer;
}

.share-guide-arrow {
  font-size: 3rem;
  color: var(--primary-color);
  animation: bounce 1s infinite alternate;
  margin-right: 1.5rem;
}

.share-guide-content {
  text-align: center;
  width: 100%;
  margin-top: 2rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.share-guide-content p {
  font-size: 1.2rem;
  margin: 0;
}

.share-guide-sub {
  font-size: 0.9rem;
  color: var(--text-secondary);
  margin-top: 1rem !important;
}

@keyframes bounce {
  from { transform: translateY(0); }
  to { transform: translateY(-10px); }
}

/* 右上角常驻分享按钮 */
.floating-share-btn {
  position: fixed;
  top: 1rem;
  right: 1rem;
  z-index: 99;
  display: flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.5rem 0.8rem;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 20px;
  color: var(--text-primary);
  font-size: 0.8rem;
  font-weight: 500;
  cursor: pointer;
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  transition: all 0.2s ease;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.floating-share-btn:hover {
  background: rgba(255, 255, 255, 0.15);
  border-color: var(--primary-color);
  box-shadow: 0 4px 16px rgba(168, 85, 247, 0.2);
}

.share-icon {
  width: 14px;
  height: 14px;
}

/* 历史记录选项卡 */
.card-tabs {
  display: flex;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  margin-bottom: 1.25rem;
  gap: 0.5rem;
}

.tab-btn {
  background: none;
  border: none;
  padding: 0.5rem 1rem;
  color: var(--text-secondary);
  font-size: 0.9rem;
  font-weight: bold;
  cursor: pointer;
  border-bottom: 2px solid transparent;
  transition: all 0.2s ease;
}

.tab-btn:hover {
  color: var(--text-primary);
}

.tab-btn.active {
  color: var(--primary-color);
  border-bottom-color: var(--primary-color);
}

/* 历史卡片网格 */
.history-view {
  text-align: left;
}

.history-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.clear-all-btn {
  background: none;
  border: none;
  color: var(--accent-color);
  font-size: 0.8rem;
  cursor: pointer;
  transition: opacity 0.2s ease;
}

.clear-all-btn:hover {
  opacity: 0.8;
}

.empty-state {
  text-align: center;
  padding: 3rem 1rem;
  color: var(--text-secondary);
  font-size: 0.9rem;
}

.history-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 1rem;
}

.history-card {
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  transition: all 0.3s ease;
}

.history-card:hover {
  background: rgba(255, 255, 255, 0.04);
  border-color: rgba(168, 85, 247, 0.2);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

.h-card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.75rem;
}

.h-card-style {
  background: rgba(168, 85, 247, 0.15);
  color: var(--primary-color);
  padding: 0.2rem 0.5rem;
  border-radius: 4px;
  font-weight: bold;
}

.h-card-time {
  color: var(--text-secondary);
}

.h-card-body {
  flex: 1;
  font-size: 0.85rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.h-card-excerpt {
  color: var(--text-primary);
  overflow: hidden;
  text-overflow: ellipsis;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  margin: 0;
  white-space: pre-wrap;
}

.h-card-actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  padding-top: 0.75rem;
}

.h-action-btn {
  background: none;
  border: none;
  font-size: 0.8rem;
  font-weight: bold;
  cursor: pointer;
  transition: color 0.2s ease;
}

.load-btn {
  color: var(--primary-color);
}

.load-btn:hover {
  color: var(--primary-hover);
}

.delete-btn {
  color: var(--accent-color);
}

.delete-btn:hover {
  color: #ef4444;
}

.nature-pill {
  font-size: 0.8rem;
  color: var(--text-secondary);
  background: rgba(255, 255, 255, 0.05);
  padding: 0.15rem 0.4rem;
  border-radius: 4px;
  border: 1px solid rgba(255, 255, 255, 0.05);
}
</style>
