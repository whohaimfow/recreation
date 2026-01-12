---
# https://vitepress.dev/reference/default-theme-home-page
layout: home
pageClass: custom-features-page

hero:
  name: "My Awesome Project"
  text: "A VitePress Site"
  tagline: My great project tagline
  actions:
    - theme: brand
      text: Markdown Examples
      link: /markdown-examples
    - theme: alt
      text: API Examples
      link: /api-examples

features:
  - title: Feature A
    details: <br><br><br><br><br><br>
  - title: Feature B
    details: Lorem ipsum dolor sit amet, consectetur adipiscing elit
    link: /api-examples
  - title: Feature C
    details: Lorem ipsum dolor sit amet, consectetur <code>adipiscing elit</code>

---

<script setup>
import { onMounted } from 'vue'

onMounted(() => {
  const features = document.querySelectorAll('.VPFeature .box')

  const images = [
    'url(image/001.jpg)',
    'url(image/002.jpg)',
    'url(image/003.jpg)'
  ]

  features.forEach((el, index) => {
    const path = images[index % images.length]
    el.style.setProperty('--bg-path', `${path}`);
  })
})
</script>

<style>
.custom-features-page .VPFeature .box {
  background-color: transparent !important;

  background-image: var(--bg-path) !important;
  background-size: cover;
  background-position: center;

  position: relative;
  z-index: 0;
  overflow: hidden;
  border-radius: 12px;
}

.custom-features-page .VPFeature .box::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: -1;
  background-color: rgba(255, 255, 255, 0.4);
  transition: background-color 0.3s ease;
}

.dark .custom-features-page .VPFeature .box::before {
  background-color: rgba(0, 0, 0, 0.6);
}

.custom-features-page .VPLink {
  text-decoration: none !important;
  background: none !important;
}

.custom-features-page .VPFeature .title,
.custom-features-page .VPFeature .details {
  position: relative;
  z-index: 1;
}
</style>