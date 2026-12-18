<script setup>
// Write and send a custom SMS to the client on this lead, contact or job, any time (no stage needed).
// Pressing Send is the approval; it goes out from the HAFLAWAY sender ID and is logged on the timeline.
import { ref, computed } from 'vue'
import { getRecord, composeSms, toast } from '../store.js'
import { smsParts, normalizePhone, formatPhone, inQuietHours } from '../smsText.js'
import { dateTime } from '../format.js'

const props = defineProps({ object: String, recordId: String })

const record = computed(() => getRecord(props.object, props.recordId) || {})
// Same recipient the automatic messages use: the lead's phone, the contact's mobile, or the job's primary contact.
function defaultPhone() {
  const r = record.value
  if (props.object === 'leads') return r.phone
  if (props.object === 'contacts') return r.mobile || r.phone
  const c = getRecord('contacts', r.contactId)
  return c?.mobile || c?.phone || getRecord('accounts', r.accountId)?.phone || ''
}

const phone = ref(formatPhone(normalizePhone(defaultPhone())) || defaultPhone() || '')
const text = ref('')
const busy = ref(false)
const quietChoice = ref(false)
let requestId = crypto.randomUUID()

const parts = computed(() => smsParts(text.value))
const phoneOk = computed(() => !!normalizePhone(phone.value))
const canSend = computed(() => !busy.value && text.value.trim() && phoneOk.value)

function done() {
  text.value = ''
  requestId = crypto.randomUUID()
}

async function send(when) {
  if (!when && inQuietHours()) return (quietChoice.value = true)
  quietChoice.value = false
  busy.value = true
  try {
    const res = await composeSms({ requestId, relatedType: props.object, relatedId: props.recordId, content: text.value, phone: phone.value, when })
    toast(res.status === 'scheduled' ? `SMS scheduled for ${dateTime(res.scheduledFor)}.` : 'SMS sent.')
    done()
  } catch (e) {
    if (e.details?.reason === 'quiet-hours') quietChoice.value = true
    else if (e.code === 'functions/unavailable') {
      toast(`${e.message}. It's in your SMS inbox to retry.`, 'error')
      done()
    } else toast(e.message, 'error')
  } finally {
    busy.value = false
  }
}
</script>

<template>
  <form class="sms-compose" @submit.prevent="send()">
    <input v-model="phone" class="input" :class="{ invalid: phone && !phoneOk }" inputmode="tel" placeholder="07XX XXX XXX" aria-label="Phone number" />
    <div v-if="!phoneOk" class="form-error">{{ phone ? 'Enter a valid Tanzanian mobile number.' : 'No mobile number on this record. Enter one to send.' }}</div>
    <textarea v-model="text" class="textarea" rows="3" placeholder="Write your message..." aria-label="Message" />
    <div v-if="quietChoice" class="quiet small">
      <span>It's outside sending hours (08:00–20:00).</span>
      <div class="row">
        <button type="button" class="btn" :disabled="busy" @click="send('schedule')">Send at 08:00</button>
        <button type="button" class="btn" :disabled="busy" @click="send('now')">Send now anyway</button>
      </div>
    </div>
    <div class="row">
      <span class="small" :class="parts.parts > 1 || parts.unicode ? 'warn' : 'muted'">
        <template v-if="text">{{ parts.chars }}/{{ parts.limit * parts.parts }} · {{ parts.parts }} SMS<template v-if="parts.unicode"> · emoji/special characters</template></template>
        <template v-else>Sends from HAFLAWAY</template>
      </span>
      <span class="spacer" />
      <button class="btn btn-brand" type="submit" :disabled="!canSend">{{ busy ? 'Sending…' : 'Send SMS' }}</button>
    </div>
  </form>
</template>

<style scoped>
.sms-compose { display: flex; flex-direction: column; gap: 8px; }
.input.invalid { border-color: var(--error-bright); }
.warn { color: var(--warning); font-weight: 600; }
.quiet { display: flex; flex-direction: column; gap: 6px; padding: 8px; border-radius: var(--radius); background: #fef1c7; color: #8c4b02; }
.quiet .row { flex-wrap: wrap; }
</style>
