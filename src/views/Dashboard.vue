<template>
  <div class="dashboard-container">
    <!-- 侧边栏 -->
    <div class="sidebar">
      <h2><i class="fa fa-bar-chart"></i>源境后端管理系统</h2>
      <ul>
        <li :class="{ active: currentPage === 'dashboard' }" @click="goTo('dashboard')">
          <i class="fa fa-home"></i> 数据概览
        </li>
        <li :class="{ active: currentPage === 'sale' }" @click="goTo('sale')">
          <i class="fa fa-line-chart"></i> 销售明细
        </li>
        <li :class="{ active: currentPage === 'develop' }" @click="goTo('develop')">
          <i class="fa fa-building"></i> 开发明细
        </li>
        <li
          v-if="isManager"
          :class="{ active: currentPage === 'ledger' }"
          @click="goTo('ledger')"
        >
          <i class="fa fa-users"></i>台账登记
        </li>
        <li :class="{ active: currentPage === 'task' }" @click="goTo('task')">
          <i class="fa fa-tasks"></i>待办任务
        </li>
        <li @click="goTo('agreement')">
          <i class="fa fa-file-text-o"></i> 协议管理
        </li>
        <li @click="goTo('setting')">
          <i class="fa fa-cog"></i> 系统设置
        </li>
      </ul>
    </div>

    <!-- 主内容 -->
    <div class="main-content">
      <!-- 数据概览 -->
      <div v-if="currentPage === 'dashboard'">
        <div class="top-bar">
          <h1>数据概览</h1>
          <div class="user-info">
            <i class="fa fa-bell-o"></i>
            <span>{{ username }}</span>
            <span class="role-badge" :class="userRole">{{ userRole === 'manager' ? '管理员' : '普通用户' }}</span>
            <span class="logout-btn" @click="logout">退出登录</span>
          </div>
        </div>

        <!-- 统计卡片 -->
        <div class="stat-cards" :style="{ gridTemplateColumns: `repeat(${stats.length}, 1fr)` }">
          <div class="card" v-for="(item, idx) in stats" :key="idx">
            <div class="card-icon" :class="item.color">
              <i :class="item.icon"></i>
            </div>
            <div class="card-info">
              <p>{{ item.label }}</p>
              <h3
                  :class="{link: item.label === '发货数量'}"
                  @click="item.label === '发货数量' && goToSaleWithSetUnit()"
              >
                {{ item.value }}
              </h3>
            </div>
            <div class="card-tooltip" v-if="item.tip">
              {{ item.tip }}
            </div>
          </div>
        </div>

        <!-- 图表：带统一线上/线下开关 -->
        <div class="charts-wrapper">
          <!-- 只有招商销售部(offline)显示图表，其他提示开发中 -->
          <div v-if="['all','firstArea','secondArea','thirdArea','fourArea'].includes(dataSourceType)">
            <div class="charts">
              <!-- 1. 进销存数量排行榜（始终显示） -->
              <div class="chart-box">
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
                  <h3>进销存数量排行榜</h3>
                  <!-- 右上角导出按钮 -->
                  <button class="btn-export-chart" @click="exportStockChartData">导出Excel</button>
                </div>
                <div class="chart-container">
                  <canvas ref="kcBarChart"></canvas>
                </div>
              </div>

              <!-- 2. 终端铺货排行榜（始终显示） -->
              <div class="chart-box">
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
                  <h3>终端铺货排行榜</h3>
                  <div style="display: flex; gap: 10px; align-items: center;">
                    <div class="chart-switch">
                      <button class="switch-btn" :class="{ active: terminalType === 'box' }" @click="switchTerminal('box')">
                        盒数
                      </button>
                      <button class="switch-btn" :class="{ active: terminalType === 'store' }" @click="switchTerminal('store')">
                        家数
                      </button>
                    </div>
                    <select v-model="terminalDateType" @change="renderTerminalChart" style="padding: 4px 8px; border-radius: 4px; border: 1px solid #ddd;">
                      <option value="all">全部</option>
                      <option value="month">本月</option>
                      <option value="month_inc">本月新增</option>
                      <option value="week">本周</option>
                      <option value="week_inc">本周新增</option>
                    </select>
                    <!-- 最右侧导出按钮 -->
                    <button class="btn-export-chart" @click="exportTerminalChartData">导出Excel</button>
                  </div>
                </div>
                <div class="chart-container">
                  <canvas ref="zdBarChart"></canvas>
                </div>
              </div>

              <!-- 3. 商业窜货排行榜（仅线下显示） -->
              <!--
              <div class="chart-box">
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
                  <h3>商业窜货排行榜</h3>
                  <select v-model="crossDateType" @change="renderCrossChart" style="padding: 4px 8px; border-radius: 4px; border: 1px solid #ddd;">
                    <option value="all">全部</option>
                    <option value="month">本月</option>
                    <option value="week">本周</option>
                  </select>
                </div>
                <div class="chart-container">
                  <canvas ref="chBarChart"></canvas>
                </div>
              </div>
               -->

              <!-- 4. 连锁开发排行榜（仅线下显示） -->
              <!--
              <div class="chart-box">
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:15px;">
                  <h3>连锁开发排行榜</h3>
                  <select v-model="chainDateType" @change="renderChainChart" style="padding: 4px 8px; border-radius: 4px; border: 1px solid #ddd;">
                    <option value="all">全部</option>
                    <option value="month">本月</option>
                    <option value="week">本周</option>
                  </select>
                </div>
                <div class="chart-container">
                  <canvas ref="lsBarChart"></canvas>
                </div>
              </div>
              -->
            </div>
          </div>

          <!-- B2B / KA 显示开发中 -->
          <div v-else class="dev-placeholder">
            <i class="fa fa-wrench fa-spin"></i>
            <h3>该模块正在开发中，敬请期待</h3>
          </div>
        </div>

        <!-- 任务列表 -->
        <!--
        <div class="task-box">
          <h3>待办任务</h3>
          <div class="task-item" v-for="(task, idx) in tasks" :key="idx" @click="goTo('task')" style="cursor: pointer">
            <div class="task-main">
              <span class="task-title">{{ task.title }}</span>
              <div class="task-info">
                <span>责任人：{{ task.responsiblePerson || '未指定' }}</span>
                <span>完成时间：{{ task.completeTime || '无' }}</span>
              </div>
            </div>
            <span class="task-status" :class="`status-${task.status}`">
              {{ task.statusText }}
            </span>
          </div>
        </div>
        -->
      </div>

      <!-- 销售明细 -->
      <div v-if="currentPage === 'sale'">
        <div class="top-bar">
          <h1>销售明细</h1>
          <div class="user-info">
            <i class="fa fa-bell-o"></i>
            <span>{{ username }}</span>
            <span class="role-badge" :class="userRole">{{ userRole === 'manager' ? '管理员' : '普通用户' }}</span>
            <span class="logout-btn" @click="logout">退出登录</span>
          </div>
        </div>

        <div class="search-group">
          <div class="search-item">
            <label>日期范围：</label>
            <input type="date" v-model="queryParams.startDate" />
            <span> ~ </span>
            <input type="date" v-model="queryParams.endDate" />
          </div>
          <div class="search-item">
            <label>客户名称：</label>
            <input type="text" v-model="queryParams.customer" placeholder="请输入客户名称" />
          </div>
          <div class="search-item">
            <label>批次：</label>
            <input type="text" v-model="queryParams.batchNo" placeholder="请输入批次" />
          </div>
          <div class="search-item">
            <label>发货单位：</label>
            <input type="text" v-model="queryParams.sendUnit" placeholder="请输入发货单位" />
          </div>
          <div class="search-item">
            <label>收货单位：</label>
            <input type="text" v-model="queryParams.receiveUnit" placeholder="请输入收货单位" />
          </div>
          <div class="search-item">
            <label>发货省份：</label>
            <input type="text" v-model="queryParams.sendProvince" placeholder="请输入发货省份" />
          </div>
          <div class="search-item">
            <label>收货省份：</label>
            <input type="text" v-model="queryParams.receiveProvince" placeholder="请输入收货省份" />
          </div>
          <div class="search-item">
            <label>类型：</label>
            <select v-model="queryParams.type">
              <option value="">全部</option>
              <option value="采购入库">采购入库</option>
              <option value="销售出库">销售出库</option>
              <option value="窜货出库">窜货出库</option>
              <option value="终端铺货">终端铺货</option>
              <option value="终端出库">终端出库</option>
            </select>
          </div>
          <!-- 数据来源 -->
          <div class="search-item">
            <label>数据来源：</label>
            <select v-model="queryParams.dataSource">
              <option value="">全部</option>
            </select>
          </div>
          <div class="search-btn-group">
            <button class="search-btn" @click="searchData">搜索</button>
            <button class="reset-btn" @click="resetQuery">重置</button>
          </div>
        </div>

        <div class="table-toolbar" style="justify-content: flex-start; margin-bottom: 15px;">
          <button class="btn-export" @click="exportSale">导出 Excel</button>
        </div>

        <div class="table-box">
          <table class="detail-table">
            <thead>
              <tr>
                <th>单据</th>
                <th>单据类型</th>
                <th>单据时间</th>
                <th>发货方名称</th>
                <th>发货方类型</th>
                <th>发货方类型1</th>
                <th>发货省份</th>
                <th>发货城市</th>
                <th>收货方名称</th>
                <th>收货方类型</th>
                <th>收货方类型1</th>
                <th>收货省份</th>
                <th>收货城市</th>
                <th>药品通用名</th>
                <th>规格</th>
                <th>剂型</th>
                <th>生产企业</th>
                <th>批次</th>
                <th>生产日期</th>
                <th>有效期</th>
                <th>数量</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(item, index) in tableList" :key="index">
                <td :title="item.no">{{ item.no }}</td>
                <td :title="item.noType">{{ item.noType }}</td>
                <td :title="item.noTime">{{ item.noTime }}</td>
                <td :title="item.sender">{{ item.sender }}</td>
                <td :title="item.senderType">{{ item.senderType }}</td>
                <td :title="item.senderType">{{ item.senderType1 }}</td>
                <td :title="item.senderProvince">{{ item.senderProvince }}</td>
                <td :title="item.senderCity">{{ item.senderCity }}</td>
                <td :title="item.receiver">{{ item.receiver }}</td>
                <td :title="item.receiverType">{{ item.receiverType }}</td>
                <td :title="item.receiverType">{{ item.receiverType1 }}</td>
                <td :title="item.receiverProvince">{{ item.receiverProvince }}</td>
                <td :title="item.receiverCity">{{ item.receiverCity }}</td>
                <td :title="item.productName">{{ item.productName }}</td>
                <td :title="item.specs">{{ item.specs }}</td>
                <td :title="item.formulation">{{ item.formulation }}</td>
                <td :title="item.producer">{{ item.producer }}</td>
                <td :title="item.batchNum">{{ item.batchNum }}</td>
                <td :title="item.productionDate">{{ item.productionDate }}</td>
                <td :title="item.expiryDate">{{ item.expiryDate }}</td>
                <td :title="item.num">{{ item.num }}</td>
              </tr>
            </tbody>
          </table>
          <div class="empty" v-if="tableList.length === 0">暂无数据</div>

          <div class="pagination">
            <span class="total">共 {{ total }} 条</span>
            <button @click="goToPage(1)" :disabled="pageNum === 1">首页</button>
            <button @click="goToPage(pageNum - 1)" :disabled="pageNum === 1">上一页</button>
            <span class="page-info">{{ pageNum }} / {{ totalPages }}</span>
            <button @click="goToPage(pageNum + 1)" :disabled="pageNum === totalPages">下一页</button>
            <button @click="goToPage(totalPages)" :disabled="pageNum === totalPages">末页</button>
            <select v-model="pageSize" @change="searchData">
              <option :value="10">10条/页</option>
              <option :value="20">20条/页</option>
              <option :value="50">50条/页</option>
            </select>
          </div>
        </div>
      </div>

      <!-- 开发明细 -->
      <div v-if="currentPage === 'develop'">
        <div class="top-bar">
          <h1>开发明细</h1>
          <div class="user-info">
            <i class="fa fa-bell-o"></i>
            <span>{{ username }}</span>
            <span class="role-badge" :class="userRole">{{ userRole === 'manager' ? '管理员' : '普通用户' }}</span>
            <span class="logout-btn" @click="logout">退出登录</span>
          </div>
        </div>

        <div class="search-group">
          <div class="search-item">
            <label>开发日期：</label>
            <input type="date" v-model="devParams.startDate" />
            <span> ~ </span>
            <input type="date" v-model="devParams.endDate" />
          </div>
          <div class="search-item">
            <label>客户名称：</label>
            <input type="text" v-model="devParams.customer" placeholder="请输入客户名称" />
          </div>
          <div class="search-item">
            <label>省份：</label>
            <input type="text" v-model="devParams.province" placeholder="请输入省份" />
          </div>
          <div class="search-item">
            <label>城市：</label>
            <input type="text" v-model="devParams.city" placeholder="请输入城市" />
          </div>
          <div class="search-item">
            <label>开发状态：</label>
            <select v-model="devParams.status">
              <option value="">全部</option>
              <option value="已开发">已开发</option>
              <option value="待开发">待开发</option>
              <option value="开发中">开发中</option>
            </select>
          </div>
          <!-- 数据来源 -->
          <div class="search-item">
            <label>数据来源：</label>
            <select v-model="devParams.dataSource">
              <option value="">全部</option>
            </select>
          </div>
          <div class="search-btn-group">
            <button class="search-btn" @click="searchDevData">搜索</button>
            <button class="reset-btn" @click="resetDevQuery">重置</button>
          </div>
        </div>

        <div class="table-toolbar" style="justify-content: flex-start; margin-bottom: 15px;">
          <button class="btn-export" @click="exportDevelop">导出 Excel</button>
        </div>

        <div class="table-box">
          <table class="detail-table">
            <thead>
              <tr>
                <th>序号</th>
                <th >客户名称</th>
                <th>省份</th>
                <th>城市</th>
                <th>开发状态</th>
                <th>开发日期</th>
                <th class="sortable-header" @click="sortBy('purchaseNum')">
                  连锁进货数量
                  <span class="sort-icons">
                    <i class="arrow up" :class="{ active: sortField === 'purchaseNum' && sortOrder === 'asc' }"></i>
                    <i class="arrow down" :class="{ active: sortField === 'purchaseNum' && sortOrder === 'desc' }"></i>
                  </span>
                </th>
                <th class="sortable-header" @click="sortBy('storeNum')">
                  铺货门店数量
                  <span class="sort-icons">
                    <i class="arrow up" :class="{ active: sortField === 'storeNum' && sortOrder === 'asc' }"></i>
                    <i class="arrow down" :class="{ active: sortField === 'storeNum' && sortOrder === 'desc' }"></i>
                  </span>
                </th>
                <th>库存数量</th>
                <th>备注</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(item, index) in devTableList" :key="index">
                <td>{{ index + 1 }}</td>
                <td :title="item.customerName">{{ item.customerName }}</td>
                <td>{{ item.province }}</td>
                <td>{{ item.city }}</td>
                <td>{{ item.developStatus }}</td>
                <td>{{ item.developDate }}</td>
                <td>{{ item.purchaseNum }}</td>
                <td
                  style="color: #42a5f5; cursor: pointer; text-decoration: underline"
                  @click="openStoreModal(item)"
                >
                  {{ item.storeNum }}
                </td>
                <td>{{ item.remark }}</td>
              </tr>
            </tbody>
          </table>
          <div class="empty" v-if="devTableList.length === 0">暂无开发数据</div>

          <div class="pagination">
            <span class="total">共 {{ devTotal }} 条</span>
            <button @click="goToDevPage(1)" :disabled="devPageNum === 1">首页</button>
            <button @click="goToDevPage(devPageNum - 1)" :disabled="devPageNum === 1">上一页</button>
            <span class="page-info">{{ devPageNum }} / {{ devTotalPages }}</span>
            <button @click="goToDevPage(devPageNum + 1)" :disabled="devPageNum === devTotalPages">下一页</button>
            <button @click="goToDevPage(devTotalPages)" :disabled="devPageNum === devTotalPages">末页</button>
            <select v-model="devPageSize" @change="searchDevData">
              <option :value="10">10条/页</option>
              <option :value="20">20条/页</option>
              <option :value="50">50条/页</option>
            </select>
          </div>
        </div>
      </div>

      <!-- 待办任务 -->
      <div v-if="currentPage === 'task'">
        <div class="top-bar">
          <h1>待办任务</h1>
          <div class="user-info">
            <i class="fa fa-bell-o"></i>
            <span>{{ username }}</span>
            <span class="role-badge" :class="userRole">{{ userRole === 'manager' ? '管理员' : '普通用户' }}</span>
            <span class="logout-btn" @click="logout">退出登录</span>
          </div>
        </div>

        <div class="search-group">
          <div class="search-item">
            <label>任务标题：</label>
            <input type="text" v-model="taskParams.title" placeholder="请输入任务标题" />
          </div>
          <div class="search-item">
            <label>责任人：</label>
            <input type="text" v-model="taskParams.responsiblePerson" placeholder="请输入责任人" />
          </div>
          <div class="search-item">
            <label>任务状态：</label>
            <select v-model="taskParams.status">
              <option value="">全部</option>
              <option value="wait">待处理</option>
              <option value="doing">进行中</option>
              <option value="done">已完成</option>
            </select>
          </div>
          <div class="search-btn-group">
            <button class="search-btn" @click="searchTaskData">搜索</button>
            <button class="reset-btn" @click="resetTaskQuery">重置</button>
          </div>
        </div>

        <div class="table-toolbar" style="justify-content: flex-start; margin-bottom: 15px;">
          <button class="btn-add" @click="openTaskAdd" v-if="isManager">+ 新增任务</button>
          <button class="btn-export" @click="exportTask">导出 Excel</button>
        </div>

        <div class="table-box">
          <table class="detail-table">
            <thead>
              <tr>
                <th>序号</th>
                <th>任务标题</th>
                <th>任务状态</th>
                <th>责任人</th>
                <th>计划完成时间</th>
                <th>备注</th>
                <th v-if="isManager">操作</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(item, index) in taskList" :key="index">
                <td>{{ (taskPageNum - 1) * taskPageSize + index + 1 }}</td>
                <td :title="item.title">{{ item.title }}</td>
                <td>
                  <span class="task-status" :class="`status-${item.status}`">
                    {{ item.statusText }}
                  </span>
                </td>
                <td :title="item.responsiblePerson">{{ item.responsiblePerson }}</td>
                <td :title="item.completeTime">{{ item.completeTime || '-' }}</td>
                <td :title="item.remark">{{ item.remark || '-' }}</td>
                <td v-if="isManager">
                  <button class="btn-edit" @click="openTaskEdit(item)">编辑</button>
                  <button class="btn-del" @click="deleteTask(item.id)">删除</button>
                </td>
              </tr>
            </tbody>
          </table>
          <div class="empty" v-if="taskList.length === 0">暂无任务数据</div>

          <div class="pagination">
            <span class="total">共 {{ taskTotal }} 条</span>
            <button @click="goToTaskPage(1)" :disabled="taskPageNum === 1">首页</button>
            <button @click="goToTaskPage(taskPageNum - 1)" :disabled="taskPageNum === 1">上一页</button>
            <span class="page-info">{{ taskPageNum }} / {{ taskTotalPages }}</span>
            <button @click="goToTaskPage(taskPageNum + 1)" :disabled="taskPageNum === taskTotalPages">下一页</button>
            <button @click="goToTaskPage(taskTotalPages)" :disabled="taskPageNum === taskTotalPages">末页</button>
            <select v-model="taskPageSize" @change="searchTaskData">
              <option :value="10">10条/页</option>
              <option :value="20">20条/页</option>
              <option :value="50">50条/页</option>
            </select>
          </div>
        </div>

        <div v-if="taskModalVisible" class="modal-mask">
          <div class="modal-box">
            <div class="modal-header">
              <h3>{{ taskForm.id ? '编辑任务' : '新增任务' }}</h3>
              <span class="close" @click="closeTaskModal">×</span>
            </div>
            <div class="modal-body">
              <div class="form-item">
                <label>任务标题 <span style="color: red;">*</span></label>
                <input v-model="taskForm.title" placeholder="请输入任务标题" />
              </div>
              <div class="form-item">
                <label>任务状态 <span style="color: red;">*</span></label>
                <select v-model="taskForm.status">
                  <option value="wait">待处理</option>
                  <option value="doing">进行中</option>
                  <option value="done">已完成</option>
                </select>
              </div>
              <div class="form-item">
                <label>责任人</label>
                <input v-model="taskForm.responsiblePerson" placeholder="请输入责任人" />
              </div>
              <div class="form-item">
                <label>计划完成时间</label>
                <input type="date" v-model="taskForm.completeTime" />
              </div>
              <div class="form-item">
                <label>备注</label>
                <textarea v-model="taskForm.remark" placeholder="请输入备注信息" rows="3"></textarea>
              </div>
            </div>
            <div class="modal-footer">
              <button class="btn-cancel" @click="closeTaskModal">取消</button>
              <button class="btn-save" @click="saveTask">保存</button>
            </div>
          </div>
        </div>
      </div>

      <!-- 台账管理 -->
      <div v-if="currentPage === 'ledger'">
        <div class="top-bar">
          <h1>台账管理</h1>
          <div class="user-info">
            <i class="fa fa-bell-o"></i>
            <span>{{ username }}</span>
            <span class="role-badge" :class="userRole">{{ userRole === 'manager' ? '管理员' : '普通用户' }}</span>
            <span class="logout-btn" @click="logout">退出登录</span>
          </div>
        </div>

        <div class="ledger-tabs">
          <div class="tab-item" :class="{active: ledgerTab === 'payment'}" @click="ledgerTab = 'payment'">打款明细</div>
          <div v-if="isManager" class="tab-item" :class="{active: ledgerTab === 'register'}" @click="ledgerTab = 'register'">台账登记</div>
        </div>

        <div v-if="ledgerTab === 'payment'">
          <div class="table-toolbar">
            <button class="btn-add" @click="openPayAdd" v-if="isManager">+ 新增打款</button>
            <button class="btn-export" @click="exportPayment">导出 Excel</button>
          </div>
          <div class="search-group">
            <div class="search-item"><label>打款时间：</label><input type="date" v-model="payParams.startDate"><span>~</span><input type="date" v-model="payParams.endDate"></div>
            <div class="search-item"><label>省份：</label><input v-model="payParams.province" placeholder="请输入省份"></div>
            <div class="search-item"><label>商业：</label><input v-model="payParams.business" placeholder="请输入商业名称"></div>
            <div class="search-btn-group"><button class="search-btn" @click="searchPayment">搜索</button><button class="reset-btn" @click="resetPayment">重置</button></div>
          </div>
          <div class="table-box">
            <table class="detail-table">
              <thead><tr><th>序号</th><th>省份</th><th>商业</th><th>打款时间</th><th>进货数量</th><th>进货单价</th><th>赠品数量</th><th>赠品单价</th><th>打款金额</th><th>备注</th><th v-if="isManager">操作</th></tr></thead>
              <tbody>
                <tr v-for="(item,i) in payList" :key="i">
                  <td>{{i+1}}</td><td :title="item.province">{{item.province}}</td><td :title="item.business">{{item.business}}</td>
                  <td :title="item.paymentTime">{{item.paymentTime}}</td><td :title="item.purchaseQuantity">{{item.purchaseQuantity}}</td>
                  <td :title="item.purchaseUnitPrice">{{item.purchaseUnitPrice}}</td><td :title="item.giftQuantity">{{item.giftQuantity}}</td>
                  <td :title="item.giftUnitPrice">{{item.giftUnitPrice}}</td><td :title="item.paymentAmount">{{item.paymentAmount}}</td>
                  <td :title="item.remark">{{item.remark}}</td>
                  <td v-if="isManager">
                    <button class="btn-edit" @click="openPayEdit(item)">编辑</button>
                    <button class="btn-del" @click="deletePayment(item.id)">删除</button>
                  </td>
                </tr>
              </tbody>
            </table>
            <div class="empty" v-if="payList.length===0">暂无打款数据</div>
            <div class="pagination">
              <span>共{{payTotal}}条</span><button @click="goToPayPage(1)" :disabled="payPage===1">首页</button>
              <button @click="goToPayPage(payPage-1)" :disabled="payPage===1">上一页</button>
              <span>{{payPage}}/{{payTotalPages}}</span>
              <button @click="goToPayPage(payPage+1)" :disabled="payPage===payTotalPages">下一页</button>
              <button @click="goToPayPage(payTotalPages)" :disabled="payPage===payTotalPages">末页</button>
              <select v-model="paySize" @change="searchPayment"><option :value="10">10</option><option :value="20">20</option></select>
            </div>
          </div>
        </div>

        <div v-if="ledgerTab === 'register'">
          <div class="table-toolbar">
            <button class="btn-add" @click="openLedgerAdd" v-if="isManager">+ 新增台账</button>
            <button class="btn-export" @click="exportLedger">导出 Excel</button>
          </div>
          <div class="search-group">
            <div class="search-item"><label>登记日期：</label><input type="date" v-model="ledgerParams.startDate"><span>~</span><input type="date" v-model="ledgerParams.endDate"></div>
            <div class="search-item"><label>客户名称：</label><input v-model="ledgerParams.customer" placeholder="客户名称"></div>
            <div class="search-item"><label>负责人：</label><input v-model="ledgerParams.manager" placeholder="负责人"></div>
            <div class="search-btn-group">
              <button class="search-btn" @click="searchLedger">搜索</button>
              <button class="reset-btn" @click="resetLedger">重置</button>
            </div>
          </div>
          <div class="table-box">
            <table class="detail-table">
              <thead><tr><th>序号</th><th>登记日期</th><th>客户名称</th><th>合同金额</th><th>已打款</th><th>未打款</th><th>负责人</th><th>备注</th><th v-if="isManager">操作</th></tr></thead>
              <tbody>
                <tr v-for="(item,i) in ledgerList" :key="i">
                  <td>{{i+1}}</td><td :title="item.createTime">{{item.createTime}}</td><td :title="item.customerName">{{item.customerName}}</td>
                  <td :title="item.contractMoney">{{item.contractMoney}}</td><td :title="item.paidMoney">{{item.paidMoney}}</td>
                  <td :title="item.unpaidMoney">{{item.unpaidMoney}}</td><td :title="item.manager">{{item.manager}}</td>
                  <td :title="item.remark">{{item.remark}}</td>
                  <td v-if="isManager">
                    <button class="btn-edit" @click="openLedgerEdit(item)">编辑</button>
                    <button class="btn-del" @click="deleteLedger(item.id)">删除</button>
                  </td>
                </tr>
              </tbody>
            </table>
            <div class="empty" v-if="ledgerList.length===0">暂无台账数据</div>
            <div class="pagination">
              <span>共{{ledgerTotal}}条</span><button @click="goToLedgerPage(1)" :disabled="ledgerPage===1">首页</button>
              <button @click="goToLedgerPage(ledgerPage-1)" :disabled="ledgerPage===1">上一页</button>
              <span>{{ledgerPage}}/{{ledgerTotalPages}}</span>
              <button @click="goToLedgerPage(ledgerPage+1)" :disabled="ledgerPage===ledgerTotalPages">下一页</button>
              <button @click="goToLedgerPage(ledgerTotalPages)" :disabled="ledgerPage===ledgerTotalPages">末页</button>
              <select v-model="ledgerSize" @change="searchLedger"><option :value="10">10</option><option :value="20">20</option></select>
            </div>
          </div>
        </div>

        <div v-if="ledgerModalVisible" class="modal-mask"><div class="modal-box"><div class="modal-header"><h3>{{ledgerForm.id?'编辑台账':'新增台账'}}</h3><span class="close" @click="closeLedgerModal">×</span></div><div class="modal-body">
          <div class="form-item"><label>客户名称 <span style="color: red;">*</span></label><input v-model="ledgerForm.customerName" placeholder="请输入客户名称"></div>
          <div class="form-item"><label>合同金额 <span style="color: red;">*</span></label><input type="number" v-model="ledgerForm.contractMoney" placeholder="请输入合同金额" min="0" step="0.01"></div>
          <div class="form-item"><label>已打款 <span style="color: red;">*</span></label><input type="number" v-model="ledgerForm.paidMoney" placeholder="请输入已打款金额" min="0" step="0.01"></div>
          <div class="form-item"><label>负责人 <span style="color: red;">*</span></label><input v-model="ledgerForm.manager" placeholder="请输入负责人姓名"></div>
          <div class="form-item"><label>备注</label><input v-model="ledgerForm.remark" placeholder="请输入备注信息"></div>
        </div><div class="modal-footer"><button class="btn-cancel" @click="closeLedgerModal">取消</button><button class="btn-save" @click="saveLedger">保存</button></div></div></div>

        <div v-if="payModalVisible" class="modal-mask"><div class="modal-box"><div class="modal-header"><h3>{{payForm.id?'编辑打款':'新增打款'}}</h3><span class="close" @click="closePayModal">×</span></div><div class="modal-body">
          <div class="form-item"><label>省份 <span style="color: red;">*</span></label><input v-model="payForm.province" placeholder="请输入省份"></div>
          <div class="form-item"><label>商业名称 <span style="color: red;">*</span></label><input v-model="payForm.business" placeholder="请输入商业名称"></div>
          <div class="form-item"><label>打款时间</label><input type="date" v-model="payForm.paymentTime"></div>
          <div class="form-item"><label>进货数量</label><input type="number" v-model="payForm.purchaseQuantity" placeholder="请输入进货数量" min="0"></div>
          <div class="form-item"><label>进货单价</label><input type="number" v-model="payForm.purchaseUnitPrice" placeholder="请输入进货单价" min="0" step="0.01"></div>
          <div class="form-item"><label>赠品数量</label><input type="number" v-model="payForm.giftQuantity" placeholder="请输入赠品数量" min="0"></div>
          <div class="form-item"><label>赠品单价</label><input type="number" v-model="payForm.giftUnitPrice" placeholder="请输入赠品单价" min="0" step="0.01"></div>
          <div class="form-item"><label>打款金额 <span style="color: red;">*</span></label><input type="number" v-model="payForm.paymentAmount" placeholder="请输入打款金额" min="0" step="0.01"></div>
          <div class="form-item"><label>备注</label><input v-model="payForm.remark" placeholder="请输入备注信息"></div>
        </div><div class="modal-footer"><button class="btn-cancel" @click="closePayModal">取消</button><button class="btn-save" @click="savePayment">保存</button></div></div></div>
      </div>

      <!-- 功能建设中 -->
      <div v-if="['agreement','setting'].includes(currentPage)" class="maintenance-box">
        <i class="fa fa-wrench fa-spin"></i>
        <h2>该功能正在建设中</h2>
        <p>正在维护中，敬请期待...</p>
      </div>
    </div>

    <!-- 门店明细弹窗（已修复分页：真实后端分页） -->
    <div v-if="storeModalVisible" class="modal-mask">
      <div class="modal-box" style="width: 900px; max-width: 95%;">
        <div class="modal-header">
          <h3>门店明细 - {{ storeModalCustomer }}</h3>
          <span class="close" @click="closeStoreModal">×</span>
        </div>

        <div style="padding:10px 20px; border-bottom:1px solid #eee; text-align:left;">
          <button class="btn-export" @click="exportStoreList" style="padding:6px 12px; font-size:13px;">
            导出 Excel
          </button>
        </div>

        <div class="modal-body" style="max-height: 500px; overflow-y: auto;">
          <table class="detail-table" style="font-size: 13px; width:100%;">
            <thead>
              <tr>
                <th>序号</th>
                <th>门店名称</th>
                <th>省份</th>
                <th>城市</th>
                <th>铺货数量</th>
                <th>铺货次数</th>
                <th>最新铺货时间</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(item, i) in storePageList" :key="i">
                <td>{{ i + 1 + (storePageNum - 1) * storePageSize }}</td>
                <td :title="item.storeName">{{ item.storeName }}</td>
                <td>{{ item.province }}</td>
                <td>{{ item.city }}</td>
                <td>{{ item.storeNum }}</td>
                <td>{{ item.storeTimes }}</td>
                <td>{{ item.lastCreateTime }}</td>
              </tr>
            </tbody>
          </table>
          <div class="empty" v-if="storePageList.length === 0">暂无门店数据</div>

          <div class="pagination" style="margin-top:15px; justify-content:center;" :key="storePageNum">
            <span class="total">共 {{ storeTotal }} 条</span>
            <button @click="goToStorePage(1)" :disabled="storePageNum === 1">首页</button>
            <button @click="goToStorePage(storePageNum - 1)" :disabled="storePageNum === 1">上一页</button>
            <span class="page-info">{{ storePageNum }} / {{ storeTotalPages }}</span>
            <button @click="goToStorePage(storePageNum + 1)" :disabled="storePageNum === storeTotalPages">下一页</button>
            <button @click="goToStorePage(storeTotalPages)" :disabled="storePageNum === storeTotalPages">末页</button>
            <select v-model="storePageSize" @change="changeStorePageSize">
              <option :value="10">10条/页</option>
              <option :value="20">20条/页</option>
              <option :value="50">50条/页</option>
            </select>
          </div>
        </div>

        <div class="modal-footer">
          <button class="btn-cancel" @click="closeStoreModal">关闭</button>
        </div>
      </div>
    </div>

    <!-- 进销存明细弹窗 -->
    <div v-if="stockModalVisible" class="modal-mask">
      <div class="modal-box" style="width: 900px; max-width: 95%;">
        <div class="modal-header">
          <h3>进销存明细 - {{ stockModalName }}</h3>
          <span class="close" @click="closeStockModal">×</span>
        </div>

        <div style="padding:10px 20px; border-bottom:1px solid #eee; text-align:left;">
          <button class="btn-export" @click="exportStockDetail" style="padding:6px 12px; font-size:13px;">
            导出 Excel
          </button>
        </div>

        <div class="modal-body" style="max-height: 500px; overflow-y: auto;">
          <table class="detail-table" style="font-size: 13px; width:100%;">
            <thead>
              <tr>
                <th>序号</th>
                <th>发送方</th>
                <th>发送方库存数量</th>
                <th>接收方</th>
                <th>接收方库存数量</th>
                <th>销售数量</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(item, i) in stockPageList" :key="i">
                <td>{{ i + 1 + (stockPageNum - 1) * stockPageSize }}</td>
                <td :title="item.sender">{{ item.sender }}</td>

                <td style="font-weight:bold">{{ item.senderStockNum }}</td>
                <td :title="item.receiver">{{ item.receiver }}</td>
                <td style="font-weight:bold">{{ item.receiverStockNum }}</td>
                <td style="font-weight:bold">{{ item.senderSaleNum }}</td>
              </tr>
            </tbody>
          </table>
          <div class="empty" v-if="stockPageList.length === 0">暂无明细数据</div>

          <div class="pagination" style="margin-top:15px; justify-content:center;" :key="stockPageNum">
            <span class="total">共 {{ stockTotal }} 条</span>
            <button @click="goToStockPage(1)" :disabled="stockPageNum === 1">首页</button>
            <button @click="goToStockPage(stockPageNum - 1)" :disabled="stockPageNum === 1">上一页</button>
            <span class="page-info">{{ stockPageNum }} / {{ stockTotalPages }}</span>
            <button @click="goToStockPage(stockPageNum + 1)" :disabled="stockPageNum === stockTotalPages">下一页</button>
            <button @click="goToStockPage(stockTotalPages)" :disabled="stockPageNum === stockTotalPages">末页</button>
            <select v-model="stockPageSize" @change="changeStockPageSize">
              <option :value="10">10条/页</option>
              <option :value="20">20条/页</option>
              <option :value="50">50条/页</option>
            </select>
          </div>
        </div>

        <div class="modal-footer">
          <button class="btn-cancel" @click="closeStockModal">关闭</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick, computed, onUnmounted } from 'vue'
import { Chart, registerables } from 'chart.js'
import axios from 'axios'
import { useRouter } from 'vue-router'
Chart.register(...registerables)

const router = useRouter()
const BASE_URL = 'http://192.168.101.187:8089/yj'

const username = ref(localStorage.getItem('username') || '管理员')
const userRole = ref(localStorage.getItem('userRole') || 'manager')
const isManager = ref(userRole.value === 'manager')

const preventDevAutoSearch = ref(false)

// ============== 登录超时（修复版） ==============
const EXPIRE_TIME = 2 * 60 * 60 * 1000 // 2小时
let checkTimer = null

// 登出（清理 + 跳转）
const logout = () => {
  if (checkTimer) clearInterval(checkTimer)
  checkTimer = null
  localStorage.clear()
  router.replace('/login')
}

// 检查登录状态
const checkLoginExpire = () => {
  const loginTime = localStorage.getItem('loginTime')
  if (!loginTime) {
    return false
  }
  const now = Date.now()
  if (now - loginTime > EXPIRE_TIME) {
    alert('登录已超时，请重新登录')
    return false
  }
  return true
}

// 全局：线上/线下切换
const dataSourceType = ref('all')

const currentPage = ref('dashboard')
const terminalType = ref('box')
const terminalDateType = ref('all')
const crossDateType = ref('all')
const chainDateType = ref('all')

const pieChart = ref(null)
const zdBarChart = ref(null)
const lsBarChart = ref(null)
const chBarChart = ref(null)
const kcBarChart = ref(null)

let zdBarChartInstance = null
let lsBarChartInstance = null
let chBarChartInstance = null
let kcBarChartInstance = null

const baseStats = ref({
  stock: '0',
  delivery: '0',
  stockTip: ''
})

const stats = computed(() => {
  const cards = []
  // 管理员：显示 库存数量 + 发货数量 + 铺货终端数量 + 终端销售数量

    cards.push(
      { label: '库存数量（盒）', value: baseStats.value.stock, icon: 'fa fa-eye', color: 'card-blue', tip: baseStats.value.stockTip },
      { label: '发货数量（盒）', value: baseStats.value.delivery, icon: 'fa fa-user', color: 'card-green' , tip: baseStats.value.deliveryTip },
      { label: '终端铺货数量（家）', value: baseStats.value.storeNum, icon: 'fa fa-money', color: 'card-red' , tip: baseStats.value.storeNumTip },
      { label: '终端铺货数量（盒）', value: baseStats.value.storeNum1, icon: 'fa fa-money', color: 'card-red' , tip: baseStats.value.storeNum1Tip },
      { label: '终端销售数量（盒）', value: baseStats.value.saleNum, icon: 'fa fa-money', color: 'card-yellow', tip: baseStats.value.saleNumTip  },
    )

  return cards
})

const tasks = ref([])

const getDateString = (date) => {
  const year = date.getFullYear()
  // 月份从0开始，+1，不足两位补0
  const month = String(date.getMonth() + 1).padStart(2, '0')
  const day = String(date.getDate()).padStart(2, '0')
  return `${year}-${month}-${day}`
}

const getDateRange = (type) => {
  const now = new Date()
  let start = new Date()
  let end = new Date()

  // 本周：周一 至 周日
  if (type === 'week' || type === 'week_inc') {
    const day = now.getDay()
    // 周日(0) 偏移6天，其余偏移 day-1 天，得到本周周一
    start.setDate(now.getDate() - (day === 0 ? 6 : day - 1))
    // 本周周日
    end.setDate(start.getDate() + 6)
  }
  // 本月：当月1号 至 当月最后一天
  else if (type === 'month' || type === 'month_inc') {
    // 当月第一天
    start = new Date(now.getFullYear(), now.getMonth(), 1)
              console.log("-------start" +getDateString(start))
    // 当月最后一天
    end = new Date(now.getFullYear(), now.getMonth() + 1, 0)
       console.log("-------end" +getDateString(end))
  }

  return {
    start: getDateString(start),
    end: getDateString(end)
  }
}

// B2B / KA 点击提示开发中
const showDevTip = () => {
  alert('该模块正在开发中，敬请期待')
}

// 切换线上/线下
const switchDataSource = (type) => {
  dataSourceType.value = type
  destroyCharts()
  renderAllCharts()
}

// 销售明细
const tableList = ref([])
const total = ref(0)
const pageNum = ref(1)
const pageSize = ref(10)
const totalPages = ref(1)
const queryParams = ref({
  startDate: '',
  endDate: '',
  customer: '',
  batchNo: '',
  sendUnit: '',
  receiveUnit: '',
  sendProvince: '',
  receiveProvince: '',
  type: '',
  dataSource: ''
})

const searchData = async () => {
  if (!checkLoginExpire()) return
  try {
    const res = await axios.post(`${BASE_URL}/sale/list`, {
      ...queryParams.value,
      pageNum: pageNum.value,
      pageSize: pageSize.value
    })
    tableList.value = res.data.list || []
    total.value = res.data.total || 0
    totalPages.value = Math.ceil(total.value / pageSize.value) || 1
  } catch (e) { tableList.value = [] }
}

const exportSale = () => {
  if (!checkLoginExpire()) return
  const p = new URLSearchParams(queryParams.value)
  window.open(`${BASE_URL}/sale/list/export?${p.toString()}`)
}

const goToPage = (p) => { pageNum.value = p; searchData() }
const resetQuery = () => {
  queryParams.value = {
    startDate: '',
    endDate: '',
    customer: '',
    batchNo: '',
    sendUnit: '',
    receiveUnit: '',
    sendProvince: '',
    receiveProvince: '',
    type: '',
    dataSource: ''
  }
  pageNum.value = 1
}

const goToSaleWithSetUnit = async () => {
  currentPage.value = 'sale'
  await nextTick()
  resetQuery()
  queryParams.value.customer = "浙江鸿汇医药供应链有限公司"
  searchData()
}

// 终端铺货跳转
// 终端铺货跳转（适配多数据源：招商/B2B/KA）
const goToSaleWithTerminal = async (province) => {
  currentPage.value = 'sale'
  await nextTick()
  // 1. 清空所有搜索条件
  resetQuery()
  await nextTick()

  // 2. 赋值规则：收货省份=点击省份、类型=终端铺货、数据来源=当前选中的销售部
  queryParams.value.receiveProvince = province
  queryParams.value.type = '终端铺货'
  queryParams.value.dataSource = dataSourceType.value

  // 3. 日期保留原筛选（可选，如需清空日期可删除下面两行）
  if (terminalDateType.value !== 'all') {
    const range = getDateRange(terminalDateType.value)
    queryParams.value.startDate = range.start
    queryParams.value.endDate = range.end
  }

  // 4. 重置页码并搜索
  pageNum.value = 1
  searchData()
}

// 开发明细
const devTableList = ref([])
const devTotal = ref(0)
const devPageNum = ref(1)
const devPageSize = ref(10)
const devTotalPages = ref(1)
const devParams = ref({
  startDate: '',
  endDate: '',
  customer: '',
  province: '',
  city: '',
  status: '',
  dataSource: ''
})
const sortField = ref('')
const sortOrder = ref('desc')

const sortBy = (field) => {
  if (sortField.value === field) {
    sortOrder.value = sortOrder.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortField.value = field
    sortOrder.value = 'desc'
  }
  devPageNum.value = 1
  searchDevData()
}

const searchDevData = async () => {
  if (!checkLoginExpire()) return
  try {
    const res = await axios.post(`${BASE_URL}/customer/list`, {
      ...devParams.value,
      pageNum: devPageNum.value,
      pageSize: devPageSize.value,
      sortField: sortField.value,
      sortOrder: sortOrder.value
    })
    devTableList.value = res.data.list || []
    devTotal.value = res.data.total || 0
    devTotalPages.value = Math.ceil(devTotal.value / devPageSize.value) || 1
  } catch (e) { devTableList.value = [] }
}

const exportDevelop = () => {
  if (!checkLoginExpire()) return
  const p = new URLSearchParams(devParams.value)
  window.open(`${BASE_URL}/customer/list/export?${p.toString()}`)
}

const goToDevPage = (p) => { devPageNum.value = p; searchDevData() }
const resetDevQuery = () => {
  devParams.value = {
    startDate: '',
    endDate: '',
    customer: '',
    province: '',
    city: '',
    status: '',
    dataSource: ''
  }
  devPageNum.value = 1
  sortField.value = ''
  sortOrder.value = 'desc'
}

// 连锁开发图表点击跳转（省份 + 数据来源）
const goToDevelop = async (province, sourceType) => {
  preventDevAutoSearch.value = true
  currentPage.value = 'develop'
  destroyCharts()
  await nextTick()

  // 清空所有查询条件
  resetDevQuery()
  devPageNum.value = 1

  // 赋值：省份 + 数据来源
  devParams.value.province = province
  devParams.value.dataSource = sourceType

  // 日期范围保留原有筛选
  if (chainDateType.value !== 'all') {
    const range = getDateRange(chainDateType.value)
    devParams.value.startDate = range.start
    devParams.value.endDate = range.end
  }
  searchDevData()
}

// 商业窜货图表点击跳转（完整：省份+类型+数据源+日期范围）
const goToSaleByCrossProvince = async (province) => {
  currentPage.value = 'sale'
  await nextTick()
  // 1. 清空查询条件
  resetQuery()

  // 2. 基础筛选赋值
  queryParams.value.sendProvince = province
  queryParams.value.type = '窜货出库'
  queryParams.value.dataSource = dataSourceType.value

  // 3. 根据 crossDateType 赋值日期范围
  const type = crossDateType.value
  if (type === 'week' || type === 'month') {
    const { start, end } = getDateRange(type)
    queryParams.value.startDate = start
    queryParams.value.endDate = end
  }

  // 4. 重置页码并搜索
  pageNum.value = 1
  searchData()
}

// 任务
const taskList = ref([])
const taskTotal = ref(0)
const taskPageNum = ref(1)
const taskPageSize = ref(10)
const taskTotalPages = ref(1)
const taskModalVisible = ref(false)
const taskParams = ref({ title: '', responsiblePerson: '', status: '' })
const taskForm = ref({ id: '', title: '', status: 'wait', statusText: '待处理', responsiblePerson: '', completeTime: '', remark: '' })
const statusTextMap = { wait: '待处理', doing: '进行中', done: '已完成' }

const searchTaskData = async () => {
  if (!checkLoginExpire()) return
  try {
    const res = await axios.post(`${BASE_URL}/task/list`, { ...taskParams.value, pageNum: taskPageNum.value, pageSize: taskPageSize.value })
    taskList.value = (res.data.list || []).map(i => ({ ...i, statusText: statusTextMap[i.status] }))
    taskTotal.value = res.data.total || 0
    taskTotalPages.value = Math.ceil(taskTotal.value / taskPageSize.value) || 1
    tasks.value = taskList.value.slice(0, 3)
  } catch (e) { taskList.value = []; tasks.value = [] }
}

const exportTask = () => {
  if (!checkLoginExpire()) return
  const p = new URLSearchParams(taskParams.value)
  window.open(`${BASE_URL}/task/list/export?${p.toString()}`)
}

const goToTaskPage = (p) => { taskPageNum.value = p; searchTaskData() }
const resetTaskQuery = () => { taskParams.value = { title: '', responsiblePerson: '', status: '' }; taskPageNum.value = 1; searchTaskData() }
const openTaskAdd = () => { taskForm.value = { id: '', title: '', status: 'wait', statusText: '待处理', responsiblePerson: '', completeTime: '', remark: '' }; taskModalVisible.value = true }
const openTaskEdit = (row) => { taskForm.value = { ...row }; taskModalVisible.value = true }
const closeTaskModal = () => { taskModalVisible.value = false }

const saveTask = async () => {
  if (!checkLoginExpire()) return
  if (!taskForm.value.title) return alert('请输入标题')
  taskForm.value.statusText = statusTextMap[taskForm.value.status]
  await axios.post(`${BASE_URL}/task/save`, taskForm.value)
  closeTaskModal()
  searchTaskData()
  alert('保存成功')
}

const deleteTask = async (id) => {
  if (!checkLoginExpire()) return
  if (!confirm('确定删除？')) return
  await axios.post(`${BASE_URL}/task/delete`, { id })
  searchTaskData()
  alert('删除成功')
}

// 台账
const ledgerTab = ref('payment')
const ledgerList = ref([])
const ledgerTotal = ref(0)
const ledgerPage = ref(1)
const ledgerSize = ref(10)
const ledgerTotalPages = ref(1)
const ledgerParams = ref({ startDate: '', endDate: '', customer: '', manager: '' })
const payList = ref([])
const payTotal = ref(0)
const payPage = ref(1)
const paySize = ref(10)
const payTotalPages = ref(1)
const payParams = ref({ startDate: '', endDate: '', province: '', business: '' })
const ledgerModalVisible = ref(false)
const payModalVisible = ref(false)
const ledgerForm = ref({ id: '', customerName: '', contractMoney: '', paidMoney: '', manager: '', remark: '' })
const payForm = ref({ id: '', province: '', business: '', paymentTime: '', purchaseQuantity: '', purchaseUnitPrice: '', giftQuantity: '', giftUnitPrice: '', paymentAmount: '', remark: '' })

const searchLedger = async () => {
  if (!checkLoginExpire()) return
  const res = await axios.post(`${BASE_URL}/ledger/list`, { ...ledgerParams.value, pageNum: ledgerPage.value, pageSize: ledgerSize.value })
  ledgerList.value = res.data.list || []
  ledgerTotal.value = res.data.total || 0
  ledgerTotalPages.value = Math.ceil(ledgerTotal.value / ledgerSize.value) || 1
}
const goToLedgerPage = (p) => { ledgerPage.value = p; searchLedger() }
const resetLedger = () => { ledgerParams.value = { startDate: '', endDate: '', customer: '', manager: '' }; ledgerPage.value = 1; searchLedger() }
const searchPayment = async () => {
  if (!checkLoginExpire()) return
  const res = await axios.post(`${BASE_URL}/payment/list`, { ...payParams.value, pageNum: payPage.value, pageSize: paySize.value })
  payList.value = res.data.list || []
  payTotal.value = res.data.total || 0
  payTotalPages.value = Math.ceil(payTotal.value / paySize.value) || 1
}
const goToPayPage = (p) => { payPage.value = p; searchPayment() }
const resetPayment = () => { payParams.value = { startDate: '', endDate: '', province: '', business: '' }; payPage.value = 1; searchPayment() }

const openLedgerAdd = () => { ledgerForm.value = { id: '', customerName: '', contractMoney: '', paidMoney: '', manager: '', remark: '' }; ledgerModalVisible.value = true }
const openLedgerEdit = (row) => { ledgerForm.value = { ...row }; ledgerModalVisible.value = true }
const closeLedgerModal = () => { ledgerModalVisible.value = false }
const saveLedger = async () => {
  if (!checkLoginExpire()) return
  if (!ledgerForm.value.customerName || !ledgerForm.value.contractMoney) return alert('信息不全')
  await axios.post(`${BASE_URL}/ledger/save`, ledgerForm.value)
  closeLedgerModal()
  searchLedger()
  alert('保存成功')
}
const deleteLedger = async (id) => { if (!checkLoginExpire()) return; if (!confirm('确定？')) return; await axios.post(`${BASE_URL}/ledger/delete`, { id }); searchLedger(); alert('删除成功') }

const openPayAdd = () => { payForm.value = { id: '', province: '', business: '', paymentTime: '', purchaseQuantity: '', purchaseUnitPrice: '', giftQuantity: '', giftUnitPrice: '', paymentAmount: '', remark: '' }; payModalVisible.value = true }
const openPayEdit = (row) => { payForm.value = { ...row }; payModalVisible.value = true }
const closePayModal = () => { payModalVisible.value = false }
const savePayment = async () => {
  if (!checkLoginExpire()) return
  if (!payForm.value.province || !payForm.value.business || !payForm.value.paymentAmount) return alert('信息不全')
  await axios.post(`${BASE_URL}/payment/save`, payForm.value)
  closePayModal()
  searchPayment()
  alert('保存成功')
}
const deletePayment = async (id) => { if (!checkLoginExpire()) return; if (!confirm('确定？')) return; await axios.post(`${BASE_URL}/payment/delete`, { id }); searchPayment(); alert('删除成功') }

const exportLedger = () => { if (!checkLoginExpire()) return; const p = new URLSearchParams(ledgerParams.value); window.open(`${BASE_URL}/ledger/export?${p.toString()}`) }
const exportPayment = () => { if (!checkLoginExpire()) return; const p = new URLSearchParams(payParams.value); window.open(`${BASE_URL}/payment/export?${p.toString()}`) }

// ====== 门店弹窗（完全修复：后端真实分页 + 每次翻页调用接口）======
const storeModalVisible = ref(false)
const storeModalCustomer = ref('')
const storePageList = ref([])
const storeTotal = ref(0)
const storePageNum = ref(1)
const storePageSize = ref(10)
const storeTotalPages = ref(1)

// 请求后端分页数据
const fetchStoreList = async () => {
  if (!checkLoginExpire()) return
  if (!storeModalCustomer.value) return
  try {
    const res = await axios.post(`${BASE_URL}/customer/store/list`, {
      customerName: storeModalCustomer.value,
      pageNum: storePageNum.value,
      pageSize: storePageSize.value
    })
    storePageList.value = res.data.list || []
    storeTotal.value = res.data.total || 0
    storeTotalPages.value = Math.ceil(storeTotal.value / storePageSize.value) || 1
  } catch (e) {
    storePageList.value = []
    storeTotal.value = 0
    storeTotalPages.value = 1
  }
}

// 切换页码
const goToStorePage = (page) => {
  let target = page
  if (target < 1) target = 1
  if (target > storeTotalPages.value) target = storeTotalPages.value
  storePageNum.value = target
  fetchStoreList()
}

// 切换每页条数
const changeStorePageSize = () => {
  storePageNum.value = 1
  fetchStoreList()
}

// 导出
const exportStoreList = () => {
  if (!checkLoginExpire()) return
  if (!storeModalCustomer.value) return
  const params = new URLSearchParams({ customerName: storeModalCustomer.value })
  window.open(`${BASE_URL}/customer/store/list/export?${params.toString()}`)
}

// 打开弹窗
const openStoreModal = async (item) => {
  storeModalVisible.value = true
  storeModalCustomer.value = item.customerName
  storePageNum.value = 1
  storePageSize.value = 10
  await fetchStoreList()
}

// 关闭弹窗
const closeStoreModal = () => {
  storeModalVisible.value = false
  storePageList.value = []
  storeTotal.value = 0
  storePageNum.value = 1
}

// ================== 进销存明细弹窗 ==================
const stockModalVisible = ref(false)
const stockModalName = ref('')
const stockPageList = ref([])
const stockTotal = ref(0)
const stockPageNum = ref(1)
const stockPageSize = ref(10)
const stockTotalPages = ref(1)

// 获取进销存明细（后端分页）
const fetchStockDetail = async () => {
  if (!checkLoginExpire() || !stockModalName.value) return
  try {
    const res = await axios.post(`${BASE_URL}/sale/flow/list`, {
      name: stockModalName.value,
      dataSource: dataSourceType.value,
      pageNum: stockPageNum.value,
      pageSize: stockPageSize.value
    })
    stockPageList.value = res.data.list || []
    stockTotal.value = res.data.total || 0
    stockTotalPages.value = Math.ceil(stockTotal.value / stockPageSize.value) || 1
  } catch (e) {
    stockPageList.value = []
    stockTotal.value = 0
    stockTotalPages.value = 1
  }
}

// 切换页码
const goToStockPage = (page) => {
  let target = Math.max(1, Math.min(page, stockTotalPages.value))
  stockPageNum.value = target
  fetchStockDetail()
}

// 切换每页条数
const changeStockPageSize = () => {
  stockPageNum.value = 1
  fetchStockDetail()
}

// 打开弹窗
const openStockModal = async (province) => {
  stockModalVisible.value = true
  stockModalName.value = province
  stockPageNum.value = 1
  stockPageSize.value = 10
  await fetchStockDetail()
}

// 关闭弹窗
const closeStockModal = () => {
  stockModalVisible.value = false
  stockPageList.value = []
}

// 导出
const exportStockDetail = () => {
  if (!checkLoginExpire() || !stockModalName.value) return
  const p = new URLSearchParams({
    name: stockModalName.value,
    dataSource: dataSourceType.value
  })
  window.open(`${BASE_URL}/sale/flow/list/export?${p.toString()}`)
}

// 图表
const switchTerminal = async (type) => {
  terminalType.value = type
  if (zdBarChartInstance) zdBarChartInstance.destroy()
  await nextTick()
  renderTerminalChart()
}

const renderTerminalChart = async () => {
  if (!checkLoginExpire()) return
  const data = await getTerminalSaleTopN()
  if (zdBarChartInstance) zdBarChartInstance.destroy()
  const labels = data.map(i => i.name)
  const values = data.map(i => i.saleNum)
  zdBarChartInstance = new Chart(zdBarChart.value, {
    type: 'bar',
    data: {
      labels,
      datasets: [{
        label: terminalType.value === 'box' ? '铺货数量（盒）' : '铺货数量（家）',
        data: values,
        backgroundColor: ['#42a5f5', '#66bb6a', '#ffa726', '#ef5350', '#9c27b0'],
        borderRadius:4
      }]
    },
    options: {
      indexAxis:'y',
      responsive:true,
      maintainAspectRatio:false,
      plugins:{legend:{display:false}},
      onClick: (_, els) => {
        if (els.length) {
          const index = els[0].index;
          const item = data[index];
          const province = item.province || item.name;
          goToSaleWithTerminal(province);
        }
      },
      scales: {
        y: {
          ticks: {
            callback: function(value) {
              const label = this.chart.data.labels[value] || ''
              return label.length > 4 ? label.substring(0, 4) + '...' : label
            }
          }
        }
      }
    }
  })
}

const renderCrossChart = async () => {
  if (!checkLoginExpire()) return
  const data = await getCrossStockTopN()
  if (chBarChartInstance) chBarChartInstance.destroy()
  chBarChartInstance = new Chart(chBarChart.value, {
    type:'bar',
    data:{
      labels:data.map(i=>i.name),
      datasets:[{
        data:data.map(i=>i.times),
        backgroundColor:['#42a5f5','#66bb6a','#ffa726','#ef5350','#9c27b0'],
        borderRadius:4
      }]
    },
    options:{
      indexAxis:'y',
      responsive:true,
      maintainAspectRatio:false,
      plugins:{legend:{display:false}},
      onClick:(_,els)=>{ if(els.length) goToSaleByCrossProvince(data[els[0].index].name) },
      scales: {
        y: {
          ticks: {
            callback: function(value) {
              const label = this.chart.data.labels[value] || ''
              return label.length > 4 ? label.substring(0, 4) + '...' : label
            }
          }
        }
      }
    }
  })
}

const renderChainChart = async () => {
  if (!checkLoginExpire()) return
  const data = await getChainDevelopTopN()
  if (lsBarChartInstance) lsBarChartInstance.destroy()
  lsBarChartInstance = new Chart(lsBarChart.value, {
    type:'bar',
    data:{
      labels:data.map(i=>i.name),
      datasets:[{
        data:data.map(i=>i.num),
        backgroundColor:['#42a5f5','#66bb6a','#ffa726','#ef5350','#9c27b0'],
        borderRadius:4
      }]
    },
    options:{
      indexAxis:'y',
      responsive:true,
      maintainAspectRatio:false,
      plugins:{legend:{display:false}},
      // ========== 这里是修改后的点击事件 ==========
      onClick:(_,els)=>{
        if(els.length) {
          const item = data[els[0].index]
          goToDevelop(item.name, dataSourceType.value)
        }
      },
      scales: {
        y: {
          ticks: {
            callback: function(value) {
              const label = this.chart.data.labels[value] || ''
              return label.length > 4 ? label.substring(0, 4) + '...' : label
            }
          }
        }
      }
    }
  })
}

const goTo = async (page) => {
  if (!checkLoginExpire()) return
  if (page === 'ledger' && !isManager.value) return alert('无权限')

  if (page === 'develop') {
    resetDevQuery()
  }

  currentPage.value = page
  destroyCharts()
  await nextTick()
  initAll()
}

const destroyCharts = () => {
  [zdBarChartInstance, lsBarChartInstance, chBarChartInstance, kcBarChartInstance].forEach(c => c && c.destroy())
  zdBarChartInstance = lsBarChartInstance = chBarChartInstance = kcBarChartInstance = null
}

const goToSale = async () => {
  currentPage.value = 'sale'
  await nextTick()
  resetQuery()
  searchData()
}

const initAll = async () => {
  if (!checkLoginExpire()) return
  if (currentPage.value === 'dashboard') { await loadData(); await renderAllCharts(); await searchTaskData() }
  if (currentPage.value === 'sale') searchData()
  if (currentPage.value === 'develop') {
    if (!preventDevAutoSearch.value) {
      searchDevData()
    } else {
      preventDevAutoSearch.value = false
    }
  }
  if (currentPage.value === 'task') searchTaskData()
  if (currentPage.value === 'ledger') { searchLedger(); searchPayment() }
}

const loadData = async () => {
  if (!checkLoginExpire()) return
  try {
    const res = await axios.get(`${BASE_URL}/dashboard/basestatic`)
    const stock = res.data.hhStock + res.data.cjStock
    baseStats.value.stock = stock.toLocaleString()
    baseStats.value.stockTip = `总库存：${stock.toLocaleString()}盒\n厂家：${res.data.cjStock.toLocaleString()}盒\n鸿汇：${res.data.hhStock.toLocaleString()}盒`
    baseStats.value.delivery = res.data.delivery.toLocaleString()
    baseStats.value.deliveryTip = res.data.delivery.toLocaleString() + "盒"
    baseStats.value.storeNum = res.data.storeNum.toLocaleString()
    baseStats.value.storeNumTip = res.data.storeNum.toLocaleString() + "家"
    baseStats.value.storeNum1 = res.data.storeNum1.toLocaleString()
    baseStats.value.storeNum1Tip = res.data.storeNum1.toLocaleString() + "盒"
    baseStats.value.saleNum = res.data.saleNum.toLocaleString()
    baseStats.value.saleNumTip = res.data.saleNum.toLocaleString() + "盒"
  } catch (e) {
    baseStats.value.stock = '12580'
    baseStats.value.stockTip = '总库存：12580盒\n厂家：8200件\n鸿汇：4380件'
    baseStats.value.delivery = '3650'
  }
}

const getStockTopN = async () => {
  if (!checkLoginExpire()) return []
  try {
    const res = await axios.get(`${BASE_URL}/dashboard/business/stock/topn`, {
      params: { dataSource: dataSourceType.value }
    })
    return res.data.map(item => ({
      ...item,
      saleNum: item.saleNum || 0,
      purchaseNum: item.purchaseNum || 0
    }))
  } catch (e) {
    return [
      { name: '浙江', stockNum:3200, saleNum:1800, purchaseNum:5000 },
      { name: '广东', stockNum:2800, saleNum:1500, purchaseNum:4300 },
      { name: '四川', stockNum:2100, saleNum:1100, purchaseNum:3200 },
      { name: '江苏', stockNum:1800, saleNum:900, purchaseNum:2700 },
      { name: '河南', stockNum:1500, saleNum:700, purchaseNum:2200 }
    ]
  }
}

const getCrossStockTopN = async () => {
  if (!checkLoginExpire()) return []
  try {
    return (await axios.get(`${BASE_URL}/dashboard/business/crossregionalsale/topn`, {
      params: { dateType: crossDateType.value, dataSource: dataSourceType.value }
    })).data
  } catch (e) {
    const base = crossDateType.value === 'week' ? 1 : crossDateType.value === 'month' ? 2 : 3
    return [
      { province: '浙江', times:45*base },
      { province: '广东', times:32*base },
      { province: '四川', times:28*base },
      { province: '江苏', times:21*base },
      { province: '河南', times:15*base }
    ]
  }
}

const getTerminalSaleTopN = async () => {
  if (!checkLoginExpire()) return []
  try {
    return (await axios.get(`${BASE_URL}/dashboard/business/terminalsale/topn`, {
      params: {
        dataType: terminalType.value,
        dateType: terminalDateType.value,
        dataSource: dataSourceType.value
      }
    })).data
  } catch (e) {
    const isMonth = terminalDateType.value === 'month'
    const isWeek = terminalDateType.value === 'week'
    const isBox = terminalType.value === 'box'
    if (isWeek) {
      return isBox
        ? [
            { name:'浙江', province:'浙江', saleNum:900 },
            { name:'广东', province:'广东', saleNum:700 },
            { name:'四川', province:'四川', saleNum:500 },
            { name:'江苏', province:'江苏', saleNum:400 },
            { name:'河南', province:'河南', saleNum:300 }
          ]
        : [
            { name:'浙江', province:'浙江', saleNum:22 },
            { name:'广东', province:'广东', saleNum:18 },
            { name:'四川', province:'四川', saleNum:14 },
            { name:'江苏', province:'江苏', saleNum:11 },
            { name:'河南', province:'河南', saleNum:8 }
          ]
    }
    if (isMonth) {
      return isBox
        ? [
            { name:'浙江', province:'浙江', saleNum:2100 },
            { name:'广东', province:'广东', saleNum:1600 },
            { name:'四川', province:'四川', saleNum:1200 },
            { name:'江苏', province:'江苏', saleNum:900 },
            { name:'河南', province:'河南', saleNum:700 }
          ]
        : [
            { name:'浙江', province:'浙江', saleNum:46 },
            { name:'广东', province:'广东', saleNum:38 },
            { name:'四川', province:'四川', saleNum:29 },
            { name:'江苏', province:'江苏', saleNum:25 },
            { name:'河南', province:'河南', saleNum:18 }
          ]
    }
    return isBox
      ? [
          { name:'浙江', province:'浙江', saleNum:5200 },
          { name:'广东', province:'广东', saleNum:4800 },
          { name:'四川', province:'四川', saleNum:3900 },
          { name:'江苏', province:'江苏', saleNum:3200 },
          { name:'河南', province:'河南', saleNum:2800 }
        ]
      : [
          { name:'浙江', province:'浙江', saleNum:126 },
          { name:'广东', province:'广东', saleNum:108 },
          { name:'四川', province:'四川', saleNum:92 },
          { name:'江苏', province:'江苏', saleNum:78 },
          { name:'河南', province:'河南', saleNum:65 }
        ]
  }
}

const getChainDevelopTopN = async () => {
  if (!checkLoginExpire()) return []
  try {
    return (await axios.get(`${BASE_URL}/dashboard/business/customerdevelop/topn`, {
      params: {
        dateType: chainDateType.value,
        dataSource: dataSourceType.value
      }
    })).data
  } catch (e) {
    const base = chainDateType.value === 'week' ? 1 : chainDateType.value === 'month' ? 2 : 3
    return [
      { province:'浙江',num:120*base },
      { province:'广东',num:98*base },
      { province:'四川',num:85*base },
      { province:'江苏',num:72*base },
      { province:'河南',num:60*base }
    ]
  }
}

const renderAllCharts = async () => {
  if (!checkLoginExpire()) return
  const stock = await getStockTopN()
  kcBarChartInstance = new Chart(kcBarChart.value, {
    type: 'bar',
    data: {
      labels: stock.map(i => i.name),
      datasets: [
        {
          label: '库存数量',
          data: stock.map(i => i.stockNum),
          backgroundColor: ['#42a5f5', '#66bb6a', '#ffa726', '#ef5350', '#9c27b0'],
          borderRadius: 4,
          stack: 'stacked'
        },
        {
          label: '销售数量',
          data: stock.map(i => i.saleNum || 0),
          backgroundColor: '#b0b0b0',
          borderRadius: 4,
          stack: 'stacked'
        }
      ]
    },
    options: {
      indexAxis: 'y',
      responsive: true,
      maintainAspectRatio: false,
      plugins: {
        legend: { display: false },
        tooltip: {
          callbacks: {
            title: function(context) {
              const index = context[0].dataIndex
              return stock[index].province
            },
            label: function(context) {
              const index = context.dataIndex
              const item = stock[index]
              return [
                `进货数量：${item.purchaseNum || 0} 盒`,
                `销售数量：${item.saleNum || 0} 盒`,
                `库存数量：${item.stockNum} 盒`,
              ]
            }
          }
        }
      },
      onClick: (_, els) => {
        if (els.length) {
          const index = els[0].index
          const province = stock[index].province || stock[index].name
          openStockModal(province)
        }
      },
      scales: {
        x: { stacked: true },
        y: {
          stacked: true,
          ticks: {
            callback: function(value) {
              const label = this.chart.data.labels[value] || ''
              return label.length > 4 ? label.substring(0, 4) + '...' : label
            }
          }
        }
      }
    }
  })

  renderTerminalChart()
  renderCrossChart()
  renderChainChart()

}

onMounted(() => {
  if (!checkLoginExpire()) {
    logout()
    return
  }

  checkTimer = setInterval(() => {
    if (!checkLoginExpire()) {
      logout()
    }
  }, 5 * 60 * 1000)

  initAll()
})

onUnmounted(() => {
  if (checkTimer) clearInterval(checkTimer)
  checkTimer = null
})


// 导出进销存排行榜图表数据
const exportStockChartData = () => {
  if (!checkLoginExpire()) return
  const params = new URLSearchParams()
  params.append('dataSource', dataSourceType.value)
  window.open(`${BASE_URL}/dashboard/business/stock/topn/export?${params.toString()}`)
}

// 导出终端铺货排行榜图表数据
const exportTerminalChartData = () => {
  if (!checkLoginExpire()) return
  const params = new URLSearchParams()
  params.append('dataType', terminalType.value)
  params.append('dateType', terminalDateType.value)
  params.append('dataSource', dataSourceType.value)
  window.open(`${BASE_URL}/dashboard/business/terminalsale/topn/export?${params.toString()}`)
}
</script>

<style scoped>
* { margin: 0; padding: 0; box-sizing: border-box; font-family: "Microsoft YaHei", sans-serif; }
.dashboard-container { display: flex; min-height: 100vh; background: #f5f7fa; }
.sidebar { width: 240px; background: #2a3b56; color: white; padding: 20px 0; position: fixed; height: 200vh; }
.sidebar h2 { text-align: center; margin-bottom: 30px; font-size: 18px; }
.sidebar ul { list-style: none; }
.sidebar li { padding: 14px 25px; cursor: pointer; transition: 0.3s; }
.sidebar li:hover,.sidebar li.active { background: #394c6e; border-left: 4px solid #42a5f5; }
.sidebar li i { margin-right: 10px; width: 20px; text-align: center; }
.main-content { flex: 1; margin-left: 240px; padding: 25px; }
.top-bar { background: white; padding: 15px 20px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.05); margin-bottom: 25px; display: flex; justify-content: space-between; align-items: center; }
.user-info { display: flex; align-items: center; gap: 12px; }
.role-badge { padding: 2px 6px; border-radius: 4px; font-size: 12px; color: #fff; }
.role-badge.manager { background: #ef5350; }
.logout-btn { color: #42a5f5; cursor: pointer; padding: 4px 8px; border-radius: 4px; }
.logout-btn:hover { background: #eef5ff; }
.search-group { background: #fff; padding: 20px; border-radius: 8px; margin-bottom: 20px; box-shadow: 0 2px 6px rgba(0,0,0,0.05); display: flex; flex-wrap: wrap; gap: 15px; align-items: center; }
.search-item { display: flex; align-items: center; gap: 6px; }
.search-item label { font-size: 14px; color: #666; width: 80px; }
.search-item input,.search-item select { padding: 6px 10px; border: 1px solid #ddd; border-radius: 4px; outline: none; }
.search-btn-group { display: flex; gap: 10px; margin-left: auto; }
.search-btn { background: #42a5f5; color: #fff; border: none; padding: 7px 18px; border-radius: 4px; cursor: pointer; }
.reset-btn { background: #999; color: #fff; border: none; padding: 7px 18px; border-radius: 4px; cursor: pointer; }
.stat-cards { display: grid; grid-template-columns: repeat(3,1fr); gap: 20px; margin-bottom: 25px; }
.card { background: white; padding: 22px; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,0.05); display: flex; align-items: center; gap: 18px; position: relative; }
.card-icon { width: 50px; height: 50px; border-radius: 8px; display: flex; align-items: center; justify-content: center; font-size: 22px; color: white; }
.card-blue { background: #42a5f5; }
.card-green { background: #66bb6a; }
.card-red { background: #ef5350; }
.card-yellow { background: #FFA500; }
.card-info p { color: #888; font-size: 13px; margin-bottom: 4px; }
.card-info h3 { font-size: 24px; font-weight: bold; }
.card-info h3.link { color: #42a5f5; text-decoration: underline; cursor: pointer; }
.card-tooltip { position: absolute; bottom: 100%; left: 50%; transform: translateX(-50%); background: #333; color: #fff; padding: 8px 12px; border-radius: 6px; font-size: 12px; white-space: pre-line; z-index: 99; opacity: 0; visibility: hidden; transition: 0.3s; margin-bottom: 8px; }
.card:hover .card-tooltip { opacity: 1; visibility: visible; }

.charts-wrapper { margin-bottom: 25px; }
.global-switch {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 15px;
  padding: 10px 15px;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.05);
}
.global-switch span { font-size: 14px; color: #666; }
.global-switch .switch-btn {
  padding: 6px 14px;
  border: 1px solid #ddd;
  background: #fff;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s;
}
.global-switch .switch-btn.active {
  background: #42a5f5;
  color: #fff;
  border-color: #42a5f5;
}

.charts { display: grid; grid-template-columns: repeat(2,1fr); gap: 20px; margin-bottom: 25px; }
.chart-box { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 6 rgba(0,0,0,0.05); }
.chart-box h3 { font-size: 16px; margin-bottom: 15px; color: #555; }
.chart-container { height: 650px !important; overflow: hidden !important; }
.chart-switch { display: flex; border: 1px solid #ddd; border-radius: 4px; overflow: hidden; }
.switch-btn { border: none; padding: 4px 10px; background: #fff; cursor: pointer; font-size: 12px; }
.switch-btn.active { background: #42a5f5; color: #fff; }
.task-box { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 6px rgba(0,0,0,0.05); }
.task-box h3 { font-size: 16px; margin-bottom: 15px; color: #555; }

.task-item {
  padding: 12px 10px;
  border-bottom: 1px solid #f0f0f0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.task-main {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.task-title {
  font-weight: 500;
  color: #333;
}
.task-info {
  font-size: 12px;
  color: #888;
  display: flex;
  gap: 12px;
}

.task-status { padding: 4px 8px; border-radius: 4px; font-size: 12px; color: white; }
.status-wait { background: #ffa726; }
.status-doing { background: #42a5f5; }
.status-done { background: #66bb6a; }
.table-box { background: #fff; border-radius: 8px; padding: 20px; box-shadow: 0 2px 6px rgba(0,0,0,0.05); width: 100%; overflow-x: auto; }
.detail-table { width: 100%; border-collapse: collapse; white-space: nowrap; }
.detail-table th,.detail-table td { padding: 12px 10px; text-align: center; border-bottom: 1px solid #eee; max-width: 120px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.detail-table th { background: #f8f9fa; font-weight: bold; color: #333; }
.empty { padding: 40px 0; text-align: center; color: #999; }
.pagination { margin-top: 15px; display: flex; align-items: center; justify-content: flex-end; gap: 8px; }
.pagination button { padding: 6px 12px; border: 1px solid #ddd; background: #fff; border-radius: 4px; cursor: pointer; }
.pagination button:disabled { opacity: 0.5; cursor: not-allowed; }
.table-toolbar { display: flex; gap: 10px; margin-bottom: 15px; }
.btn-add { background: #42a5f5; color: #fff; border: none; padding: 7px 14px; border-radius: 4px; cursor: pointer; }
.btn-export { background: #66bb6a; color: #fff; border: none; padding: 7px 14px; border-radius: 4px; cursor: pointer; }
.btn-edit { background: #ffa726; color: #fff; border: none; padding: 4px 8px; border-radius: 4px; font-size: 12px; margin-right: 6px; cursor: pointer; }
.btn-del { background: #ef5350; color: #fff; border: none; padding: 4px 8px; border-radius: 4px; font-size: 12px; cursor: pointer; }
.ledger-tabs{display:flex;background:#fff;border-radius:8px 8px 0 0;margin-bottom:15px;box-shadow:0 2px 6px rgba(0,0,0,0.05)}
.tab-item{padding:12px 25px;cursor:pointer;font-size:14px;color:#666}
.tab-item.active{color:#42a5f5;border-bottom:2px solid #42a5f5;font-weight:bold}
.modal-mask{position:fixed;top:0;left:0;right:0;bottom:0;background:rgba(0,0,0,0.4);display:flex;align-items:center;justify-content:center;z-index:9999}
.modal-box{background:#fff;width:500px;border-radius:8px;overflow:hidden}
.modal-header{padding:15px 20px;background:#f8f9fa;display:flex;justify-content:space-between;align-items:center}
.modal-header .close{font-size:20px;cursor:pointer;color:#666}
.modal-body{padding:20px;max-height:400px;overflow-y:auto}
.form-item{margin-bottom:15px}
.form-item label{display:block;margin-bottom:6px;color:#333;font-size:14px}
.form-item input,.form-item select{width:100%;padding:8px 10px;border:1px solid #ddd;border-radius:4px;outline:none}
.modal-footer{padding:15px 20px;text-align:right;border-top:1px solid #eee}
.btn-cancel{background:#999;color:#fff;border:none;padding:7px 16px;border-radius:4px;margin-right:10px;cursor:pointer}
.btn-save{background:#42a5f5;color:#fff;border:none;padding:7px 16px;border-radius:4px;cursor:pointer}
.maintenance-box { background: white; padding: 80px 20px; border-radius: 8px; text-align: center; color: #666; margin-top: 30px; }
.maintenance-box i { font-size: 70px; color: #ffa726; margin-bottom: 20px; }

/* 开发中占位样式 */
.dev-placeholder {
  background: #fff;
  padding: 60px 20px;
  border-radius: 8px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.05);
  text-align: center;
  color: #666;
}
.dev-placeholder i {
  font-size: 50px;
  color: #ffa726;
  margin-bottom: 15px;
}

@media (max-width: 1200px) {
  .charts { grid-template-columns: 1fr; }
  .stat-cards { grid-template-columns: repeat(2,1fr); }
}
.sortable-header {
  cursor: pointer;
  user-select: none;
  position: relative;
  padding-right: 18px;
}
.sortable-header:hover {
  background: #e8f4ff;
  color: #1976d2;
}

.sort-icons {
  display: inline-flex;
  flex-direction: column;
  align-items: center;
  margin-left: 6px;
  vertical-align: middle;
}

.arrow {
  width: 0;
  height: 0;
  border-left: 4px solid transparent;
  border-right: 4px solid transparent;
  display: block;
  opacity: 0.3;
  transition: all 0.2s ease;
}
.arrow.up {
  border-bottom: 6px solid #999;
  margin-bottom: 2px;
}
.arrow.down {
  border-top: 6px solid #999;
}

.arrow.active {
  opacity: 1;
}
.arrow.up.active {
  border-bottom-color: #1976d2;
}
.arrow.down.active {
  border-top-color: #1976d2;
}
.btn-export-chart {
  background: #66bb6a;
  color: #fff;
  border: none;
  padding: 5px 10px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 13px;
}

.dashboard-container {
    transform:scale(0.85);
    transform-origin:left top;
    width:117.65%;
}


.sidebar{
    width:220px;
    height:100%;
    overflow-y:auto;
    flex-shrink:0;
}


.main-content{
    flex:1;
    height:100%;
    overflow:auto;
}
</style>