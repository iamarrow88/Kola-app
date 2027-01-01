<script setup lang="ts">
import { computed, ref } from 'vue'
import { useApp } from '../stores/app'
import { useBackdrop } from '../lib/backdrop'
import { vSwipeClose } from '../lib/swipeClose'
import { projectTasks } from '../lib/projectTasks'

/** Окно по нажатию на круг прогресса: выполнить все разовые задачи и/или отправить проект в архив */
const props = defineProps<{ projectId: string }>()
/** archive — проект пора архивировать; move — сначала выбрать, куда деть незавершённые задачи */
const emit = defineEmits<{ close: []; archive: []; move: [] }>()
const app = useApp()
const project = computed(() => app.projectById(props.projectId))
const open = computed(() => projectTasks(app.data.tasks, props.projectId).open)
const busy = ref(false)
const bd = useBackdrop(() => emit('close'))

async function completeAll(thenArchive: boolean) {
  busy.value = true
  for (const t of [...open.value]) {
    await app.updateTask(t.id, { status: 'done' })
    if (app.error) { busy.value = false; return }
  }
  busy.value = false
  if (thenArchive) emit('archive')
  else emit('close')
}
</script>

<template>
  <div v-if="project" class="fixed inset-0 z-40 flex items-end justify-center backdrop md:items-center" @pointerdown="bd.down" @click="bd.click">
    <div v-swipe-close="() => emit('close')" role="dialog" aria-label="Действия с проектом" class="safe-bottom w-full max-w-md space-y-2 rounded-t-3xl bg-card p-5 md:rounded-3xl" data-test="project-actions">
      <h2 class="break-words text-lg font-bold">{{ project.name }}</h2>
      <p class="pb-1 text-sm text-mute">{{ open.length ? `Незавершённых задач: ${open.length}` : 'Незавершённых задач нет.' }}</p>
      <template v-if="open.length">
        <button type="button" class="btn-primary w-full" :disabled="busy" data-test="complete-archive" @click="completeAll(true)">Выполнить все и в архив</button>
        <button type="button" class="btn-soft w-full" :disabled="busy" data-test="complete-all" @click="completeAll(false)">Только выполнить все</button>
        <button type="button" class="btn-soft w-full" :disabled="busy" data-test="archive-open" @click="emit('move')">В архив без выполнения</button>
      </template>
      <button v-else type="button" class="btn-primary w-full" :disabled="busy" data-test="archive-now" @click="emit('archive')">В архив</button>
      <button type="button" class="btn-ghost w-full" @click="emit('close')">Отмена</button>
    </div>
  </div>
</template>
