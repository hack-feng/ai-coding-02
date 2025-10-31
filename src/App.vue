<script setup>
import { ref, reactive, computed } from 'vue'
import draggable from 'vuedraggable'
import { format } from 'date-fns'
import { zhCN } from 'date-fns/locale'

// 看板列和任务数据
const columns = ref([
  { 
    id: 'todo', 
    title: '待处理', 
    tasks: [
      {
        id: 1,
        title: '完成Vue项目开发',
        description: '实现任务进度看板功能，包括拖拽排序、任务筛选和搜索',
        priority: 'high',
        dueDate: new Date('2025-11-15'),
        createdAt: new Date('2025-11-01')
      },
      {
        id: 2,
        title: '学习TypeScript',
        description: '深入学习TypeScript的高级特性，包括泛型、类型推断等',
        priority: 'medium',
        dueDate: new Date('2025-11-30'),
        createdAt: new Date('2025-11-05')
      }
    ]
  },
  { 
    id: 'inProgress', 
    title: '进行中', 
    tasks: [
      {
        id: 3,
        title: '设计数据库结构',
        description: '设计任务管理系统的数据库结构，包括任务表、用户表等',
        priority: 'high',
        dueDate: new Date('2025-11-20'),
        createdAt: new Date('2025-11-08')
      }
    ]
  },
  { 
    id: 'done', 
    title: '已完成', 
    tasks: [
      {
        id: 4,
        title: '完成需求分析',
        description: '分析任务管理系统的需求，包括功能需求和非功能需求',
        priority: 'low',
        dueDate: new Date('2025-11-10'),
        createdAt: new Date('2025-10-25')
      }
    ]
  }
])

// 搜索和筛选
const searchQuery = ref('')
const priorityFilter = ref('all')
const dueDateFilter = ref('all')

// 计算过滤后的任务
const filteredColumns = computed(() => {
  // 确保columns数组存在且是可迭代的
  if (!Array.isArray(columns.value)) return [];
  
  // 复制columns数组以避免直接修改原始数据
  const filtered = [...columns.value];
  
  // 过滤每个列的任务
  filtered.forEach(column => {
    // 确保任务列表是一个数组
    column.tasks = Array.isArray(column.tasks) ? column.tasks : [];
    
    column.tasks = column.tasks.filter(task => {
      // 搜索过滤
      const matchesSearch = !searchQuery.value || 
        (typeof task.title === 'string' && task.title.toLowerCase().includes(searchQuery.value.toLowerCase())) || 
        (typeof task.description === 'string' && task.description.toLowerCase().includes(searchQuery.value.toLowerCase()));
      
      // 优先级过滤
      const matchesPriority = priorityFilter.value === 'all' || (typeof task.priority === 'string' && task.priority === priorityFilter.value);
      
      // 截止日期过滤
      let matchesDueDate = true;
      if (dueDateFilter.value === 'today') {
        const today = new Date();
        matchesDueDate = task.dueDate instanceof Date && task.dueDate.toDateString() === today.toDateString();
      } else if (dueDateFilter.value === 'week') {
        const today = new Date();
        const weekLater = new Date(today.setDate(today.getDate() + 7));
        matchesDueDate = task.dueDate instanceof Date && task.dueDate <= weekLater;
      } else if (dueDateFilter.value === 'overdue') {
        const today = new Date();
        matchesDueDate = task.dueDate instanceof Date && task.dueDate < today;
      }
      
      return matchesSearch && matchesPriority && matchesDueDate;
    });
  });
  
  return filtered;
});

// 添加新任务
const newTask = reactive({
  title: '',
  description: '',
  priority: 'medium',
  dueDate: ''
})

const addTask = () => {
  if (!newTask.title.trim()) return;
  
  const task = {
    id: Date.now(),
    title: newTask.title,
    description: newTask.description,
    priority: newTask.priority,
    dueDate: newTask.dueDate ? new Date(newTask.dueDate) : new Date(),
    createdAt: new Date()
  };
  
  // 找到待处理列并添加新任务
  const todoColumn = columns.value.find(column => column.id === 'todo');
  if (todoColumn) {
    todoColumn.tasks = todoColumn.tasks || [];
    todoColumn.tasks.push(task);
  }
  
  // 重置表单
  newTask.title = '';
  newTask.description = '';
  newTask.priority = 'medium';
  newTask.dueDate = '';
}

// 删除任务
const deleteTask = (columnId, taskId) => {
  const column = columns.value.find(col => col.id === columnId);
  if (column && Array.isArray(column.tasks)) {
    const index = column.tasks.findIndex(task => task.id === taskId);
    if (index !== -1) {
      column.tasks.splice(index, 1);
    }
  }
}

// 拖拽结束事件
const onDragEnd = (evt) => {
  if (evt.to && evt.from && evt.to !== evt.from) {
    // 拖拽完成后更新任务状态
    console.log(`任务 ${evt.item.dataset.id} 从 ${evt.from.dataset.column} 移动到 ${evt.to.dataset.column}`);
  }
}

// 格式化日期
const formatDate = (date) => {
  return format(date, 'yyyy-MM-dd', { locale: zhCN });
}

// 检查是否过期
const isOverdue = (date) => {
  return date < new Date();
}
</script>

<template>
  <div id="app">
    <h1>任务进度看板</h1>
    
    <!-- 搜索和筛选区域 -->
    <div class="filter-bar">
      <div class="search-container">
        <input
          type="text"
          v-model="searchQuery"
          placeholder="搜索任务..."
          class="search-input"
        />
      </div>
      
      <div class="filter-container">
        <select v-model="priorityFilter" class="filter-select">
          <option value="all">所有优先级</option>
          <option value="high">高优先级</option>
          <option value="medium">中优先级</option>
          <option value="low">低优先级</option>
        </select>
        
        <select v-model="dueDateFilter" class="filter-select">
          <option value="all">所有截止日期</option>
          <option value="today">今天</option>
          <option value="week">本周内</option>
          <option value="overdue">已过期</option>
        </select>
      </div>
    </div>
    
    <!-- 看板区域 -->
    <div class="kanban-container">
      <template v-for="column in filteredColumns" :key="column.id">
        <draggable
          v-model="column.tasks"
          :group="'tasks'"
          :sort="true"
          @end="onDragEnd"
          :data-column="column.id"
          class="kanban-column"
        >
          <template #header>
            <div class="column-header">
              <h2>{{ column.title }}</h2>
              <span class="task-count">{{ column.tasks?.length || 0 }}</span>
            </div>
          </template>
          
          <div class="task-card" 
               v-for="task in column.tasks" 
               :key="task.id"
               :data-id="task.id"
          >
            <div class="task-header">
              <h3 class="task-title">{{ task.title }}</h3>
              <button 
                class="delete-btn"
                @click="deleteTask(column.id, task.id)"
              >
                ×
              </button>
            </div>
            
            <p class="task-description">{{ task.description }}</p>
            
            <div class="task-footer">
              <span 
                class="priority-tag"
                :class="`priority-${task.priority}`"
              >
                {{ task.priority === 'high' ? '高' : task.priority === 'medium' ? '中' : '低' }}优先级
              </span>
              
              <span 
                class="due-date"
                :class="{ 'overdue': isOverdue(task.dueDate) }"
              >
                截止日期: {{ formatDate(task.dueDate) }}
              </span>
            </div>
          </div>
        </draggable>
      </template>
    </div>
    
    <!-- 添加新任务表单 -->
    <div class="add-task-form">
      <h2>添加新任务</h2>
      <form @submit.prevent="addTask">
        <div class="form-row">
          <div class="form-group">
            <label for="task-title">任务标题</label>
            <input
              type="text"
              id="task-title"
              v-model="newTask.title"
              placeholder="输入任务标题"
              required
              class="form-input"
            />
          </div>
          
          <div class="form-group">
            <label for="task-priority">优先级</label>
            <select
              id="task-priority"
              v-model="newTask.priority"
              class="form-select"
            >
              <option value="high">高优先级</option>
              <option value="medium">中优先级</option>
              <option value="low">低优先级</option>
            </select>
          </div>
          
          <div class="form-group">
            <label for="task-due-date">截止日期</label>
            <input
              type="date"
              id="task-due-date"
              v-model="newTask.dueDate"
              class="form-input"
            />
          </div>
        </div>
        
        <div class="form-group">
          <label for="task-description">任务描述</label>
          <textarea
            id="task-description"
            v-model="newTask.description"
            placeholder="输入任务描述"
            rows="3"
            class="form-textarea"
          ></textarea>
        </div>
        
        <button type="submit" class="add-task-btn">添加任务</button>
      </form>
    </div>
  </div>
</template>

<style scoped>
/* 全局样式重置和基础设置 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: system-ui, Avenir, Helvetica, Arial, sans-serif;
  line-height: 1.6;
  color: #333;
  background-color: #f5f5f5;
  padding: 20px;
}

#app {
  max-width: 1600px;
  margin: 0 auto;
  padding: 2rem;
}

/* 标题样式 */
h1 {
  font-size: 2.5rem;
  margin-bottom: 2rem;
  text-align: center;
  color: #2c3e50;
}

/* 搜索和筛选区域 */
.filter-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  padding: 1rem;
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.search-container {
  flex: 1;
  margin-right: 1rem;
}

.search-input {
  width: 100%;
  padding: 0.75rem 1rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
}

.search-input:focus {
  outline: none;
  border-color: #3498db;
}

.filter-container {
  display: flex;
  gap: 1rem;
}

.filter-select {
  padding: 0.75rem 1rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  background-color: #fff;
  cursor: pointer;
  transition: border-color 0.3s ease;
}

.filter-select:focus {
  outline: none;
  border-color: #3498db;
}

/* 看板区域 */
.kanban-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
  margin-bottom: 2rem;
}

.kanban-column {
  background-color: #f0f0f0;
  border-radius: 8px;
  padding: 1rem;
  min-height: 600px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.column-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 0.5rem;
  border-bottom: 2px solid #ddd;
}

.column-header h2 {
  font-size: 1.5rem;
  color: #2c3e50;
}

.task-count {
  background-color: #3498db;
  color: #fff;
  padding: 0.25rem 0.75rem;
  border-radius: 12px;
  font-size: 0.875rem;
  font-weight: 500;
}

/* 任务卡片 */
.task-card {
  background-color: #fff;
  border-radius: 8px;
  padding: 1rem;
  margin-bottom: 1rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  cursor: move;
}

.task-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 3px 6px rgba(0, 0, 0, 0.15);
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 0.5rem;
}

.task-title {
  font-size: 1.125rem;
  font-weight: 600;
  color: #2c3e50;
  margin-right: 1rem;
}

.delete-btn {
  background-color: #e74c3c;
  color: #fff;
  border: none;
  border-radius: 50%;
  width: 24px;
  height: 24px;
  font-size: 1rem;
  line-height: 1;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.delete-btn:hover {
  background-color: #c0392b;
}

.task-description {
  font-size: 0.875rem;
  color: #666;
  margin-bottom: 1rem;
  line-height: 1.5;
}

.task-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.875rem;
}

/* 优先级标签 */
.priority-tag {
  padding: 0.25rem 0.75rem;
  border-radius: 4px;
  font-weight: 500;
  color: #fff;
}

.priority-high {
  background-color: #e74c3c;
}

.priority-medium {
  background-color: #f39c12;
}

.priority-low {
  background-color: #27ae60;
}

/* 截止日期 */
.due-date {
  color: #666;
}

.due-date.overdue {
  color: #e74c3c;
  font-weight: 500;
}

/* 添加任务表单 */
.add-task-form {
  background-color: #fff;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.add-task-form h2 {
  font-size: 1.5rem;
  margin-bottom: 1.5rem;
  color: #2c3e50;
}

.form-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
  margin-bottom: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group label {
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #2c3e50;
}

.form-input, .form-select, .form-textarea {
  padding: 0.75rem 1rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
}

.form-input:focus, .form-select:focus, .form-textarea:focus {
  outline: none;
  border-color: #3498db;
}

.form-textarea {
  resize: vertical;
  min-height: 80px;
}

.add-task-btn {
  background-color: #3498db;
  color: #fff;
  border: none;
  border-radius: 4px;
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.add-task-btn:hover {
  background-color: #2980b9;
}

/* 响应式设计 */
@media (max-width: 768px) {
  #app {
    padding: 1rem;
  }
  
  .filter-bar {
    flex-direction: column;
    align-items: stretch;
  }
  
  .search-container {
    margin-right: 0;
    margin-bottom: 1rem;
  }
  
  .filter-container {
    justify-content: space-between;
  }
  
  .kanban-container {
    grid-template-columns: 1fr;
    gap: 1rem;
  }
  
  .form-row {
    grid-template-columns: 1fr;
  }
}
</style>
