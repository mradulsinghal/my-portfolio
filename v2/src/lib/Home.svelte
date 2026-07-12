<script module lang="ts">
  // Cached across mounts so navigating away and back doesn't refetch the repo.
  let cachedPush = "";
</script>

<script lang="ts">
  import { onMount } from "svelte";
  import { ArrowUpRight } from "lucide-svelte";
  import { Text, Page, Button } from "./primitives";
  import { triggerShake } from "./shake";
  import { debugStore } from "./debugStore";
  import ContributionGraph from "./ContributionGraph.svelte";

  let shakeAmp = $state(14); // shake amplitude in px

  const LINKS = [
    { label: "x (twitter)", href: "https://x.com/Mradulx" },
    { label: "github", href: "https://github.com/mradulsinghal" },
    { label: "linkedin", href: "https://www.linkedin.com/in/mradulsinghal04/" },
  ];

  // Last push date of the site's repo (dd/mm/yy), cached across remounts.
  let lastPushed = $state(cachedPush);
  onMount(async () => {
    if (lastPushed) return;
    try {
      const res = await fetch("https://api.github.com/repos/mradulsinghal/Mradul-portfolio-");
      if (!res.ok) return;
      const { pushed_at } = (await res.json()) as { pushed_at: string };
      // pushed_at is "YYYY-MM-DD…"; parse the parts directly (no timezone drift).
      const [y, m, d] = pushed_at.slice(0, 10).split("-");
      lastPushed = cachedPush = `${d}/${m}/${y.slice(2)}`;
    } catch {}
  });
</script>

<Page title="mradul singhal" showTime>
  <Text size="sm" color="black"
    >Hey there, I'm Mradul.<br /><br />
    Currently building Product & GTM at <span class="text-accent">OpinionKings</span>, where I spend most of my time turning messy ideas into products, experiments, and growth.<br /><br />
    Previously, I hopped across startups like <span class="text-accent">InstaGopher</span>, <span class="text-accent">Predis.ai</span>, <span class="text-accent">Backrr</span>, and <span class="text-accent">Siemens</span>, working everywhere from Product and GTM to Design and Engineering. Turns out I enjoy wearing multiple hats more than having a single job title.<br /><br />
    Outside work, I'm usually reverse-engineering products, experimenting with AI, or obsessing over how great companies get built.
  </Text>

  <ContributionGraph />

  <div class="flex items-end justify-between">
    <Text type="paragraph" size="xs" color="black" links class="leading-none">
      {#each LINKS as l, i (l.href)}
        {#if i > 0}/{/if}
        <a
          href={l.href}
          target="_blank"
          rel="noopener noreferrer"
          class="whitespace-nowrap"
          >{l.label}<ArrowUpRight
            size={11}
            class="ml-0.5 inline align-middle"
          /></a
        >
      {/each}
    </Text>
    {#if lastPushed}
      <div class="flex flex-col items-end gap-0.5 text-right">
        <Text type="label" size="xs" color="black">last updated</Text>
        <Text type="label" size="xs" color="black">{lastPushed}</Text>
      </div>
    {/if}
  </div>

  {#if $debugStore}
    <div class="flex items-center gap-3 font-mono text-xs text-muted">
      <Button variant="ghost" size="sm" onclick={() => triggerShake(shakeAmp)}>
        shake
      </Button>
      <input
        type="range"
        min="2"
        max="48"
        bind:value={shakeAmp}
        class="h-1 w-32 cursor-pointer accent-accent"
        aria-label="shake intensity"
      />
      <span class="tabular-nums">{shakeAmp}</span>
    </div>
  {/if}
</Page>
