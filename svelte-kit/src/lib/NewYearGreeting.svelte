<script lang="ts">
    const tree = String.raw`     *
    /_\
   /_/_\
  /_/_/_\
 /_/_/_/_\
./././././.
    |||`;

    const flakes = Array.from({ length: 24 }, (_, index) => ({
        left: `${(index * 37 + 3) % 100}%`,
        duration: `${12 + (index % 7)}s`,
        delay: `${-((index * 5 + 2) % 17)}s`,
        drift: index % 2 === 0 ? "32px" : "-24px",
    }));
</script>

<div class="snow" aria-hidden="true">
    {#each flakes as flake (flake.left)}
        <span
            class="flake"
            style:left={flake.left}
            style:--duration={flake.duration}
            style:--delay={flake.delay}
            style:--drift={flake.drift}
        >
            ✻
        </span>
    {/each}
</div>

<section class="section" aria-labelledby="new-year-greeting">
    <p class="command"><span class="prompt">$</span> cat ~/seasonal/new_year.txt</p>

    <div class="output">
        <pre class="ascii-tree" aria-hidden="true">{tree}</pre>
        <div class="greeting" lang="uk">
            <h2 id="new-year-greeting">Happy New 2027 Year!</h2>
            <!-- <p>Нехай ваші термінали сяють зеленим, а жоден деплой не падає.</p> -->
        </div>
    </div>
</section>

<style>
    .output {
        display: flex;
        flex-wrap: wrap;
        align-items: center;
        gap: 0.75rem 1.5rem;
    }

    .command {
        margin: 0 0 0.875rem;
    }

    .ascii-tree {
        margin: 0;
        color: #84be5e;
        font: 1.125rem / 1.15 var(--font-mono);
    }

    .ascii-tree::first-line {
        color: #f3d37e;
    }

    .greeting {
        flex: 1 1 17rem;
    }

    .greeting h2 {
        margin: 0 0 0.25rem;
        color: #a4d483;
        font-size: 1.125rem;
    }

    .greeting p {
        margin: 0;
        color: #becbb8;
        font-size: 0.875rem;
    }

    .snow {
        position: fixed;
        inset: 0;
        z-index: 1;
        overflow: hidden;
        pointer-events: none;
    }

    .flake {
        position: absolute;
        top: -1.25rem;
        color: #d7edff;
        opacity: 0.32;
        font-size: 0.625rem;
        line-height: 1;
        animation: fall var(--duration) linear var(--delay) infinite;
    }

    .flake:nth-child(3n) {
        font-size: 0.875rem;
        opacity: 0.5;
    }

    @keyframes fall {
        to {
            transform: translate(var(--drift), calc(100dvh + 2.5rem));
        }
    }
</style>
