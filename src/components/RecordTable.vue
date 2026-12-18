<script setup>
// Sortable record table used by list views, related lists and search results.
import { ref, computed } from 'vue'
import Icon from './Icon.vue'
import FieldValue from './FieldValue.vue'
import RowActions from './RowActions.vue'
import { OBJECTS, fieldDef, recordName, taskDueAt, followUp, FOLLOW_UP_RANK } from '../meta/objects.js'
import { nameOf, updateRecord, toast } from '../store.js'

const props = defineProps({
  object: String,
  records: Array,
  columns: Array,
  showIndex: { type: Boolean, default: true },
  actions: { type: Boolean, default: true },
  sort: Object, // optional v-model:sort { key, dir }
})
const emit = defineEmits(['edit', 'delete', 'update:sort'])

const localSort = ref({ key: null, dir: 1 })
const sortState = computed(() => props.sort || localSort.value)

function sortValue(r, key) {
  const def = fieldDef(props.object, key)
  if (!def) return r[key]
  if (def.type === 'name') return recordName(props.object, r).toLowerCase()
  if (def.type === 'lookup') return nameOf(def.object, r[key]).toLowerCase()
  if (def.type === 'related') return r.relatedId ? nameOf(r.relatedType, r.relatedId).toLowerCase() : ''
  if (props.object === 'tasks' && key === 'dueDate') return r.dueDate ? taskDueAt(r) : null
  if (def.ordered) { const i = def.options.indexOf(r[key]); return i < 0 ? null : i }
  if (def.type === 'followUp') { // most urgent first, then earliest due; nothing to flag sorts last
    const f = followUp(r)
    return f ? FOLLOW_UP_RANK[f.key] * 1e14 + (f.task?.dueDate ? taskDueAt(f.task) : 0) : null
  }
  const v = r[key]
  return typeof v === 'string' ? v.toLowerCase() : v
}

const sorted = computed(() => {
  const { key, dir } = sortState.value
  if (!key) return props.records
  return [...props.records].sort((a, b) => {
    const va = sortValue(a, key), vb = sortValue(b, key)
    if (va == null || va === '') return 1
    if (vb == null || vb === '') return -1
    return va < vb ? -dir : va > vb ? dir : 0
  })
})

function toggleSort(key) {
  const s = sortState.value
  const next = { key, dir: s.key === key ? -s.dir : 1 }
  if (props.sort) emit('update:sort', next)
  else localSort.value = next
}

// Optional per-object row colour (lead rating), passed to the row as CSS variables.
const toneOf = (r) => OBJECTS[props.object]?.rowTone?.(r)
const badgeOf = (r) => { const f = OBJECTS[props.object]?.nameBadge; return f && r[f] ? f : null }
const toneStyle = (t) => t && { '--row-tint': t.tint, '--row-tint-hover': t.hover, '--row-edge': t.edge }

const isNum = (key) => ['currency', 'percent', 'number'].includes(fieldDef(props.object, key)?.type)

async function toggleComplete(r) {
  const done = r.status !== 'Completed'
  await updateRecord('tasks', r.id, { status: done ? 'Completed' : 'Not Started' })
  if (done) toast(`Task "${r.subject}" was completed.`)
}
</script>

<template>
  <div class="table-wrap">
    <table class="table cards">
      <thead>
        <tr>
          <th v-if="showIndex" class="col-index" />
          <th v-if="object === 'tasks'" class="col-check"><span class="sr">Done</span></th>
          <th v-for="c in columns" :key="c" class="sortable" :class="{ num: isNum(c) }" @click="toggleSort(c)">
            {{ fieldDef(object, c)?.label }}
            <Icon v-if="sortState.key === c" name="down" :size="12"
              :style="{ transform: sortState.dir === 1 ? 'rotate(180deg)' : '' }" />
          </th>
          <th v-if="actions" class="col-action" />
        </tr>
      </thead>
      <tbody>
        <tr v-for="(r, i) in sorted" :key="r.id" :class="{ toned: toneOf(r) }" :style="toneStyle(toneOf(r))">
          <td v-if="showIndex" class="col-index">{{ i + 1 }}</td>
          <td v-if="object === 'tasks'" class="col-check">
            <input type="checkbox" :checked="r.status === 'Completed'" :aria-label="'Complete ' + r.subject" @change="toggleComplete(r)" />
          </td>
          <td v-for="(c, ci) in columns" :key="c" class="truncate" :data-label="ci ? fieldDef(object, c)?.label : null"
            :class="{ num: isNum(c), primary: ci === 0, done: object === 'tasks' && ci === 0 && r.status === 'Completed' }">
            <FieldValue :object="object" :record="r" :field="c" :link="ci === 0" />
            <span v-if="ci === 0 && badgeOf(r)" class="name-badge"><FieldValue :object="object" :record="r" :field="badgeOf(r)" /></span>
          </td>
          <td v-if="actions" class="col-action">
            <RowActions @edit="emit('edit', r)" @delete="emit('delete', r)" />
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.sr { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0 0 0 0); }
.done :deep(a) { text-decoration: line-through; color: var(--text-weak); }
.name-badge { margin-left: 8px; }
.toned td { background: var(--row-tint); }
.toned:hover td { background: var(--row-tint-hover); }
.toned td:first-child { box-shadow: inset 4px 0 0 var(--row-edge); }
@media (max-width: 640px) {
  .toned { background: var(--row-tint); box-shadow: inset 4px 0 0 var(--row-edge); }
  .toned td, .toned:hover td { background: none; box-shadow: none; }
}
</style>
