<script lang="ts">
  import { ArrowLeft, ArrowUpRight, FileText } from 'lucide-svelte';
  import { Page, Text } from '../primitives';
  import { caseStudies } from '../consts';

  type CaseStudy = (typeof caseStudies)[number];
  let selectedStudy = $state<CaseStudy | null>(null);
</script>

<Page title="Case Studies" showTime contentClass="flex flex-col gap-0">
  <div class="mb-8 border-b border-line"></div>

  {#if selectedStudy}
    <div class="flex flex-col gap-4">
      <div class="flex flex-wrap items-center justify-between gap-3 border-b border-line pb-4">
        <button
          type="button"
          onclick={() => (selectedStudy = null)}
          class="inline-flex items-center gap-1.5 font-mono text-xs text-muted transition-colors hover:text-accent cursor-pointer"
        >
          <ArrowLeft class="size-3.5" />
          back to case studies
        </button>

        <a
          href={selectedStudy.driveUrl}
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center gap-1 border border-line bg-paper px-3 py-1.5 font-mono text-xs text-ink rounded-sm transition-colors hover:border-accent hover:text-accent"
        >
          open in google drive
          <ArrowUpRight class="size-3.5" />
        </a>
      </div>

      <div class="flex items-center gap-3 py-1">
        <div class="flex h-10 w-10 shrink-0 items-center justify-center overflow-hidden rounded-sm border border-line bg-white p-1.5">
          <img
            src={selectedStudy.logo}
            alt={selectedStudy.company}
            class="h-full w-full object-contain"
          />
        </div>
        <div class="flex flex-col">
          <Text type="heading" size="lg" color="black">{selectedStudy.title}</Text>
          <Text type="label" size="xs" color="muted">{selectedStudy.company}</Text>
        </div>
      </div>

      <div class="overflow-hidden rounded-sm border border-line bg-white">
        <iframe
          src={selectedStudy.embedUrl}
          title={selectedStudy.title}
          class="h-[75vh] w-full"
          allow="autoplay"
        ></iframe>
      </div>
    </div>
  {:else}
    <!-- Product Case Studies (embedded PDFs + Drive links) -->
    <div class="flex flex-col">
      {#each caseStudies as study (study.slug)}
        <div
          role="button"
          tabindex="0"
          onclick={() => (selectedStudy = study)}
          onkeydown={(e) => {
            if (e.key === 'Enter' || e.key === ' ') {
              e.preventDefault();
              selectedStudy = study;
            }
          }}
          class="group grid cursor-pointer grid-cols-[4rem_1fr_auto] items-center gap-5 border-b border-line py-5 transition-colors hover:bg-line/20"
        >
          <div class="flex h-16 w-16 shrink-0 items-center justify-center overflow-hidden rounded-sm border border-line bg-white p-2">
            <img
              src={study.logo}
              alt={study.company}
              class="h-full w-full object-contain"
            />
          </div>

          <div class="flex flex-col gap-1">
            <div class="flex items-center gap-2">
              <Text type="heading" size="xl" color="black">{study.title}</Text>
            </div>
            <Text type="label" size="xs" color="accent">{study.company}</Text>
            <Text type="paragraph" size="sm" color="black" class="mt-0.5">
              {study.description}
            </Text>
            <div class="mt-1 flex items-center gap-3">
              <span class="inline-flex items-center gap-1 font-mono text-xs text-muted group-hover:text-accent transition-colors">
                <FileText class="size-3" />
                read here
              </span>
              <a
                href={study.driveUrl}
                target="_blank"
                rel="noopener noreferrer"
                onclick={(e) => e.stopPropagation()}
                class="inline-flex items-center gap-0.5 font-mono text-xs text-muted hover:text-accent transition-colors"
              >
                drive
                <ArrowUpRight class="size-3" />
              </a>
            </div>
          </div>

          <ArrowUpRight
            class="size-4 shrink-0 text-muted transition-colors group-hover:text-accent"
          />
        </div>
      {/each}
    </div>
  {/if}
</Page>
