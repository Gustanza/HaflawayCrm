<script setup>
// A lead's follow-up state at a glance: its most urgent open task as a coloured tag, or why there is none.
import { computed } from 'vue'
import { followUp } from '../meta/objects.js'
import { date, time, dueLabel, timeAgo, todayISO } from '../format.js'

const props = defineProps({ lead: Object })
const f = computed(() => followUp(props.lead))

const DAY = 86400000
const daysLate = (iso) => Math.round((new Date(todayISO() + 'T00:00:00') - new Date(iso + 'T00:00:00')) / DAY)
const weekday = (iso) => new Date(iso + 'T00:00:00').toLocaleDateString(undefined, { weekday: 'short' })
const shortDate = (iso) => new Date(iso + 'T00:00:00').toLocaleDateString(undefined, { month: 'short', day: 'numeric' })

const label = computed(() => {
  const x = f.value
  const t = x?.task
  switch (x?.key) {
    case 'overdue': { const d = daysLate(t.dueDate); return d > 0 ? `Overdue ${d}d` : `Overdue · ${time(t.dueTime)}` }
    case 'today': return t.dueTime ? `Today · ${time(t.dueTime)}` : 'Today'
    case 'soon': return dueLabel({ dueDate: t.dueDate }) === 'Tomorrow' ? 'Tomorrow' : weekday(t.dueDate)
    case 'scheduled': return shortDate(t.dueDate)
    case 'needsStep': return 'Needs next step'
    case 'leftover': return 'Leftover task'
    default: return ''
  }
})

const why = computed(() => {
  const x = f.value
  if (x?.key !== 'needsStep') return x?.task ? `${x.task.subject} — due ${dueLabel(x.task) || 'no date'}` : ''
  if (x.reason === 'undated') return `"${x.task.subject}" has no due date, so it can never go overdue. Give it one.`
  if (x.reason === 'stopped') return `Follow-up stopped: last task finished ${timeAgo(x.since).toLowerCase()} and nothing is planned.`
  return 'Never actioned: no task has been created for this lead.'
})
const detail = computed(() => {
  const x = f.value
  if (x?.task) return x.task.subject
  return x?.reason === 'stopped' ? `last done ${timeAgo(x.since).toLowerCase()}` : x?.reason === 'never' ? 'no task yet' : ''
})
</script>

<template>
  <span v-if="f" class="follow-up" :title="why">
    <RouterLink v-if="f.task" :to="`/o/tasks/${f.task.id}`" class="tag" :class="f.key">{{ label }}</RouterLink>
    <span v-else class="tag" :class="f.key">{{ label }}</span>
    <span v-if="detail" class="detail">{{ detail }}</span>
    <span v-if="f.more" class="more">+{{ f.more }}</span>
  </span>
</template>

<style scoped>
.follow-up { display: inline-flex; align-items: center; gap: 6px; min-width: 0; max-width: 100%; vertical-align: middle; }
.tag {
  flex-shrink: 0; padding: 1px 8px; border-radius: 10px; font-size: 12px; font-weight: 700; line-height: 18px; white-space: nowrap;
  border: 1px solid transparent;
}
a.tag:hover { text-decoration: none; filter: brightness(.95); }
.overdue { background: #fddde3; color: #8e030f; }
.today { background: #ffe1c9; color: #8c3a00; }
.soon { background: #fef1c7; color: #6b4700; }
.scheduled { background: #d8e6fe; color: var(--brand-dark); }
.needsStep { background: #fff8ee; color: #8c4b02; border: 1px dashed #dd7a01; }
.leftover { background: #ecebea; color: var(--text-weak); }
.detail { min-width: 0; max-width: 140px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; color: var(--text-weak); font-size: 12px; }
.more { flex-shrink: 0; color: var(--text-weak); font-size: 12px; }
</style>
