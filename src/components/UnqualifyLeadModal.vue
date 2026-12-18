<script setup>
// Close a lead as Unqualified: why it was lost, and tidy up its open tasks in the same step.
import { ref, computed } from 'vue'
import Modal from './Modal.vue'
import { store, updateRecord, logActivity, toast } from '../store.js'
import { UNQUALIFIED_REASONS } from '../meta/objects.js'

const props = defineProps({ lead: Object })
const emit = defineEmits(['close'])

const reason = ref('')
const note = ref('')
const closeTasks = ref(true)
const busy = ref(false)
const openTasks = computed(() => store.tasks.filter((t) => t.relatedType === 'leads' && t.relatedId === props.lead.id && t.status !== 'Completed'))

async function save() {
  if (!reason.value) return
  busy.value = true
  try {
    await updateRecord('leads', props.lead.id, { status: 'Unqualified', unqualifiedReason: reason.value })
    if (closeTasks.value) await Promise.all(openTasks.value.map((t) => updateRecord('tasks', t.id, { status: 'Completed' })))
    if (note.value.trim()) {
      await logActivity({ type: 'note', subject: `Unqualified: ${reason.value}`, body: note.value.trim(), relatedType: 'leads', relatedId: props.lead.id })
    }
    toast('Lead marked as unqualified.')
    emit('close')
  } catch (e) {
    toast(e.message, 'error')
  } finally {
    busy.value = false
  }
}
</script>

<template>
  <Modal small title="Mark Lead as Unqualified" @close="emit('close')">
    <div class="stack">
      <div class="form-element">
        <label for="uq-reason"><abbr class="required">*</abbr>Why is this lead lost?</label>
        <select id="uq-reason" v-model="reason" class="select">
          <option value="" disabled>Choose a reason</option>
          <option v-for="r in UNQUALIFIED_REASONS" :key="r">{{ r }}</option>
        </select>
      </div>
      <div class="form-element">
        <label for="uq-note">Note (optional)</label>
        <textarea id="uq-note" v-model="note" class="textarea" rows="2" placeholder="e.g. Booked a printer in Kariakoo" />
      </div>
      <label v-if="openTasks.length" class="row small">
        <input v-model="closeTasks" type="checkbox" />
        Also complete {{ openTasks.length === 1 ? 'its open task' : `its ${openTasks.length} open tasks` }}
        ({{ openTasks.map((t) => t.subject).join(', ') }})
      </label>
      <p class="muted small">You can reopen the lead later by picking a stage on its status bar.</p>
    </div>
    <template #footer>
      <button class="btn" @click="emit('close')">Cancel</button>
      <button class="btn btn-brand" :disabled="!reason || busy" @click="save">{{ busy ? 'Saving…' : 'Mark Unqualified' }}</button>
    </template>
  </Modal>
</template>
