<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'

type Certificate = {
  journal: string
  date: string
  year: string
  image: string
  pdf: string
}

const certificates: Certificate[] = [
  {
    journal: 'The Journal of Supercomputing',
    date: '19 December 2026',
    year: '2026',
    image: '/images/reviewer-certificates/journal-of-supercomputing-2026-12-19.jpg',
    pdf: '/images/reviewer-certificates/journal-of-supercomputing-2026-12-19.pdf',
  },
  {
    journal: 'Scientific Reports',
    date: '27 July 2026',
    year: '2026',
    image: '/images/reviewer-certificates/scientific-reports-2026-07-27.jpg',
    pdf: '/images/reviewer-certificates/scientific-reports-2026-07-27.pdf',
  },
  {
    journal: 'Journal of Cloud Computing',
    date: '25 May 2026',
    year: '2026',
    image: '/images/reviewer-certificates/journal-of-cloud-computing-2026-05-25.jpg',
    pdf: '/images/reviewer-certificates/journal-of-cloud-computing-2026-05-25.pdf',
  },
  {
    journal: 'Cluster Computing',
    date: '03 September 2024',
    year: '2024',
    image: '/images/reviewer-certificates/cluster-computing-2024-09-03.jpg',
    pdf: '/images/reviewer-certificates/cluster-computing-2024-09-03.pdf',
  },
  {
    journal: 'The Journal of Supercomputing',
    date: '05 July 2024',
    year: '2024',
    image: '/images/reviewer-certificates/journal-of-supercomputing-2024-07-05.jpg',
    pdf: '/images/reviewer-certificates/journal-of-supercomputing-2024-07-05.pdf',
  },
]

const activeIndex = ref<number | null>(null)
const active = computed(() =>
  activeIndex.value === null ? null : certificates[activeIndex.value],
)

function open(index: number) {
  activeIndex.value = index
}

function close() {
  activeIndex.value = null
}

function showPrev() {
  if (activeIndex.value === null) return
  activeIndex.value =
    (activeIndex.value + certificates.length - 1) % certificates.length
}

function showNext() {
  if (activeIndex.value === null) return
  activeIndex.value = (activeIndex.value + 1) % certificates.length
}

function onKeydown(event: KeyboardEvent) {
  if (activeIndex.value === null) return
  if (event.key === 'Escape') close()
  if (event.key === 'ArrowLeft') showPrev()
  if (event.key === 'ArrowRight') showNext()
}

watch(activeIndex, (index) => {
  document.body.style.overflow = index === null ? '' : 'hidden'
})

onMounted(() => window.addEventListener('keydown', onKeydown))
onUnmounted(() => {
  window.removeEventListener('keydown', onKeydown)
  document.body.style.overflow = ''
})
</script>

<template>
  <div class="reviewer-cert-grid">
    <article
      v-for="(cert, index) in certificates"
      :key="cert.pdf"
      class="reviewer-cert-card"
    >
      <button
        type="button"
        class="reviewer-cert-preview"
        :aria-label="`View ${cert.journal} reviewer certificate, ${cert.date}`"
        @click="open(index)"
      >
        <img
          :src="cert.image"
          :alt="`Springer Nature reviewer certificate for ${cert.journal}, awarded to Mansura Habiba on ${cert.date}`"
          width="1323"
          height="1871"
          loading="lazy"
        />
      </button>
      <div class="reviewer-cert-body">
        <p class="post-meta">Springer Nature · {{ cert.date }}</p>
        <h3>{{ cert.journal }}</h3>
        <p class="reviewer-cert-note">
          Reviewer certificate for 1 manuscript in {{ cert.year }}.
        </p>
        <p class="reviewer-cert-actions">
          <button type="button" class="reviewer-cert-link" @click="open(index)">
            View certificate
          </button>
          <a
            class="reviewer-cert-link"
            :href="cert.pdf"
            target="_blank"
            rel="noopener"
          >
            Open PDF
          </a>
        </p>
      </div>
    </article>
  </div>

  <Teleport to="body">
    <div
      v-if="active"
      class="reviewer-cert-lightbox"
      role="dialog"
      aria-modal="true"
      :aria-label="`${active.journal} reviewer certificate`"
      @click.self="close"
    >
      <div class="reviewer-cert-lightbox-panel">
        <div class="reviewer-cert-lightbox-toolbar">
          <p>
            <strong>{{ active.journal }}</strong>
            <span>{{ active.date }}</span>
          </p>
          <div class="reviewer-cert-lightbox-controls">
            <button type="button" @click="showPrev">Previous</button>
            <button type="button" @click="showNext">Next</button>
            <a :href="active.pdf" target="_blank" rel="noopener">Open PDF</a>
            <button type="button" @click="close">Close</button>
          </div>
        </div>
        <img
          :src="active.image"
          :alt="`Springer Nature reviewer certificate for ${active.journal}, awarded to Mansura Habiba on ${active.date}`"
        />
      </div>
    </div>
  </Teleport>
</template>
