<script lang="ts">
  import type { Snippet } from "svelte";
  import { onMount } from "svelte";
  import { Text } from "../Text";
  import Debug from "./Debug.svelte";
  import { debugStore } from "../../debugStore";
  import {
    deviceType,
    initBreakpointListener,
    initScrollListener,
  } from "../../deviceStore";
  import { isDebugEnabled } from "../../utils";

  let { children, path } = $props<{ children?: Snippet; path: string }>();

  let homeLink: HTMLAnchorElement | null = $state(null);
  let experienceLink: HTMLAnchorElement | null = $state(null);
  let skillsLink: HTMLAnchorElement | null = $state(null);
  let projectsLink: HTMLAnchorElement | null = $state(null);
  let caseStudiesLink: HTMLAnchorElement | null = $state(null);
  let claudeMaxingLink: HTMLAnchorElement | null = $state(null);
  let componentsLink: HTMLAnchorElement | null = $state(null);
  let navEl: HTMLElement | null = $state(null);
  let indicatorStyle = $state("top: 0px; height: 0px;");

  const isExperiencePath = (p: string) => p === "/experience" || p.startsWith("/experience/");
  const isSkillsPath = (p: string) => p === "/skills" || p.startsWith("/skills/");
  const isProjectsPath = (p: string) => p === "/projects" || p.startsWith("/projects/");
  const isCaseStudiesPath = (p: string) => p === "/case-studies" || p.startsWith("/case-studies/");
  const isClaudeMaxingPath = (p: string) => p === "/claude-maxing" || p.startsWith("/claude-maxing/");

  const updateIndicator = () => {
    const activeLink =
      path === "/" ? homeLink : isExperiencePath(path) ? experienceLink : isSkillsPath(path) ? skillsLink : isProjectsPath(path) ? projectsLink : isCaseStudiesPath(path) ? caseStudiesLink : isClaudeMaxingPath(path) ? claudeMaxingLink : componentsLink;
    if (activeLink && navEl) {
      const linkRect = activeLink.getBoundingClientRect();
      const navRect = navEl.getBoundingClientRect();
      indicatorStyle = `top: ${linkRect.top - navRect.top}px; height: ${linkRect.height}px;`;
    }
  };

  $effect(() => {
    // Re-measure whenever the path or link refs change.
    path;
    homeLink;
    experienceLink;
    skillsLink;
    projectsLink;
    caseStudiesLink;
    claudeMaxingLink;
    componentsLink;
    navEl;
    updateIndicator();
  });

  $effect(() => {
    const onPop = () => {
      debugStore.set(isDebugEnabled());
    };
    window.addEventListener("popstate", onPop);
    return () => window.removeEventListener("popstate", onPop);
  });

  onMount(() => {
    const stopBreakpoints = initBreakpointListener();
    const stopScroll = initScrollListener();
    return () => {
      stopBreakpoints();
      stopScroll();
    };
  });
</script>

{#if $debugStore}
  <Debug />
{/if}

<div class="relative min-h-screen">
  {#if $deviceType === "desktop"}
    <!-- Desktop sidebar: fixed at 1/8 -->
    <aside
      class="fixed top-0 left-[12.5%] z-10 h-screen w-[12.5%] border-r border-line px-4 py-20"
    >
      <nav bind:this={navEl} class="relative flex flex-col items-start gap-0 text-left w-fit ml-auto">
        <!-- Animated active indicator -->
        <div
          class="absolute -left-3 top-0 w-0.5 bg-accent transition-all duration-300 ease-out"
          style={indicatorStyle}
        ></div>

        <Text
          type="paragraph"
          size="sm"
          color={path === "/" ? "accent" : "black"}
          links={path !== "/"}
          class="w-full"
        >
          <a
            bind:this={homeLink}
            href="/"
            class={path === "/" ? "no-underline" : ""}>home</a
          >
        </Text>

        <Text
          type="paragraph"
          size="sm"
          color={isExperiencePath(path) ? "accent" : "black"}
          links={!isExperiencePath(path)}
          class="w-full"
        >
          <a
            bind:this={experienceLink}
            href="/experience"
            class={isExperiencePath(path) ? "no-underline" : ""}>experience</a
          >
        </Text>

        <Text
          type="paragraph"
          size="sm"
          color={isSkillsPath(path) ? "accent" : "black"}
          links={!isSkillsPath(path)}
          class="w-full"
        >
          <a
            bind:this={skillsLink}
            href="/skills"
            class={isSkillsPath(path) ? "no-underline" : ""}>skills</a
          >
        </Text>

        <Text
          type="paragraph"
          size="sm"
          color={isProjectsPath(path) ? "accent" : "black"}
          links={!isProjectsPath(path)}
          class="w-full"
        >
          <a
            bind:this={projectsLink}
            href="/projects"
            class={isProjectsPath(path) ? "no-underline" : ""}>projects</a
          >
        </Text>

        <Text
          type="paragraph"
          size="sm"
          color={isCaseStudiesPath(path) ? "accent" : "black"}
          links={!isCaseStudiesPath(path)}
          class="w-full"
        >
          <a
            bind:this={caseStudiesLink}
            href="/case-studies"
            class={isCaseStudiesPath(path) ? "no-underline" : ""}>case studies</a
          >
        </Text>

        <Text
          type="paragraph"
          size="sm"
          color={isClaudeMaxingPath(path) ? "accent" : "black"}
          links={!isClaudeMaxingPath(path)}
          class="w-full"
        >
          <a
            bind:this={claudeMaxingLink}
            href="/claude-maxing"
            class={isClaudeMaxingPath(path) ? "no-underline" : ""}>claude maxing</a
          >
        </Text>

        {#if $debugStore}
          <Text
            type="paragraph"
            size="sm"
            color={path === "/xyz" ? "accent" : "black"}
            links={path !== "/xyz"}
            class="w-full"
          >
            <a
              bind:this={componentsLink}
              href="/xyz"
              class={path === "/xyz" ? "no-underline" : ""}>components</a
            >
          </Text>
        {/if}
      </nav>
    </aside>
  {:else}
    <!-- Mobile/Tablet top nav -->
    <nav
      class="fixed top-0 left-0 right-0 z-10 flex items-center justify-between border-b border-line bg-paper/95 px-4 py-4 backdrop-blur"
    >
      <div class="flex items-center gap-4">
        <Text
          type="paragraph"
          size="sm"
          color={path === "/" ? "accent" : "black"}
          links={path !== "/"}
        >
          <a href="/" class={path === "/" ? "no-underline" : ""}>home</a>
        </Text>

        <Text
          type="paragraph"
          size="sm"
          color={isExperiencePath(path) ? "accent" : "black"}
          links={!isExperiencePath(path)}
        >
          <a href="/experience" class={isExperiencePath(path) ? "no-underline" : ""}>experience</a>
        </Text>

        <Text
          type="paragraph"
          size="sm"
          color={isSkillsPath(path) ? "accent" : "black"}
          links={!isSkillsPath(path)}
        >
          <a href="/skills" class={isSkillsPath(path) ? "no-underline" : ""}>skills</a>
        </Text>

        <Text
          type="paragraph"
          size="sm"
          color={isProjectsPath(path) ? "accent" : "black"}
          links={!isProjectsPath(path)}
        >
          <a href="/projects" class={isProjectsPath(path) ? "no-underline" : ""}>projects</a>
        </Text>

        <Text
          type="paragraph"
          size="sm"
          color={isCaseStudiesPath(path) ? "accent" : "black"}
          links={!isCaseStudiesPath(path)}
        >
          <a href="/case-studies" class={isCaseStudiesPath(path) ? "no-underline" : ""}>case studies</a
          >
        </Text>

        <Text
          type="paragraph"
          size="sm"
          color={isClaudeMaxingPath(path) ? "accent" : "black"}
          links={!isClaudeMaxingPath(path)}
        >
          <a href="/claude-maxing" class={isClaudeMaxingPath(path) ? "no-underline" : ""}>claude maxing</a>
        </Text>

        {#if $debugStore}
          <Text
            type="paragraph"
            size="sm"
            color={path === "/xyz" ? "accent" : "black"}
            links={path !== "/xyz"}
          >
            <a href="/xyz" class={path === "/xyz" ? "no-underline" : ""}
              >components</a
            >
          </Text>
        {/if}
      </div>
    </nav>
  {/if}

  <!-- Main content: centered as if there's no sidebar -->
  <div class="relative {$deviceType === 'desktop' ? 'pt-0' : 'pt-16'}">
    {@render children?.()}
  </div>
</div>
