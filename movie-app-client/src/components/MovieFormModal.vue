<template>
  <div class="modal-backdrop" v-if="open" @click.self="emit('close')">
    <div class="modal">
      <div class="modal-head">
        <div class="modal-title">{{ mode === "edit" ? "Update Movie" : "Add Movie" }}</div>
        <button class="icon-btn" @click="emit('close')">✕</button>
      </div>

      <form class="form" @submit.prevent="onSubmit">
        <div class="grid">
          <label class="field">
            <span>Title</span>
            <input v-model.trim="form.title" type="text" placeholder="e.g. Spirited Away" required />
          </label>

          <label class="field">
            <span>Director</span>
            <input v-model.trim="form.director" type="text" placeholder="e.g. Hayao Miyazaki" required />
          </label>

          <label class="field">
            <span>Year</span>
            <input v-model.number="form.year" type="number" min="1900" max="2100" placeholder="2001" required />
          </label>

          <label class="field">
            <span>Genre</span>
            <input v-model.trim="form.genre" type="text" placeholder="Animation" required />
          </label>
        </div>

        <!-- NEW: Image URL -->
        <label class="field">
          <span>Image URL or GIF URL</span>
          <input
            v-model.trim="form.imageUrl"
            type="url"
            placeholder="https://... (jpg, png, webp, gif)"
          />
          <small class="muted">
            Optional. Paste an image or GIF link. If empty, the card shows a fallback poster.
          </small>
        </label>

        <div v-if="form.imageUrl" class="preview">
          <div class="preview-label">Preview</div>
          <img
            class="preview-img"
            :src="form.imageUrl"
            alt="Movie image preview"
            @error="onImgError"
          />
          <div v-if="imgError" class="msg bad">Image failed to load. Check the URL.</div>
        </div>

        <label class="field">
          <span>Description</span>
          <textarea v-model.trim="form.description" rows="4" placeholder="Write a short synopsis" required></textarea>
        </label>

        <div class="form-actions">
          <button class="btn btn-ghost" type="button" @click="emit('close')">Cancel</button>
          <button class="btn btn-primary" type="submit">
            {{ mode === "edit" ? "Save Changes" : "Create Movie" }}
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { reactive, watch, ref } from "vue";

const props = defineProps({
  open: { type: Boolean, default: false },
  mode: { type: String, default: "create" },
  initial: { type: Object, default: null }
});

const emit = defineEmits(["close", "submit"]);

const imgError = ref(false);

const form = reactive({
  title: "",
  director: "",
  year: "",
  description: "",
  genre: "",
  imageUrl: ""
});

watch(
  () => props.open,
  (isOpen) => {
    if (!isOpen) return;
    imgError.value = false;

    const m = props.initial || {};
    form.title = m.title || "";
    form.director = m.director || "";
    form.year = m.year || "";
    form.description = m.description || "";
    form.genre = m.genre || "";
    form.imageUrl = m.imageUrl || "";
  }
);

function onImgError() {
  imgError.value = true;
}

function onSubmit() {
  emit("submit", {
    title: form.title,
    director: form.director,
    year: form.year,
    description: form.description,
    genre: form.genre,
    imageUrl: form.imageUrl
  });
}
</script>