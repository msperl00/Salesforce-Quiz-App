<script setup lang="ts">
import type { Question } from '~/types/quiz'
import { pdfSolution } from '~/utils/pdf-solution.mjs'
import { daypoReview, daypoSolution } from '~/utils/daypo-solution.mjs'

const props = withDefaults(defineProps<{ question: Question, compact?: boolean, showNote?: boolean }>(), { compact: false, showNote: true })
const { t } = useLanguage()
const source = computed(() => pdfSolution(props.question))
const daypo = computed(() => daypoSolution(props.question))
const review = computed(() => daypoReview(props.question, daypo.value))
</script>

<template>
  <div v-if="source?.consistent" class="stack pdf-solution">
    <div class="banner success">
      <strong>{{ t('Respuesta según el PDF:') }}</strong>
      <p class="pdf-key">{{ source.letter }}) {{ source.answer }}</p>
      <p class="muted pdf-reference">{{ t('Solucionario aportado · página {page}', { page: source.page }) }}</p>
      <div v-if="source.learning && !source.hasCaveat" class="pdf-learning solution-text">
        <strong>{{ t('Para recordarlo:') }}</strong>
        <p>{{ source.learning }}</p>
      </div>
    </div>
    <div v-if="source.hasCaveat" class="banner warning pdf-key-notice">
      {{ t('Se conserva la clave del PDF. La aclaración no cambia la respuesta que puntúa y no debe usarse como consejo sanitario o legal.') }}
    </div>
    <details :key="question.id" class="pdf-source-details">
      <summary>{{ t('Aclaraciones y notas (no cambian la clave del PDF)') }}</summary>
      <div class="stack">
        <p v-if="source.hasCaveat && source.learning" class="solution-text">{{ source.learning }}</p>
        <div v-if="source.original" class="solution-text">
          <strong>{{ t('Texto original de la explicación:') }}</strong>
          <p>{{ source.original }}</p>
        </div>
        <div v-if="question.note" class="solution-text">
          <strong>{{ t('Nota:') }}</strong>
          <p>{{ question.note }}</p>
        </div>
      </div>
    </details>
  </div>
  <div v-else-if="daypo?.consistent" class="stack">
    <div v-if="review" class="banner review-notice" :class="review.status">
      <strong class="review-heading">{{ t(review.status === 'questionable' ? 'Clave Daypo cuestionable' : 'Respuesta con matices') }}</strong>
      <p class="review-key"><strong>{{ t('Puntúa según Daypo') }}</strong> · {{ daypo.letters }}) {{ daypo.answers[0] }}</p>
      <div class="technical-choice" lang="es">
        <strong>Recomendación basada en la documentación de Salesforce</strong>
        <p v-if="review.recommendedAnswer === review.answer">También elegiría la opción <b>{{ daypo.letters }}</b> de Daypo.</p>
        <p v-else-if="review.recommendedAnswer"><b v-if="review.recommendedLetter">{{ review.recommendedLetter }}) </b>{{ review.recommendedAnswer }}</p>
        <p v-else>Ninguna opción cubre todo el requisito.</p>
      </div>
      <p lang="es">{{ review.explanation }}</p>
      <a :href="review.sourceUrl" target="_blank" rel="noopener noreferrer" lang="es">{{ review.sourceTitle }}</a>
      <a v-if="review.additionalSource" :href="review.additionalSource.url" target="_blank" rel="noopener noreferrer" lang="es">{{ review.additionalSource.title }}</a>
    </div>
    <div v-else class="banner success solution-text">
      <strong>{{ t('Respuesta según Daypo:') }}</strong>
      <p>{{ daypo.letters }}) {{ daypo.answers.join(' · ') }}</p>
      <p v-if="daypo.original">{{ daypo.original }}</p>
    </div>
    <details v-if="review && daypo.original" :key="`original-${question.id}`" class="pdf-source-details">
      <summary>{{ t('Explicación original de Daypo') }}</summary>
      <p class="solution-text" lang="es">{{ daypo.original }}</p>
    </details>
    <details v-if="daypo.clarification" :key="question.id" class="pdf-source-details">
      <summary>{{ t('Aclaración técnica (no cambia la clave Daypo)') }}</summary>
      <p class="solution-text" style="margin-top: .75rem;">{{ daypo.clarification }}</p>
    </details>
  </div>
  <div v-else-if="source || question.explanation || (showNote && question.note)" class="stack">
    <div v-if="source && !source.consistent" class="banner warning" role="alert">{{ t('La clave actual no coincide con la referencia del PDF. Revisa esta pregunta antes de usarla para estudiar.') }}</div>
    <p v-if="compact && question.explanation" class="muted solution-text" style="margin-bottom: 0;">{{ question.explanation }}</p>
    <div v-else-if="question.explanation" class="banner success solution-text">
      <strong>{{ t('Explicación:') }}</strong> {{ question.explanation }}
    </div>
    <div v-if="showNote && question.note" class="banner warning">
      <strong>{{ t('Nota:') }}</strong> {{ question.note }}
    </div>
  </div>
</template>

<style scoped>
.review-notice {
  display: grid;
  gap: .65rem;
  border-inline-start-width: 5px;
}
.review-notice.questionable {
  background: #fff1eb;
  border-color: #ac4b2b;
}
.review-notice.conditional {
  background: #fff8df;
  border-color: #8c6915;
}
.review-notice p { margin: 0; }
.technical-choice {
  border-top: 1px solid #d5afa1;
  padding-top: .75rem;
}
.technical-choice p { margin-top: .35rem; }
.review-notice a { width: fit-content; text-decoration: underline; }
</style>
