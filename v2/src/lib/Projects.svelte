<script lang="ts">
  import { ArrowUpRight } from 'lucide-svelte';
  import { Page, Text } from './primitives';
  import { projects } from './consts';
</script>

<Page title="Projects" showTime contentClass="flex flex-col gap-0">
  <div class="mb-8 border-b border-line"></div>

  <div class="flex flex-col">
    {#each projects as project (project.name)}
      <a
        href={project.link}
        target="_blank"
        rel="noopener noreferrer"
        class="group grid grid-cols-[5rem_1fr] gap-6 py-6 transition-colors hover:bg-line/20"
      >
        <div class="w-20 h-20 bg-line/20 border border-line rounded-sm overflow-hidden flex items-center justify-center">
          {#if project.cover}
            <img src={project.cover} alt={project.name} class="w-full h-full object-cover" />
          {:else}
            <Text type="label" size="xs" color="muted">IMG</Text>
          {/if}
        </div>
        <div class="flex flex-col gap-1.5 justify-center">
          <div class="flex items-center gap-1">
            <Text type="heading" size="xl" color="black">{project.name}</Text>
            <ArrowUpRight
              class="size-4 text-muted transition-colors group-hover:text-accent"
            />
          </div>
          <Text type="paragraph" size="sm" color="black">
            {project.description}
          </Text>
        </div>
      </a>
    {/each}
  </div>
</Page>
