<script lang="ts">
  import { ArrowUpRight } from 'lucide-svelte';
  import { Page, Text } from './primitives';
  import { experiences } from './consts';
</script>

<Page title="Experience" lead="Previous roles, internships, and initiatives." contentClass="flex flex-col gap-0">
  <div class="mb-8 border-b border-line"></div>

  <div class="flex flex-col">
    {#each experiences as exp (exp.company + exp.title)}
      <a
        href={exp.link}
        target="_blank"
        rel="noopener noreferrer"
        class="group grid grid-cols-[5rem_1fr] gap-6 py-6 transition-colors hover:bg-line/20"
      >
        <div class="w-20 h-20 bg-line/20 border border-line rounded-sm overflow-hidden flex items-center justify-center p-1 bg-white">
          {#if exp.logo}
            <img src={exp.logo} alt={exp.company} class="w-full h-full object-contain" />
          {:else}
            <Text type="label" size="xs" color="muted">LOGO</Text>
          {/if}
        </div>
        <div class="flex flex-col gap-1.5 justify-center">
          <div class="flex items-center gap-1">
            <Text type="heading" size="xl" color="black">{exp.company}</Text>
            <ArrowUpRight
              class="size-4 text-muted transition-colors group-hover:text-accent"
            />
          </div>
          <Text type="paragraph" size="xs" color="accent" class="font-mono">
            {exp.title}
          </Text>
          <Text type="paragraph" size="xs" color="muted" class="font-mono">
            {exp.period}
          </Text>
          <Text type="paragraph" size="sm" color="black" class="mt-1">
            {exp.description}
          </Text>
        </div>
      </a>
    {/each}
  </div>
</Page>
