<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useApp } from '../stores/app'
import DateSheet, { type WhenPick } from './DateSheet.vue'
import { hhmm } from '../lib/time'

/** Быстрый выбор даты задачи: свайп строки вправо и кнопка «Перенести…» в уведомлении */
const app = useApp()
const task = computed(() => app.data.tasks.find(t => t.id === app.postponeSheetId) ?? null)
const time = ref('')
watch(() => task.value?.id, () => { time.value = hhmm(task.value?.start_time ?? null) || '' }, { immediate: true })

async function pick(p: WhenPick) {
  const t = task.value; if (!t) return
  const id = t.id, evening = app.eveningReady ? { evening: p.evening } : {}
  const any = app.anytimeReady ? { anytime: !!p.anytime } : {}
  app.closePostponeSheet()
  if (p.date) {
    const to = await app.postponeTask(id, { date: p.date, time: time.value })
    if (to && p.evening !== !!app.data.tasks.find(x => x.id === id)?.evening) await app.updateTask(id, evening)
  } else {
    await app.updateTask(id, { status: p.someday || p.anytime ? 'planned' : 'inbox', due_date: null, start_time: null, remind_before_minutes: null, ...evening, ...any })
  }
}
/** Новое время из поля, если его меняли */
const changedTime = () => (time.value === (hhmm(task.value?.start_time ?? null) || '') ? null : time.value)
const timePatch = (v: string) => ({ start_time: v ? `${v}:00` : null, ...(v ? {} : { remind_before_minutes: null }) })
async function quick(kind: 'weekend' | 'nextweek') {
  const t = task.value; if (!t) return
  const v = changedTime()
  app.closePostponeSheet()
  if (await app.postponeTask(t.id, kind) && v !== null) await app.updateTask(t.id, timePatch(v))
}
/** Закрыли панель, поменяв только время: сохраняем его; у задачи без даты — на сегодня */
async function close() {
  const t = task.value; if (!t) return
  const v = changedTime()
  app.closePostponeSheet()
  if (v === null) return
  if (v && !t.due_date) await app.postponeTask(t.id, { date: app.today, time: v })
  else await app.updateTask(t.id, timePatch(v))
}
</script>

<template>
  <DateSheet v-if="task" :key="task.id" title="Когда" :subtitle="task.title" :date="task.due_date ?? ''" :evening="!!task.evening"
    :someday="task.status === 'planned' && !task.due_date && !task.anytime" :anytime="!!task.anytime" :can-anytime="app.anytimeReady" :can-evening="app.eveningReady" data-test="postpone-sheet" @pick="pick" @close="close">
    <div class="space-y-2 border-y border-line px-2 py-3">
      <div class="flex flex-wrap gap-2">
        <button type="button" class="chip py-1.5" data-test="postpone-weekend" @click="quick('weekend')">На выходные</button>
        <button type="button" class="chip py-1.5" data-test="postpone-nextweek" @click="quick('nextweek')">На следующую неделю</button>
      </div>
      <label class="flex items-center gap-2 text-xs text-mute">Время
        <input v-model="time" type="time" class="input !w-28 !px-2 !py-1.5 !text-sm" />
        </label>
    </div>
  </DateSheet>
</template>
