<template>
  <div class="container">
    <h1>大模型 API 测试平台</h1>
    
    <!-- 配置表单 -->
    <div class="form-section">
      <h2>配置参数</h2>
      <div class="form-group">
        <label>厂商名称</label>
        <input 
          v-model="config.vendor" 
          type="text" 
          placeholder="例如：OpenAI, 阿里通义，百度文心一言"
        />
      </div>
      
      <div class="form-group">
        <label>Base URL</label>
        <input 
          v-model="config.baseUrl" 
          type="text" 
          placeholder="例如：https://api.openai.com/v1"
        />
      </div>
      
      <div class="form-group">
        <label>API Key</label>
        <input 
          v-model="config.apiKey" 
          type="password" 
          placeholder="输入您的 API Key"
        />
      </div>
      
      <div class="form-group">
        <label>模型 ID</label>
        <input 
          v-model="config.modelId" 
          type="text" 
          placeholder="例如：gpt-3.5-turbo, qwen-turbo"
        />
      </div>
      
      <div class="form-group">
        <label>测试提示词</label>
        <textarea 
          v-model="config.prompt" 
          rows="3"
          placeholder="输入测试用的提示词"
        ></textarea>
      </div>
      
      <button 
        @click="testModel" 
        :disabled="testing"
        class="test-btn"
      >
        {{ testing ? '测试中...' : '测试模型' }}
      </button>
    </div>
    
    <!-- 测试结果 -->
    <div v-if="result" class="result-section">
      <h2>测试结果</h2>
      <div :class="['status', result.success ? 'success' : 'error']">
        {{ result.success ? '✓ 模型可用' : '✗ 测试失败' }}
      </div>
      
      <div v-if="result.response" class="response-box">
        <h3>响应内容:</h3>
        <pre>{{ result.response }}</pre>
      </div>
      
      <div v-if="result.error" class="error-box">
        <h3>错误信息:</h3>
        <pre>{{ result.error }}</pre>
      </div>
      
      <div v-if="result.stats" class="stats-box">
        <h3>统计信息:</h3>
        <p>响应时间：{{ result.stats.responseTime }}ms</p>
        <p>Token 使用：{{ result.stats.usage }}</p>
      </div>
    </div>
    
    <!-- 历史记录 -->
    <div v-if="history.length > 0" class="history-section">
      <h2>测试历史</h2>
      <div class="history-list">
        <div 
          v-for="(item, index) in history" 
          :key="index"
          :class="['history-item', item.success ? 'success' : 'error']"
          @click="loadConfig(item)"
        >
          <span class="vendor">{{ item.vendor }}</span>
          <span class="model">{{ item.modelId }}</span>
          <span class="time">{{ item.time }}</span>
          <span class="status-icon">{{ item.success ? '✓' : '✗' }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, reactive } from 'vue'
import axios from 'axios'

export default {
  name: 'App',
  setup() {
    const config = reactive({
      vendor: '',
      baseUrl: '',
      apiKey: '',
      modelId: '',
      prompt: '你好，请简单介绍一下你自己。'
    })
    
    const testing = ref(false)
    const result = ref(null)
    const history = ref([])
    
    const testModel = async () => {
      // 验证必填字段
      if (!config.vendor || !config.baseUrl || !config.apiKey || !config.modelId) {
        alert('请填写所有必填字段')
        return
      }
      
      testing.value = true
      result.value = null
      
      const startTime = Date.now()
      
      try {
        const response = await axios.post(
          `${config.baseUrl}/chat/completions`,
          {
            model: config.modelId,
            messages: [
              {
                role: "user",
                content: config.prompt
              }
            ],
            temperature: 0.7,
            max_tokens: 500
          },
          {
            headers: {
              'Content-Type': 'application/json',
              'Authorization': `Bearer ${config.apiKey}`
            },
            timeout: 30000
          }
        )
        
        const endTime = Date.now()
        const responseTime = endTime - startTime
        
        const responseData = response.data
        const content = responseData.choices?.[0]?.message?.content || '无响应内容'
        const usage = responseData.usage 
          ? `输入：${responseData.usage.prompt_tokens}, 输出：${responseData.usage.completion_tokens}, 总计：${responseData.usage.total_tokens}`
          : '无 Token 统计'
        
        result.value = {
          success: true,
          response: content,
          stats: {
            responseTime,
            usage
          }
        }
        
        // 添加到历史记录
        addToHistory(true, content)
        
      } catch (error) {
        const endTime = Date.now()
        const responseTime = endTime - startTime
        
        result.value = {
          success: false,
          error: error.response?.data 
            ? JSON.stringify(error.response.data, null, 2)
            : error.message || '请求失败',
          stats: {
            responseTime,
            usage: '失败'
          }
        }
        
        // 添加到历史记录
        addToHistory(false, error.message || '请求失败')
      } finally {
        testing.value = false
      }
    }
    
    const addToHistory = (success, message) => {
      const now = new Date()
      const timeStr = now.toLocaleString('zh-CN', {
        year: 'numeric',
        month: '2-digit',
        day: '2-digit',
        hour: '2-digit',
        minute: '2-digit',
        second: '2-digit'
      })
      
      history.value.unshift({
        vendor: config.vendor,
        modelId: config.modelId,
        time: timeStr,
        success,
        message
      })
      
      // 只保留最近 10 条记录
      if (history.value.length > 10) {
        history.value = history.value.slice(0, 10)
      }
    }
    
    const loadConfig = (item) => {
      config.vendor = item.vendor
      config.modelId = item.modelId
      // 不自动填充 apiKey 和 baseUrl，需要用户手动输入
    }
    
    return {
      config,
      testing,
      result,
      history,
      testModel,
      loadConfig
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  padding: 20px;
}

.container {
  max-width: 900px;
  margin: 0 auto;
  background: white;
  border-radius: 12px;
  padding: 30px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
  font-size: 28px;
}

h2 {
  color: #555;
  margin-bottom: 20px;
  font-size: 20px;
  border-bottom: 2px solid #667eea;
  padding-bottom: 10px;
}

.form-section {
  margin-bottom: 30px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  color: #555;
  font-weight: 500;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 12px;
  border: 2px solid #e0e0e0;
  border-radius: 6px;
  font-size: 14px;
  transition: border-color 0.3s;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #667eea;
}

.test-btn {
  width: 100%;
  padding: 14px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.test-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
}

.test-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.result-section {
  margin-top: 30px;
  padding: 20px;
  background: #f8f9fa;
  border-radius: 8px;
}

.status {
  padding: 15px;
  border-radius: 6px;
  font-weight: 600;
  font-size: 16px;
  text-align: center;
  margin-bottom: 20px;
}

.status.success {
  background: #d4edda;
  color: #155724;
}

.status.error {
  background: #f8d7da;
  color: #721c24;
}

.response-box,
.error-box,
.stats-box {
  margin-top: 15px;
}

.response-box h3,
.error-box h3,
.stats-box h3 {
  color: #555;
  margin-bottom: 10px;
  font-size: 16px;
}

.response-box pre {
  background: white;
  padding: 15px;
  border-radius: 6px;
  overflow-x: auto;
  white-space: pre-wrap;
  word-wrap: break-word;
  max-height: 400px;
  overflow-y: auto;
  border: 1px solid #e0e0e0;
}

.error-box pre {
  background: #fff3f3;
  color: #c00;
  border: 1px solid #ffcdd2;
}

.stats-box p {
  margin: 8px 0;
  color: #666;
  padding: 8px;
  background: white;
  border-radius: 4px;
}

.history-section {
  margin-top: 30px;
}

.history-list {
  max-height: 300px;
  overflow-y: auto;
}

.history-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 15px;
  margin-bottom: 8px;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.2s;
  border: 1px solid #e0e0e0;
}

.history-item:hover {
  background: #f5f5f5;
}

.history-item.success {
  background: #f1f8e9;
  border-color: #c5e1a5;
}

.history-item.error {
  background: #ffebee;
  border-color: #ef9a9a;
}

.vendor {
  font-weight: 600;
  color: #333;
  flex: 1;
}

.model {
  color: #666;
  flex: 1;
}

.time {
  color: #999;
  font-size: 12px;
  flex: 1;
}

.status-icon {
  font-weight: bold;
  font-size: 18px;
}

.history-item.success .status-icon {
  color: #4caf50;
}

.history-item.error .status-icon {
  color: #f44336;
}

@media (max-width: 768px) {
  .container {
    padding: 20px;
  }
  
  h1 {
    font-size: 24px;
  }
  
  .history-item {
    flex-wrap: wrap;
    gap: 8px;
  }
  
  .vendor,
  .model,
  .time {
    flex: 100%;
  }
}
</style>
