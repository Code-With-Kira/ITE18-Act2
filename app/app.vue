<template>
  <div class="site-shell">
    <AppHeader />
    <main class="site-main">
      <NuxtPage />
    </main>
    <AppFooter />
  </div>
</template>

<style>
:root {
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  color: #1f2933;
  background: #f5f7f4;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-optical-sizing: auto;
  font-weight: 400;

  --color-green: #174f3b;
  --color-green-dark: #103c2d;
  --color-gold: #e8ad43;
  --color-muted: #64736b;
  --color-border: #e2e8e3;
}

* {
  box-sizing: border-box;
}

body {
  min-width: 320px;
  min-height: 100vh;
  margin: 0;
}

button,
a {
  font: inherit;
}

a {
  color: inherit;
}

.site-shell {
  display: flex;
  min-height: 100vh;
  flex-direction: column;
}

.site-main {
  width: min(1120px, calc(100% - 48px));
  margin: 0 auto;
  flex: 1;
}

.page-section {
  padding: 72px 0;
}

.eyebrow {
  margin: 0 0 12px;
  color: #a56d13;
  font-size: 0.78rem;
  font-weight: 800;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

.page-title {
  max-width: 760px;
  margin: 0;
  color: var(--color-green-dark);
  font-size: clamp(2.35rem, 5vw, 4rem);
  letter-spacing: -0.055em;
  line-height: 1.05;
}

.page-description {
  max-width: 650px;
  margin: 20px 0 0;
  color: var(--color-muted);
  font-size: 1.08rem;
  line-height: 1.75;
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
  margin-top: 40px;
}

.info-card,
.student-card {
  border: 1px solid var(--color-border);
  border-radius: 18px;
  background: #fff;
  box-shadow: 0 8px 26px rgb(23 79 59 / 5%);
}

.info-card {
  padding: 26px;
}

.info-card h2 {
  margin: 0 0 12px;
  color: var(--color-green-dark);
  font-size: 1.15rem;
}

.info-card p {
  margin: 0;
  color: var(--color-muted);
  line-height: 1.7;
}

.student-card {
  overflow: hidden;
}

.student-card__top {
  display: flex;
  min-height: 150px;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #e8f0e9, #f8edda);
}

.student-card__image,
.student-card__placeholder {
  width: 92px;
  height: 92px;
  border: 4px solid rgb(255 255 255 / 90%);
  border-radius: 50%;
}

.student-card__image {
  object-fit: cover;
}

.student-card__placeholder {
  display: grid;
  place-items: center;
  background: var(--color-green);
  color: #fff;
  font-size: 1.45rem;
  font-weight: 800;
}

.student-card__details {
  padding: 22px;
}

.student-card__details h2 {
  margin: 0 0 6px;
  color: var(--color-green-dark);
  font-size: 1.15rem;
}

.student-card__id {
  margin: 0 0 18px;
  color: #a56d13;
  font-size: 0.88rem;
  font-weight: 700;
}

.student-card__details dl {
  display: grid;
  gap: 12px;
  margin: 0;
}

.student-card__details dl div {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  font-size: 0.9rem;
}

.student-card__details dt {
  color: var(--color-muted);
}

.student-card__details dd {
  margin: 0;
  color: #263b31;
  font-weight: 650;
  text-align: right;
}

.app-button {
  display: inline-flex;
  min-height: 48px;
  align-items: center;
  justify-content: center;
  padding: 0 22px;
  border: 0;
  border-radius: 999px;
  color: #fff;
  cursor: pointer;
  font-weight: 750;
  transition: background-color 160ms ease, transform 160ms ease;
}

.app-button:hover {
  transform: translateY(-2px);
}

.app-button:focus-visible,
.site-nav a:focus-visible {
  outline: 3px solid var(--color-gold);
  outline-offset: 3px;
}

.app-button--green {
  background: var(--color-green);
}

.app-button--green:hover {
  background: var(--color-green-dark);
}

.app-button--blue {
  background: #28618c;
}

.app-button--blue:hover {
  background: #1f4e72;
}

.app-button--orange {
  background: #c97720;
}

.app-button--orange:hover {
  background: #a85f15;
}

.home-hero {
  position: relative;
  overflow: hidden;
  padding: clamp(48px, 8vw, 92px);
  border-radius: 28px;
  background:
    radial-gradient(circle at 90% 15%, rgb(232 173 67 / 24%), transparent 25%),
    linear-gradient(135deg, #eaf2eb, #f8f6ef);
}

.home-hero .page-title {
  max-width: 700px;
}

.home-hero .page-description {
  margin-bottom: 28px;
}

.site-header {
  border-bottom: 1px solid var(--color-border);
  background: rgb(255 255 255 / 94%);
}

.site-header__inner,
.site-footer__inner {
  display: flex;
  width: min(1120px, calc(100% - 48px));
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  margin: 0 auto;
}

.site-header__inner {
  min-height: 76px;
}

.site-brand {
  display: inline-flex;
  align-items: center;
  gap: 11px;
  color: var(--color-green-dark);
  font-size: 1rem;
  font-weight: 850;
  text-decoration: none;
}

.site-brand__mark {
  display: grid;
  width: 38px;
  height: 38px;
  place-items: center;
  border-radius: 12px;
  background: var(--color-green);
  color: #fff;
  font-size: 0.85rem;
  letter-spacing: -0.04em;
}

.site-nav {
  display: flex;
  align-items: center;
  gap: 8px;
}

.site-nav a {
  padding: 10px 14px;
  border-radius: 999px;
  color: var(--color-muted);
  font-size: 0.92rem;
  font-weight: 650;
  text-decoration: none;
}

.site-nav a:hover,
.site-nav a.router-link-active {
  background: #edf3ee;
  color: var(--color-green-dark);
}

.site-footer {
  margin-top: 40px;
  background: #123d2e;
  color: #d7e4dc;
}

.site-footer__inner {
  min-height: 105px;
  flex-wrap: wrap;
  padding-top: 20px;
  padding-bottom: 20px;
}

.site-footer__name {
  margin: 0 0 5px;
  color: #fff;
  font-weight: 800;
}

.site-footer__copy {
  margin: 0;
  color: #b7c9bf;
  font-size: 0.88rem;
}

@media (max-width: 760px) {
  .card-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .page-section {
    padding: 52px 0;
  }
}

@media (max-width: 560px) {
  .site-main,
  .site-header__inner,
  .site-footer__inner {
    width: min(100% - 32px, 1120px);
  }

  .site-header__inner {
    align-items: flex-start;
    flex-direction: column;
    gap: 8px;
    padding: 15px 0 12px;
  }

  .site-nav {
    width: 100%;
    justify-content: space-between;
  }

  .site-nav a {
    padding: 8px 10px;
  }

  .card-grid {
    grid-template-columns: 1fr;
    gap: 16px;
    margin-top: 28px;
  }

  .home-hero {
    padding: 38px 26px;
    border-radius: 20px;
  }

  .site-footer__inner {
    align-items: flex-start;
    flex-direction: column;
    justify-content: center;
    gap: 8px;
  }
}
</style>
