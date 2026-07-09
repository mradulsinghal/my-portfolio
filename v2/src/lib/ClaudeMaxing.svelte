<script lang="ts">
  import { Page, Text, Button } from './primitives';
  import { ArrowUpRight } from 'lucide-svelte';

  const PRINCIPLES = [
    {
      num: "01",
      title: "Context Windows",
      desc: "Provide full context files directly rather than snippets. Claude's 200k token window is designed to map codebase state with high accuracy.",
    },
    {
      num: "02",
      title: "Structured Outputs",
      desc: "Force JSON, XML tags, or strict schemas to make outputs easily parseable and deterministic.",
    },
    {
      num: "03",
      title: "System Prompts",
      desc: "Set the identity, boundaries, and formatting rules early to minimize behavior drift in long conversations.",
    },
  ];
</script>

<Page title="Claude Maxing" lead="Maximizing prompt efficiency and developer flows with Anthropic Claude." contentClass="flex flex-col gap-8">
  <div class="mb-4 border-b border-line"></div>

  <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
    {#each PRINCIPLES as p (p.num)}
      <div class="border border-line rounded-sm p-5 flex flex-col gap-3 transition-colors hover:bg-line/20">
        <Text type="heading" size="md" color="accent" class="tabular-nums font-mono font-bold">{p.num}</Text>
        <Text type="heading" size="xl" color="black">{p.title}</Text>
        <Text type="paragraph" size="sm" color="muted">
          {p.desc}
        </Text>
      </div>
    {/each}
  </div>

  <div class="flex flex-col gap-4 mt-6">
    <Text type="heading" size="xl" color="black">External Resources</Text>
    <div class="flex flex-col border-t border-line">
      <a
        href="https://docs.anthropic.com/en/docs/intro-to-claude"
        target="_blank"
        rel="noopener noreferrer"
        class="group grid grid-cols-[1fr_auto] items-baseline gap-6 border-b border-line py-5 transition-colors hover:bg-line/20"
      >
        <div class="flex flex-col gap-1">
          <Text type="heading" size="md" color="black">Anthropic Documentation</Text>
          <Text type="paragraph" size="sm" color="muted">Official quickstarts and API usage guides</Text>
        </div>
        <ArrowUpRight class="size-4 text-muted transition-colors group-hover:text-accent" />
      </a>
      <a
        href="https://github.com/anthropics/anthropic-cookbook"
        target="_blank"
        rel="noopener noreferrer"
        class="group grid grid-cols-[1fr_auto] items-baseline gap-6 border-b border-line py-5 transition-colors hover:bg-line/20"
      >
        <div class="flex flex-col gap-1">
          <Text type="heading" size="md" color="black">Anthropic Cookbook</Text>
          <Text type="paragraph" size="sm" color="muted">Jupyter notebooks with advanced code recipes</Text>
        </div>
        <ArrowUpRight class="size-4 text-muted transition-colors group-hover:text-accent" />
      </a>
    </div>
  </div>
</Page>
