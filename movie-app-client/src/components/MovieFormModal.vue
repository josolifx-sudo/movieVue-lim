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
            placeholder="https://.../poster.jpg or .../clip.gif"
            @input="onUrlInput"
          />
          <small class="muted">
            Use a direct image link ending in .jpg .png .webp .gif
          </small>
        </label>

        <div v-if="form.imageUrl" class="preview">
          <div class="preview-label">Preview</div>

          <div v-if="!isDirectImage" class="msg bad">
            This link is not a direct image file. Use a link ending in .jpg .png .webp .gif
          </div>

          <img
            v-else
            class="preview-img"
            :src="form.imageUrl"
            alt="Movie image preview"
            @error="onImgError"
            @load="imgError = false"
          />

          <div v-if="imgError" class="msg bad">Image failed to load. Try another direct link.</div>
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

const imgError = ref(false);

const isDirectImage = computed(() => {
  const u = (form.imageUrl || "").toLowerCase().trim();
  return /\.(jpg|jpeg|png|webp|gif)(\?.*)?$/.test(u);
});

function onUrlInput() {
  imgError.value = false;
}

function onImgError() {
  imgError.value = true;
}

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