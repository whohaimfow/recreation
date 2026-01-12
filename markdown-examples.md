<div class="custom-container">
  <div class="custom-card">
    <img src="/image/001.jpg" alt="Image 1">
    ### 标题一
    这是关于第一篇文章的简短描述。
  </div>
  <div class="custom-card">
    <img src="/image/002.jpg" alt="Image 2">
    ### 标题二
    这是关于第二篇文章的简短描述。
  </div>
  <div class="custom-card">
    <img src="/image/003.jpg" alt="Image 3">
  </div>
</div>

none

<style scoped>
.custom-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 16px;
  margin-top: 24px;
}

.custom-card {
  border: 1px solid var(--vp-c-bg-soft);
  border-radius: 12px;
  padding: 24px;
  background-color: var(--vp-c-bg-soft);
  transition: border-color 0.25s;
}

.custom-card:hover {
  border-color: var(--vp-c-brand);
}

.custom-card img {
  width: 100%;
  border-radius: 8px;
  margin-bottom: 16px;
}
</style>