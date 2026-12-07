<script setup lang="ts">
const { data: page } = await useAsyncData('home', () =>
  queryCollection('content').path('/').first()
)

useSeoMeta({
  title: page.value?.title ?? 'Homepage',
})
</script>

<template>
  <div>
    <HeroSlider />
    <StatsBar />

    <!-- Redaktioneller Inhalt aus content/index.md (Nuxt Studio) -->
    <section v-if="page" class="home-content section">
      <div class="container">
        <div class="content-body">
          <ContentRenderer :value="page" />
        </div>
      </div>
    </section>

    <DealsSection />
    <MenuCatalog />
    <BenefitsSection />
  </div>
</template>

<style lang="scss">
.home-content {
  background: $white;
}

// Typografie für Markdown-Inhalte im Seiten-Stil
.content-body {
  max-width: 720px;
  margin: 0 auto;
  text-align: center;
  color: $muted;
  line-height: 1.75;

  h1, h2, h3, h4 {
    font-family: $font-serif;
    font-weight: 700;
    line-height: 1.2;
    color: $dark;

    // Nuxt Content verlinkt Überschriften – nicht als Link darstellen
    a { color: inherit; text-decoration: none; }
  }

  h1 {
    font-size: clamp(1.8rem, 4vw, 2.8rem);
    margin-bottom: .75rem;
  }

  h2 {
    font-size: clamp(1.4rem, 3vw, 2rem);
    margin: 2rem 0 .75rem;

    &:first-child { margin-top: 0; }
  }

  h3 { font-size: 1.25rem; margin: 1.5rem 0 .5rem; }

  p, ul, ol { margin-bottom: 1rem; }
  ul, ol    { text-align: left; padding-left: 1.25rem; }

  a {
    color: $red;
    text-decoration: underline;
    text-underline-offset: 3px;
  }

  strong { color: $text; }

  blockquote {
    border-left: 3px solid $red;
    background: $cream;
    border-radius: 0 $r-sm $r-sm 0;
    padding: .75rem 1.25rem;
    margin: 1.5rem 0;
    font-style: italic;
    color: $dark;
    text-align: left;
  }

  img { border-radius: $r-lg; margin: 1.5rem auto; }
}
</style>
