<script lang="ts">
  import TerminalAnimation from "$lib/components/animation";
</script>

<svelte:head>
  <title>now — reptop</title>
  <meta
    name="description"
    content="What Raed Kabir is currently working on, learning, and thinking about."
  />
</svelte:head>

<main>
  <h1 in:TerminalAnimation={{ duration: 270 }}>now</h1>

  <p class="meta" in:TerminalAnimation={{ delay: 120, duration: 280 }}>
    Last updated December 2026 ·
    <a
      href="https://nownownow.com/about"
      target="_blank"
      rel="noreferrer"
      class="what-link"
    >
      what is this?
    </a>
  </p>

  <div in:TerminalAnimation={{ delay: 240, duration: 300 }}>
    <section class="block">
      <h2>working on</h2>
      <ul>
        <li>
          a creative suite that takes footwear from sketch to 3D, as a software
          engineer at HILOS. I started out on GPU scheduling and now work across
          the stack: real-time collaborative editing, background job systems,
          and cloud infrastructure
        </li>
        <li>building out ML projects focused on computer vision</li>
        <li>this portfolio</li>
      </ul>
    </section>

    <section class="block">
      <h2>learning</h2>
      <ul>
        <li>system design, by watching ByteByteGo</li>
        <li>transformer architectures and attention mechanisms</li>
        <li>CUDA programming for GPU-accelerated ML</li>
        <li>Rust</li>
      </ul>
    </section>

    <section class="block">
      <h2>reading</h2>
      <ul>
        <li><em>Children of Time</em> — Adrian Tchaikovsky</li>
        <li><em>The Art of Problem Solving</em> — Richard Rusczyk</li>
        <li><em>Deep Learning</em> — Goodfellow, Bengio, Courville</li>
      </ul>
    </section>

    <section class="block">
      <h2>otherwise</h2>
      <ul>
        <li>bouldering</li>
        <li>
          watching anime and movies with friends (we just finished
          <em>Hunter x Hunter</em>)
        </li>
        <li>running Bedrock Linux on my daily driver</li>
        <li>studying smash bros</li>
      </ul>
    </section>
  </div>
</main>

<style>
  main {
    width: 100%;
    max-width: 64rem;
    margin: 1.5rem auto 6rem;
    padding: 0 1.5rem;
  }

  h1 {
    margin: 0.35rem 0 0.25rem;
  }

  .meta {
    margin: 0 0 2.5rem;
    font-size: 0.9rem;
    color: var(--txt-3);
  }

  .what-link {
    color: var(--txt-3);
    text-decoration: underline;
    text-underline-offset: 3px;
    &:hover {
      color: var(--yellow);
    }
  }

  .block {
    margin-bottom: 2rem;
  }

  h2 {
    margin: 0 0 0.65rem;
    font-size: 1.1rem;
    text-transform: uppercase;
    letter-spacing: 0.07em;
    color: var(--green);
  }

  ul {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
    flex-direction: column;
    gap: 0.45rem;
  }

  li {
    margin: 0;
    padding: 0.6rem 0.85rem;
    font-size: 1rem;
    color: var(--txt-2);
    border-left: 2px solid var(--bg-3);
    line-height: 1.5;
  }

  em {
    font-style: italic;
    color: var(--txt);
  }
</style>
