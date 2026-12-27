<template>
  <section class="surface-card palette-picker">
    <h2 class="card-title">{{ $t('palette.title') }}</h2>
    <div class="swatches" role="radiogroup" :aria-label="$t('palette.title')">
      <label v-for="palette in PALETTES" :key="palette" class="swatch" :class="{ selected: selected === palette }">
        <input v-model="selected" type="radio" name="palette" :value="palette" @change="changePalette(palette)" />
        <span class="sample" :data-palette="palette || undefined" />
        {{ $t(`palette.${palette || 'green'}`) }}
      </label>
    </div>
    <theme-changer />
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { changePalette, getPalette, PALETTES } from '@/lib/theme'

const selected = ref(getPalette())
</script>

<style lang="scss" scoped>
.palette-picker {
  grid-column: 1 / -1;
}

.swatches {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(104px, 1fr));
  gap: 8px;
}

.swatch {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  padding: 12px 8px;
  border: 2px solid transparent;
  border-radius: var(--pl-shape-m);
  font-size: 0.875rem;
  text-align: center;
  cursor: pointer;

  &:hover {
    background: var(--md-sys-color-surface-container);
  }

  &.selected {
    border-color: var(--md-sys-color-primary);
    background: var(--md-sys-color-primary-container);
    color: var(--md-sys-color-on-primary-container);
  }

  &:has(:focus-visible) {
    outline: 2px solid var(--md-sys-color-primary);
    outline-offset: 2px;
  }

  input {
    position: absolute;
    opacity: 0;
    pointer-events: none;
  }
}

.sample {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 2px solid var(--md-sys-color-surface-container-lowest);
  background: #0b4442;

  &[data-palette] {
    background: oklch(86% 0.075 var(--pl-hue));
  }
}

.theme-changer {
  margin: 16px 0 0;
}
</style>
