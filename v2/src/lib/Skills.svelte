<script lang="ts">
  import { Page, Text } from './primitives';

  const SKILL_CATEGORIES = [
    {
      title: "Product & Strategy",
      skills: [
        "0→1 Development",
        "Product Strategy",
        "Roadmapping",
        "PRDs & Spec Writing",
        "User Research & Interviews",
        "Growth Funnels & A/B Testing",
        "Stakeholder Management",
      ],
    },
    {
      title: "Product Tools & Agile",
      skills: [
        "Figma (UI/UX Design)",
        "Jira & Linear",
        "Amplitude & Mixpanel",
        "Agile & Scrum",
        "Notion & Confluence",
      ],
    },
    {
      title: "Core Technical Stack",
      skills: [
        "TypeScript & JavaScript",
        "Python",
        "SQL",
        "React",
        "Next.js",
        "Node.js",
        "REST APIs",
      ],
    },
    {
      title: "Cloud & Infrastructure",
      skills: [
        "AWS (EC2, S3, Lambda)",
        "Vercel",
        "Docker & Kubernetes",
        "PostgreSQL & MongoDB",
        "Redis",
      ],
    },
    {
      title: "System Architecture",
      skills: [
        "System Design",
        "Apache Kafka",
        "Distributed Systems",
        "Microservices",
        "Scalable Architectures",
      ],
    },
    {
      title: "AI, ML & Data",
      skills: [
        "PyTorch & TensorFlow",
        "Scikit-learn",
        "HuggingFace",
        "Pandas & NumPy",
        "Claude & Anthropic API",
        "Tableau & Jupyter",
      ],
    },
  ];
</script>

<Page title="Skills" lead="Technical capabilities, product tools, and systems architecture." contentClass="flex flex-col gap-8">
  <div class="mb-4 border-b border-line"></div>

  <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
    {#each SKILL_CATEGORIES as category (category.title)}
      <div class="border border-line rounded-sm p-6 flex flex-col gap-4 transition-colors hover:bg-line/20">
        <Text type="heading" size="xl" color="black">{category.title}</Text>
        <div class="flex flex-wrap gap-2">
          {#each category.skills as skill (skill)}
            <div class="border border-line bg-paper px-3 py-1.5 text-xs font-mono text-ink rounded-sm hover:border-accent transition-colors">
              {skill}
            </div>
          {/each}
        </div>
      </div>
    {/each}
  </div>
</Page>
