<script>
  import { onMount } from "svelte";
  import fall from "$lib/assets/homepage/fall.webp?enhanced";
  import spring from "$lib/assets/homepage/spring.webp?enhanced";
  import summer from "$lib/assets/homepage/summer.webp?enhanced";
  import winter from "$lib/assets/homepage/winter.webp?enhanced";

  // seasonal banner
  const photos = {
    winter: {
      img: winter,
      alt: "winter until mar 21. check back in the spring :)",
    },
    spring: {
      img: spring,
      alt: "spring until jun 20. check back in the summer :)",
    },
    summer: {
      img: summer,
      alt: "summer until sep 22. check back in the fall :)",
    },
    fall: {
      img: fall,
      alt: "autumn until dec 21. check back in the winter :)",
    },
  };

  function seasonOf(d) {
    const md = (d.getMonth() + 1) * 100 + d.getDate();
    if (md >= 1221 || md <= 319) return "winter";
    if (md <= 620) return "spring";
    if (md <= 921) return "summer";
    return "fall";
  }

  const photo = $derived(photos[seasonOf(new Date())]);

  // music widget
  let albums = $state([]);
  let loading = false;

  const periods = [
    { label: "week", value: "7day" },
    { label: "month", value: "1month" },
    { label: "year", value: "12month" },
  ];
  let periodIndex = $state(0);

  async function fetchAlbums(period) {
    loading = true;
    try {
      const res = await fetch(`/api/lastfm?period=${period}`);
      if (res.ok) {
        albums = await res.json();
      }
    } catch (error) {
      console.error("Error fetching albums:", error);
    } finally {
      loading = false;
    }
  }

  async function cyclePeriod() {
    periodIndex = (periodIndex + 1) % periods.length;
    fetchAlbums(periods[periodIndex].value);
  }

  onMount(() => fetchAlbums(periods[0].value));

  // hobbies carousel
  const hobbies = [
    "taking photos of water",
    "struggling with barre chords",
    "upgrading vintage iPods",
    "reading (and editing) wikipedia",
    "overthinking Star Wars lore",
    "modding retro game consoles",
    "tinkering with my sffpc",
    "working in a kitchen",
    "finding the perfect cortado",
    "collecting more green decor",
  ];
  let personalIndex = $state(Math.floor(Math.random() * hobbies.length));

  function cyclePersonal() {
    personalIndex = (personalIndex + 1) % hobbies.length;
  }

  const colours = [
    "bg-lava",
    "bg-sunflower",
    "bg-leaf",
    "bg-sea",
    "bg-lavender",
  ];
</script>

<svelte:head>
  <title>adi</title>
</svelte:head>
<div id="aboutContent" class="underline-offset-4">
  <enhanced:img
    id="banner"
    class="w-full rounded-sm shadow-sm shadow-rock"
    src={photo.img}
    sizes="(min-width: 704px) 672px, calc(100vw - 2rem)"
    alt={photo.alt}
    title={photo.alt}
  />
  <div id="bodyText">
    <p class="font-departure text-[22px]">
      <span
        class="group/hello relative inline-block cursor-pointer underline decoration-leaf/60 decoration-dashed [font-size:inherit]"
      >
        Hello there
        <span
          class="pointer-events-none absolute bottom-full left-1/2 z-50 mb-2 hidden w-40 -translate-x-1/2 rounded-md p-1 shadow-lg group-hover/hello:block"
        >
          <img
            src="/images/hellothere.gif"
            alt="can you tell i like star wars?"
            class="h-auto w-full rounded-sm"
          />
        </span>
      </span>, I'm Aditya!
    </p>
    <p>
      Currently freelancing & sidequesting! Previously worked on clinical AI
      features, OIDC passkey integrations, and multimodal context pools for AI
      agents.
    </p>
    <p>
      Excited about agent context systems, harnesses, memory, and AI in genome
      annotation.
    </p>
    <!-- <span
      >Even more previously:
      <ul class="list-inside list-disc">
        <li>Annotated bacteriophage genomes</li>
        <li>Studied the fairness of AI vision models in medical imaging</li>
        <li>Taught C for two years</li>
        <li>Was a resident assistant for rambunctious first-years</li>
        <li>
          Studied CS, biology, and neuroscience at umass / amherst college
        </li>
      </ul>
    </span> -->
    <p>
      When I'm not at a screen, you can find me
      <button
        id="hobbieswidget"
        type="button"
        class="bg-transparent font-inherit inline cursor-pointer select-none border-none p-0 text-left align-baseline font-departure underline decoration-sunflower/60 duration-200 hover:text-sunflower"
        onclick={cyclePersonal}
      >
        {hobbies[personalIndex]}
      </button>.
    </p>
  </div>

  <div id="musicwidget" class="my-5">
    <p class="mb-1 pb-1">
      Favourite albums this
      <button
        id="periodCycle"
        type="button"
        class="bg-transparent inline cursor-pointer select-none border-none p-0 text-left
  align-baseline font-departure underline decoration-leaf/60 duration-200 hover:text-leaf"
        onclick={cyclePeriod}
      >
        {periods[periodIndex].label}
      </button>:
    </p>
    <hr class="my-1 border-t-2 border-t-hwhite/5" />

    <div id="albumdisplay" class="flex flex-col gap-0.5 font-departure">
      {#each albums as album}
        <a
          href={album.url}
          target="_blank"
          rel="noreferrer"
          class="group flex items-center gap-2 rounded-md py-[0px]"
        >
          {#if album.cover}
            <img
              src={album.cover}
              alt="{album.title} cover"
              class="h-8 w-8 flex-shrink-0 rounded-sm object-cover shadow-sm"
            />
          {:else}
            <div
              class="flex h-8 w-8 flex-shrink-0 items-center justify-center rounded bg-rock text-xs text-cliff"
            >
              cvr
            </div>
          {/if}
          <div class="grid min-w-0 flex-1 grid-cols-3">
            <p
              class="col-span-2 my-1 truncate py-1 text-left text-xs text-chalk group-hover:text-leaf"
            >
              {album.title}
            </p>
            <p class="my-1 truncate py-1 text-right text-xs text-cliff">
              <span class="font-neon">—</span>
              {album.artist}{album.album ? ` - ${album.album}` : ""}
            </p>
          </div>
        </a>
      {/each}
    </div>
  </div>

  <div id="linkswidget" class="my-5 space-x-0">
    <a
      href="/resume"
      target="_blank"
      class="fa-solid fa-square-poll-horizontal fa-sm"
      aria-label="Resume"
    ></a>
    <a
      href="https://github.com/adityanaithani"
      target="_blank"
      class="fa-brands fa-square-github fa-sm"
      aria-label="GitHub"
    ></a>
    <a
      href="https://linkedin.com/in/anaithani/"
      target="_blank"
      class="fa-brands fa-linkedin fa-sm"
      aria-label="LinkedIn"
    ></a>
    <a
      href="https://x.com/adinaithani"
      target="_blank"
      class="fa-brands fa-square-x-twitter fa-sm"
      aria-label="X (Twitter)"
    ></a>
    <a
      href="mailto:aditya.naith@protonmail.com"
      target="_blank"
      class="fa-solid fa-square-envelope fa-sm"
      aria-label="Email"
    ></a>
    <a
      href="https://www.last.fm/user/onionleg"
      target="_blank"
      class="fa-brands fa-square-lastfm fa-sm"
      aria-label="Last.fm"
    ></a>
    <a
      href="https://letterboxd.com/adityanaithani"
      target="_blank"
      class="fa-brands fa-square-letterboxd fa-sm"
      aria-label="Letterboxd"
    ></a>
  </div>
</div>
