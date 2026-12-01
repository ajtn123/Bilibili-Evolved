<template>
  <section class="dashboard-home-ai" aria-label="AI 助手">
    <VEmpty v-if="!providers.length">
      请先在 Bilibili Evolved 的「AI 模型配置」中添加一个支持对话的模型。
    </VEmpty>
    <template v-else>
      <div ref="messageLog" class="dashboard-home-ai-log" role="log" aria-label="对话记录">
        <div v-for="(turn, index) in turns" :key="index" class="dashboard-home-ai-turn">
          <div class="dashboard-home-ai-message is-user">
            <strong>我</strong>
            <p>{{ turn.prompt }}</p>
          </div>
          <template v-for="(step, stepIndex) in turn.steps">
            <div
              v-if="step.status !== 'pending'"
              :key="stepIndex"
              class="dashboard-home-ai-message"
            >
              <strong
                >{{ requestLabels[step.status] }}{{ step.automatic ? ' · 自动批准' : '' }}</strong
              >
              <p>
                <code>{{ step.method }} {{ step.url }}</code>
              </p>
              <details v-if="step.result">
                <summary>
                  HTTP {{ step.result.status }}{{ step.result.truncated ? '（正文已截断）' : '' }}
                </summary>
                <pre v-if="step.result.body !== undefined">{{
                  formatResponseBody(step.result.body)
                }}</pre>
                <p v-else>响应正文为空。</p>
              </details>
            </div>
          </template>
          <div v-if="turn.reply" class="dashboard-home-ai-reply">
            <strong>{{ turn.modelName }}</strong>
            <div
              v-if="turn.replyHtml !== undefined"
              class="dashboard-home-ai-markdown"
              v-html="turn.replyHtml"
            />
            <p v-else class="dashboard-home-ai-plain">{{ turn.reply }}</p>
            <div
              v-if="turn.cards.length"
              class="dashboard-home-ai-cards"
              role="region"
              aria-label="回复中的卡片"
              tabindex="0"
            >
              <ul role="list">
                <CardGridItem v-for="(card, cardIndex) in turn.cards" :key="cardIndex">
                  <ContentCard :data="card" />
                </CardGridItem>
              </ul>
            </div>
          </div>
          <p v-if="turn.cancelled" class="dashboard-home-ai-feedback">已取消本轮对话。</p>
        </div>
      </div>
      <div ref="composer" class="dashboard-home-ai-composer">
        <p class="dashboard-home-ai-feedback" role="status">{{ agentStatus }}</p>
        <div v-if="pendingRequest" class="dashboard-home-ai-message">
          <p>
            <code>{{ pendingRequest.method }} {{ pendingRequest.url }}</code>
          </p>
          <p>请求会使用你的 B 站登录状态。批准后，响应内容（可能包含账号资料）会发送给所选模型。</p>
          <div class="dashboard-home-ai-actions">
            <VButton @click="reviewRequest(true)">批准请求</VButton>
            <VButton @click="reviewRequest(false)">拒绝请求</VButton>
          </div>
        </div>
        <p v-if="approvalMode !== 'manual' && !pendingRequest" class="dashboard-home-ai-feedback">
          自动批准的请求会使用你的 B 站登录状态，响应内容（可能包含账号资料）会发送给所选模型。
        </p>
        <p v-if="agentError" class="dashboard-home-ai-feedback" role="alert">{{ agentError }}</p>
        <TextArea
          ref="messageInput"
          v-model="draft"
          :readonly="Boolean(agentStatus)"
          aria-label="消息"
          placeholder="输入消息"
          @keydown.enter="sendOnEnter"
        />
        <div class="dashboard-home-ai-actions">
          <label for="dashboard-home-ai-provider">模型</label>
          <select
            id="dashboard-home-ai-provider"
            v-model="providerId"
            :disabled="Boolean(agentStatus)"
          >
            <option v-for="provider in providers" :key="provider.id" :value="provider.id">
              {{ provider.displayName }}
            </option>
          </select>
          <label for="dashboard-home-ai-approval">请求审批</label>
          <select id="dashboard-home-ai-approval" v-model="approvalMode">
            <option value="manual">手动批准</option>
            <option value="get">自动批准 GET</option>
            <option value="all">自动批准全部</option>
          </select>
          <VButton :disabled="!turns.length || Boolean(agentStatus)" @click="clearConversation">
            清空对话
          </VButton>
          <VButton v-if="agentStatus" class="dashboard-home-ai-submit" @click="cancel">
            取消本轮
          </VButton>
          <VButton
            v-else
            type="primary"
            class="dashboard-home-ai-submit"
            :disabled="!canSend"
            @click="send"
          >
            <VIcon icon="mdi-send-outline" :size="16" aria-hidden="true" />
            发送
          </VButton>
        </div>
      </div>
    </template>
  </section>
</template>

<script setup lang="ts">
import { computed, nextTick, onBeforeUnmount, ref, watch } from 'vue'
import { getAIProviders } from '@/core/ai'
import { TextArea, VButton, VEmpty, VIcon } from '@/ui'
import CardGridItem from '../../../components/style/home-redesign/dashboard/shared/cards/CardGridItem.vue'
import ContentCard from '../../../components/style/home-redesign/dashboard/shared/cards/ContentCard.vue'
import type { ToolResult } from './bilibili-tools'
import {
  agentError,
  agentStatus,
  approvalMode,
  askAgent,
  cancelAgent,
  clearConversation,
  draft,
  pendingRequest,
  providerId,
  reviewRequest,
  turns,
} from './agent'

const providers = computed(() =>
  getAIProviders().filter(({ id }) => !id.startsWith('Index-Translate-')),
)
const activeProvider = computed(() => providers.value.find(({ id }) => id === providerId.value))
const canSend = computed(() =>
  Boolean(activeProvider.value && draft.value.trim() && !agentStatus.value),
)
const messageLog = ref<HTMLElement>()
const composer = ref<HTMLElement>()
const messageInput = ref<{ focus(): void }>()
const requestLabels = {
  running: '正在请求',
  rejected: '已拒绝请求',
  done: '接口响应',
  failed: '请求失败',
  cancelled: '已取消请求',
}

watch(
  providers,
  list => {
    if (!list.some(({ id }) => id === providerId.value)) {
      providerId.value = list[0]?.id ?? ''
    }
  },
  { immediate: true },
)

const formatResponseBody = (body: ToolResult['body']) =>
  typeof body === 'string' && body !== '' ? body : JSON.stringify(body, null, 2)

const scrollToLatest = async (force = false) => {
  const log = messageLog.value
  const footer = composer.value
  if (
    !log ||
    !footer ||
    (!force && log.getBoundingClientRect().bottom > footer.getBoundingClientRect().top)
  ) {
    return
  }
  await nextTick()
  if (log.isConnected) {
    const offset = log.getBoundingClientRect().bottom - footer.getBoundingClientRect().top
    if (offset > 0) {
      window.scrollBy({ top: offset, behavior: 'instant' })
    }
  }
}

watch(agentStatus, () => scrollToLatest())

onBeforeUnmount(() => {
  approvalMode.value = 'manual'
})

const send = () => {
  if (canSend.value) {
    askAgent(activeProvider.value)
    scrollToLatest(true)
  }
}

const cancel = async () => {
  cancelAgent()
  await nextTick()
  messageInput.value?.focus()
}

const sendOnEnter = (event: KeyboardEvent) => {
  if (event.shiftKey || event.isComposing || event.keyCode === 229) {
    return
  }
  event.preventDefault()
  send()
}
</script>

<style lang="scss" src="./agent.scss"></style>
