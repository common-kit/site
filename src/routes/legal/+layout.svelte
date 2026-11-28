<script lang="ts">
  import { page } from '$app/state';
  import { legal } from '#lib/legal.ts';

  let { children } = $props();

  const pages = [
    { href: '/legal/privacy/', label: 'Privacy policy' },
    { href: '/legal/terms/', label: 'Terms of service' }
  ];
</script>

<main id="main" class="legal wrap">
  <nav class="legal-nav" aria-label="Legal pages">
    {#each pages as item (item.href)}
      <a href={item.href} aria-current={page.url.pathname === item.href ? 'page' : undefined}>{item.label}</a>
    {/each}
  </nav>
  <article class="legal-body">
    {@render children()}
    <p class="updated">Last updated {legal.updated}</p>
  </article>
</main>

<style>
  .legal { padding-block: clamp(2rem, 5vw, 3.5rem) 4rem; }

  .legal-nav { display: flex; gap: .4rem; flex-wrap: wrap; }
  .legal-nav a {
    padding: .45rem .8rem;
    border: 1px solid var(--line);
    border-radius: .5rem;
    color: var(--ink);
    font-weight: 700;
    text-decoration: none;
  }
  .legal-nav a[aria-current='page'] { background: var(--ink); border-color: var(--ink); color: #fff9ed; }

  .legal-body { max-width: 46rem; margin-top: 2rem; }

  .legal-body :global(h1) {
    color: var(--ink);
    font-size: clamp(2.6rem, 6vw, 4rem);
    font-weight: 800;
    letter-spacing: -.07em;
    line-height: .98;
  }
  .legal-body :global(.lede) { margin-top: 1rem; font-size: 1.18rem; color: var(--ink); }
  .legal-body :global(.summary) {
    margin-top: 1.6rem;
    padding: 1.1rem 1.3rem;
    border: 1px solid #ecd3b6;
    border-radius: .7rem;
    background: #f9efe0;
  }
  .legal-body :global(.summary h2) { margin: 0; font-size: 1.25rem; }
  .legal-body :global(h2) { margin-top: 2.4rem; font-size: clamp(1.6rem, 3vw, 2rem); color: var(--ink); }
  .legal-body :global(h3) { margin-top: 1.5rem; font-size: 1.2rem; letter-spacing: -.03em; color: var(--ink); }
  .legal-body :global(p) { margin-top: .8rem; }
  .legal-body :global(ul) { margin: .8rem 0 0; padding-left: 1.25rem; color: var(--muted); line-height: 1.56; }
  .legal-body :global(li + li) { margin-top: .45rem; }
  .legal-body :global(strong) { color: var(--ink); }
  .legal-body :global(a) { text-underline-offset: .2em; }
  .legal-body :global(table) { width: 100%; margin-top: 1rem; border-collapse: collapse; font-size: .95rem; }
  .legal-body :global(th), .legal-body :global(td) {
    padding: .6rem .5rem;
    border-bottom: 1px solid var(--line);
    text-align: left;
    vertical-align: top;
    color: var(--muted);
  }
  .legal-body :global(th) { color: var(--ink); }

  .updated { margin-top: 3rem; font-size: .92rem; }

  @media (max-width: 40rem) {
    .legal-body :global(table), .legal-body :global(tbody), .legal-body :global(tr),
    .legal-body :global(td) { display: block; }
    .legal-body :global(thead) { display: none; }
    .legal-body :global(td) { border: 0; padding: .15rem 0; }
    .legal-body :global(tr) { padding-block: .6rem; border-bottom: 1px solid var(--line); }
    .legal-body :global(td:first-child) { color: var(--ink); font-weight: 700; }
  }
</style>
