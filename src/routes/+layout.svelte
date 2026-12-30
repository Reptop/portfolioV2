<script lang="ts">
  import favicon from "$lib/assets/favicon.png";
  import favicon16 from "$lib/assets/favicon-16.png";
  import { page } from "$app/state";
  import { beforeNavigate, goto } from "$app/navigation";
  import { prefersReducedMotion } from "svelte/motion";
  import { cubicOut } from "svelte/easing";
  import { fade } from "svelte/transition";
  import type { TransitionConfig } from "svelte/transition";
  import "../app.css";
  import { injectAnalytics } from "@vercel/analytics/sveltekit";
  import CommandPalette from "$lib/components/CommandPalette.svelte";
  import Terminal from "$lib/components/Terminal.svelte";

  let { children } = $props();

  injectAnalytics();

  // ---- Spatial page transitions -------------------------------------------
  // Pages are laid out on a 2D grid: columns are the top-level sections in
  // nav order, rows are URL depth (/ is row 1, /blog row 2, /blog/post row 3).
  // Navigating flies the old page out and the new page in along the vector
  // between their grid cells, so e.g. /blog/post -> /about moves up and left.
  // The root spans the whole top row, so every section reaches it straight up.
  const sections = ["about", "projects", "gear", "blog", "now", "contact"];
  const STEP_VH = 20; // viewport-height fraction per grid cell
  const MAX_STEPS = 2; // cap so far-apart sections don't fly off-screen
  const DURATION = 180;
  const IN_DELAY = 60;

  let currPage: string = $state(page.url.pathname);
  let prevPage = $state("");

  beforeNavigate((navigation) => {
    const to = navigation.to?.url.pathname;
    if (to && to !== currPage) {
      prevPage = currPage;
      currPage = to;
    }
  });

  function cell(path: string) {
    const segments = path.replace(/\/$/, "").split("/").filter(Boolean);
    return {
      depth: segments.length + 1,
      col: segments.length ? sections.indexOf(segments[0]) : -1,
    };
  }

  // Grid offset (in cells) from the previous page to the current one.
  function offset() {
    const from = cell(prevPage);
    const to = cell(currPage);
    const clamp = (n: number) => Math.max(-MAX_STEPS, Math.min(MAX_STEPS, n));
    // Root (col -1) and unknown sections sit in the same column as the other
    // endpoint, so the move is purely vertical.
    const dx = from.col === -1 || to.col === -1 ? 0 : to.col - from.col;
    return { x: clamp(dx), y: clamp(to.depth - from.depth) };
  }

  function spatial(_node: Element, { out }: { out: boolean }): TransitionConfig {
    const { x, y } = offset();
    const motion = prefersReducedMotion.current ? 0 : 1;
    const sign = out ? -1 : 1;
    const step = (window.innerHeight * STEP_VH) / 100;
    const dx = sign * x * step * motion;
    const dy = sign * y * step * motion;
    // The outgoing page is read here before SvelteKit resets the scroll
    // position, so pinning it by the current scroll offset keeps the part
    // the user was looking at in place while it flies away.
    const anchor = out ? window.scrollY : 0;

    return {
      duration: DURATION,
      delay: out ? 0 : IN_DELAY,
      easing: cubicOut,
      css: (t, u) =>
        `opacity: ${t}; transform: translate(${dx * u}px, ${dy * u - anchor}px);`,
    };
  }

  // ---- Swipe between sections ----------------------------------------------
  // On touch screens a sideways swipe moves one column along the same grid:
  // swiping left pulls in the section to the right. Only section pages (row 2)
  // swipe; posts and projects sit below them and go back up via their links.
  const SWIPE_MIN = 60; // px of sideways travel
  const SWIPE_MAX_MS = 600;
  const EDGE = 24; // left to the browser's own back/forward gesture
  let touch: { x: number; y: number; time: number } | null = null;

  function canSwipeFrom(target: EventTarget | null) {
    for (let el = target as Element | null; el; el = el.parentElement) {
      if (el === document.activeElement && el.matches("input, textarea")) return false;
      if (el.matches("dialog, [role='dialog']")) return false;
      // Code blocks and other wide content scroll sideways themselves.
      if (el.classList.contains("frame")) break;
      if (
        el.scrollWidth > el.clientWidth &&
        /auto|scroll/.test(getComputedStyle(el).overflowX)
      )
        return false;
    }
    return true;
  }

  // An accidental swipe must not throw away a half-written message.
  function hasDraft(frame: Element) {
    return [
      ...frame.querySelectorAll<HTMLInputElement | HTMLTextAreaElement>(
        "input, textarea",
      ),
    ].some((field) => field.value.trim() !== "");
  }

  function onTouchStart(e: TouchEvent) {
    touch = null;
    if (e.touches.length !== 1 || (window.visualViewport?.scale ?? 1) > 1.01) return;
    const { clientX: x, clientY: y } = e.touches[0];
    if (x < EDGE || x > window.innerWidth - EDGE || !canSwipeFrom(e.target)) return;
    touch = { x, y, time: e.timeStamp };
  }

  function onTouchEnd(e: TouchEvent) {
    const start = touch;
    touch = null;
    if (!start || e.timeStamp - start.time > SWIPE_MAX_MS) return;
    if (window.getSelection()?.toString()) return;
    if (hasDraft(e.currentTarget as Element)) return;

    const dx = e.changedTouches[0].clientX - start.x;
    const dy = e.changedTouches[0].clientY - start.y;
    if (Math.abs(dx) < SWIPE_MIN || Math.abs(dx) < Math.abs(dy) * 2) return;

    const { depth, col } = cell(page.url.pathname);
    if (depth !== 2 || col === -1) return;
    const next = sections[col + (dx < 0 ? 1 : -1)];
    if (next) goto(`/${next}`);
  }

  // ---- Nav indicator -------------------------------------------------------
  // A bar under the active section that slides sideways on navigation, so the
  // nav moves in the same horizontal direction as the page transition.
  let linksEl: HTMLDivElement | undefined = $state();
  let indicator = $state({ x: 0, width: 0, visible: false, animate: false });
  // Plain variable on purpose: tracks whether the bar has been placed since the
  // nav mounted, so the first placement snaps instead of sliding in from x=0.
  let indicatorPlaced = false;

  function placeIndicator() {
    const active = linksEl?.querySelector<HTMLElement>('a[aria-current="page"]');
    if (!active) {
      indicatorPlaced = false;
      indicator = { x: 0, width: 0, visible: false, animate: false };
      return;
    }
    indicator = {
      x: active.offsetLeft,
      width: active.offsetWidth,
      visible: true,
      animate: indicatorPlaced,
    };
    // On narrow screens the links are a sideways-scrolling strip: keep the
    // active section centred. A no-op when everything fits.
    linksEl?.scrollTo({
      left: active.offsetLeft - (linksEl.clientWidth - active.offsetWidth) / 2,
      behavior:
        indicatorPlaced && !prefersReducedMotion.current ? "smooth" : "instant",
    });
    indicatorPlaced = true;
  }

  $effect(() => {
    page.url.pathname; // re-measure once the active link has changed
    placeIndicator();
    window.addEventListener("resize", placeIndicator);
    // Font swap changes link widths after first paint.
    document.fonts?.ready.then(placeIndicator);
    return () => window.removeEventListener("resize", placeIndicator);
  });
</script>

<svelte:head>
  <link rel="icon" type="image/png" sizes="16x16" href={favicon16} />
  <link rel="icon" type="image/png" sizes="32x32" href={favicon} />
  <link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png" />
  <link
    rel="alternate"
    type="application/rss+xml"
    title="reptop blog"
    href="/rss.xml"
  />
  <!-- Page-specific tags (title, description, og:title, ...) live in each
       page's own <svelte:head>: heads are concatenated, not merged, and
       scrapers read the first occurrence — so the layout must not set them. -->
  <meta property="og:site_name" content="reptop" />
  <meta property="og:type" content="website" />
  <meta property="og:image" content={new URL("/og.png", page.url.origin).href} />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content={new URL("/og.png", page.url.origin).href} />
</svelte:head>

{#if page.url.pathname !== "/"}
  <nav class="nav" in:fade={{ duration: 150 }}>
    <a href="/" class="logo">reptop</a>

    <div class="links" bind:this={linksEl}>
      {#each sections as section, i}
        {#if i > 0}<span class="sep" aria-hidden="true">/</span>{/if}
        <a
          href="/{section}"
          aria-current={page.url.pathname.startsWith(`/${section}`)
            ? "page"
            : undefined}>{section}</a
        >
      {/each}
      <span
        class="indicator"
        class:visible={indicator.visible}
        class:animate={indicator.animate}
        style:transform="translateX({indicator.x}px)"
        style:width="{indicator.width}px"
        aria-hidden="true"
      ></span>
    </div>
  </nav>
{/if}

<!-- Old and new pages overlap in this grid during a transition. -->
<!-- Swiping only duplicates the nav links, so it needs no keyboard equivalent. -->
<!-- svelte-ignore a11y_no_static_element_interactions -->
<div
  class="frame"
  ontouchstart={onTouchStart}
  ontouchend={onTouchEnd}
  ontouchcancel={() => (touch = null)}
>
  {#key page.url.pathname}
    <div
      class="page"
      in:spatial={{ out: false }}
      out:spatial={{ out: true }}
    >
      {@render children()}
    </div>
  {/key}
</div>
<CommandPalette />
<Terminal />

<style>
  .frame {
    display: grid;
    flex: 1;
    /* Keeps the scroll-pinned outgoing page from painting over the nav. */
    overflow: clip;
  }

  .page {
    grid-area: 1 / 1;
    min-width: 0;
  }

  .nav {
    display: flex;
    align-items: center;
    justify-content: space-between;

    padding: 14px 20px;
    border-bottom: 1px solid color-mix(in srgb, var(--txt-3) 22%, transparent);

    width: min(1100px, calc(100% - 24px));

    margin: 0 auto;
  }

  .logo {
    color: var(--txt-0);
    font-weight: 600;
    font-size: 1.86rem;
    letter-spacing: 0.06em;
  }

  .logo:hover {
    color: var(--yellow);
    text-decoration: underline var(--yellow) 2px;
  }

  .logo:focus-visible {
    outline: 2px solid color-mix(in srgb, var(--yellow) 60%, transparent);
    outline-offset: 3px;
  }

  .links {
    position: relative;
    display: flex;
    gap: 0;
    flex-wrap: wrap;
  }

  .links a {
    color: var(--txt-2);
    font-size: 1.45rem;
    padding: 8px 10px;

    transition:
      background-color 140ms ease,
      color 140ms ease;
  }

  .sep {
    color: var(--txt-3);
    font-size: 1.45rem;
    padding: 8px 0;
  }

  .indicator {
    position: absolute;
    left: 0;
    bottom: 0;
    height: 2px;
    background: var(--yellow);
    opacity: 0;
    pointer-events: none;
  }

  .indicator.visible {
    opacity: 1;
  }

  /* Matches the page transition: 180ms out + 60ms delay before the new page
     lands, so the bar arrives together with it. */
  .indicator.animate {
    transition:
      transform 240ms cubic-bezier(0.22, 1, 0.36, 1),
      width 240ms cubic-bezier(0.22, 1, 0.36, 1);
  }
  .links a:hover {
    background: color-mix(in srgb, var(--bg-2) 65%, transparent);
    color: var(--yellow);
  }

  .links a[aria-current="page"] {
    color: var(--yellow);
  }

  .links a:focus-visible {
    outline: 2px solid color-mix(in srgb, var(--yellow) 60%, transparent);
    outline-offset: 3px;
  }

  /* Below this the links no longer fit beside the logo, so they become a
     sideways-scrolling strip on their own row. */
  @media (max-width: 800px) {
    .nav {
      flex-direction: column;
      align-items: stretch;
      padding: 14px 0 0;
      width: calc(100% - 16px);
    }

    .logo {
      align-self: flex-start;
      margin-left: 12px;
      font-size: 1.85rem;
    }

    .links {
      flex-wrap: nowrap;
      margin-top: 4px;
      padding: 0 12px;
      overflow-x: auto;
      overscroll-behavior-x: contain;
      scrollbar-width: none;
      /* Fades the cut-off ends to hint that there is more to scroll to. */
      mask-image: linear-gradient(
        to right,
        transparent,
        #000 12px calc(100% - 12px),
        transparent
      );
    }

    .links::-webkit-scrollbar {
      display: none;
    }

    .links a,
    .sep {
      flex: none;
      font-size: 1.2rem;
      padding-block: 11px;
    }

    .links a:focus-visible {
      outline-offset: -3px;
    }
  }
</style>
