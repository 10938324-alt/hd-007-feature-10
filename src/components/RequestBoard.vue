<script setup>
import { computed, ref, watch } from 'vue'
import { CheckCircle2, CircleDollarSign, Search, Star, Trophy, X } from 'lucide-vue-next'
import { requestStatuses, serviceTypes } from '../constants/serviceCatalog'
import BidForm from './BidForm.vue'
import ReviewForm from './ReviewForm.vue'

const STORAGE_KEY = 'neighbor-service-bid-board:filters'

const props = defineProps({
  requests: {
    type: Array,
    required: true
  },
  providers: {
    type: Array,
    required: true
  },
  reviews: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['bid', 'accept-bid', 'complete', 'review'])

function loadFilters() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY)
    if (!raw) return { searchText: '', statusFilter: 'all', typeFilters: [] }
    const saved = JSON.parse(raw)
    return {
      searchText: saved.searchText || '',
      statusFilter: saved.statusFilter || 'all',
      typeFilters: Array.isArray(saved.typeFilters) ? saved.typeFilters : []
    }
  } catch (error) {
    console.warn('Failed to read filter state.', error)
    return { searchText: '', statusFilter: 'all', typeFilters: [] }
  }
}

function saveFilters() {
  try {
    localStorage.setItem(
      STORAGE_KEY,
      JSON.stringify({
        searchText: searchText.value,
        statusFilter: statusFilter.value,
        typeFilters: typeFilters.value
      })
    )
  } catch (error) {
    console.warn('Failed to save filter state.', error)
  }
}

const savedFilters = loadFilters()
const searchText = ref(savedFilters.searchText)
const statusFilter = ref(savedFilters.statusFilter)
const typeFilters = ref(savedFilters.typeFilters)

function toggleTypeFilter(type) {
  const index = typeFilters.value.indexOf(type)
  if (index > -1) {
    typeFilters.value.splice(index, 1)
  } else {
    typeFilters.value.push(type)
  }
}

function clearTypeFilters() {
  typeFilters.value = []
}

watch([searchText, statusFilter, typeFilters], saveFilters, { deep: true })

const hasActiveFilters = computed(() => {
  return searchText.value.trim() !== '' || statusFilter.value !== 'all' || typeFilters.value.length > 0
})

const filteredRequests = computed(() => {
  const keyword = searchText.value.trim()
  return props.requests.filter((request) => {
    const matchedType = typeFilters.value.length === 0 || typeFilters.value.includes(request.type)
    const matchedStatus = statusFilter.value === 'all' || request.status === statusFilter.value
    const matchedKeyword =
      !keyword ||
      [request.type, request.description, request.area, request.budget, request.ownerName].some((field) =>
        String(field || '').includes(keyword)
      )
    return matchedType && matchedStatus && matchedKeyword
  })
})

function selectedBid(request) {
  return request.bids.find((bid) => bid.id === request.selectedBidId)
}

function hasReview(request, authorType, targetType) {
  return props.reviews.some(
    (review) => review.requestId === request.id && review.authorType === authorType && review.targetType === targetType
  )
}
</script>

<template>
  <div class="board-column">
    <div class="board-tools">
      <label class="search-box">
        <Search :size="18" />
        <input v-model.trim="searchText" placeholder="搜索类型、小区、预算或描述" />
      </label>
      <select v-model="statusFilter">
        <option value="all">全部状态</option>
        <option v-for="(label, value) in requestStatuses" :key="value" :value="value">{{ label }}</option>
      </select>
    </div>

    <fieldset class="filter-chips">
      <legend>服务类型</legend>
      <div class="chip-grid">
        <button
          v-for="type in serviceTypes"
          :key="type"
          :class="['choice-chip', { active: typeFilters.includes(type) }]"
          type="button"
          @click="toggleTypeFilter(type)"
        >
          {{ type }}
        </button>
        <button
          v-if="typeFilters.length > 0"
          class="choice-chip clear-chip"
          type="button"
          @click="clearTypeFilters"
        >
          <X :size="14" />
          清除
        </button>
      </div>
    </fieldset>

    <article v-for="request in filteredRequests" :key="request.id" class="request-card">
      <header>
        <div>
          <span class="type-badge">{{ request.type }}</span>
          <h3>{{ request.area }}</h3>
        </div>
        <span :class="['status-pill', request.status]">{{ requestStatuses[request.status] }}</span>
      </header>

      <p class="description">{{ request.description }}</p>

      <dl class="meta-grid">
        <div>
          <dt>期望时间</dt>
          <dd>{{ request.expectedTime }}</dd>
        </div>
        <div>
          <dt>预算</dt>
          <dd>{{ request.budget }}</dd>
        </div>
        <div>
          <dt>需求方</dt>
          <dd>{{ request.ownerName }}</dd>
        </div>
        <div>
          <dt>联系方式</dt>
          <dd>{{ request.contact }}</dd>
        </div>
      </dl>

      <BidForm
        v-if="!['matched', 'completed'].includes(request.status)"
        :providers="providers"
        :request-id="request.id"
        @submit="emit('bid', $event)"
      />

      <section class="bid-list">
        <div class="subheading">
          <CircleDollarSign :size="18" />
          <strong>报价列表</strong>
          <span>{{ request.bids.length }} 条</span>
        </div>

        <div v-if="!request.bids.length" class="empty-state">还没有服务者报价。</div>

        <article v-for="bid in request.bids" :key="bid.id" :class="['bid-item', { selected: bid.id === request.selectedBidId }]">
          <div>
            <strong>{{ bid.provider?.name || '未知服务者' }}</strong>
            <span>{{ bid.provider?.priceGuide }}</span>
          </div>
          <p>{{ bid.promise }}</p>
          <div class="bid-action-row">
            <b>{{ bid.amount }}</b>
            <button
              v-if="!request.selectedBidId"
              class="secondary-button compact"
              type="button"
              @click="emit('accept-bid', request.id, bid.id)"
            >
              <Trophy :size="16" />
              选 TA 成交
            </button>
          </div>
        </article>
      </section>

      <section v-if="request.selectedBidId" class="deal-panel">
        <div>
          <CheckCircle2 :size="20" />
          <span>已选择 {{ selectedBid(request)?.provider?.name }}，报价 {{ selectedBid(request)?.amount }}</span>
        </div>
        <button
          v-if="request.status === 'matched'"
          class="primary-button compact"
          type="button"
          @click="emit('complete', request.id)"
        >
          标记已完成
        </button>
      </section>

      <section v-if="request.status === 'completed' && selectedBid(request)" class="review-grid">
        <ReviewForm
          v-if="!hasReview(request, 'requester', 'provider')"
          title="需求方评价服务方"
          author-type="requester"
          target-type="provider"
          :request-id="request.id"
          :target-id="selectedBid(request).providerId"
          @submit="emit('review', $event)"
        />
        <ReviewForm
          v-if="!hasReview(request, 'provider', 'requester')"
          title="服务方反评需求方"
          author-type="provider"
          target-type="requester"
          :request-id="request.id"
          :target-id="request.id"
          @submit="emit('review', $event)"
        />
        <div v-if="hasReview(request, 'requester', 'provider') && hasReview(request, 'provider', 'requester')" class="review-done">
          <Star :size="18" />
          双方评价已完成
        </div>
      </section>
    </article>

    <div v-if="!filteredRequests.length" :class="['empty-state', 'large', { 'filtered-empty': hasActiveFilters }]">
      <template v-if="hasActiveFilters">
        <p class="empty-title">暂无符合条件的需求</p>
        <p class="empty-desc">当前筛选条件下没有找到需求，试试调整筛选条件或清除筛选。</p>
      </template>
      <template v-else>
        <p class="empty-title">还没有发布任何需求</p>
        <p class="empty-desc">点击左侧「发布服务需求」填写信息，周边服务者将为您竞价。</p>
      </template>
    </div>
  </div>
</template>
