<template>
  <figure
    class="mt-8 grid grid-cols-3 items-center gap-1 text-center leading-normal [container-type:inline-size]"
  >
    <figcaption class="col-start-2 row-start-2 text-[#222]">
      <img
        src="@/assets/images/logo/SitePhoto_logo.png"
        :alt="$t('sitephoto.story.diagram.logoAlt')"
        class="mx-auto block w-[clamp(90px,42cqi,140px)]"
      />
      <small class="text-[11px] tracking-[0.12em]">{{
        $t("sitephoto.story.diagram.caption")
      }}</small>
    </figcaption>

    <div v-for="node in nodes" :key="node.key" :class="node.position">
      <svg
        class="mx-auto block aspect-square w-[clamp(44px,14cqi,68px)] rounded-full bg-[#f9d236] stroke-current p-[clamp(10px,3.4cqi,16px)] text-[#362e1c] [fill:none] [stroke-linecap:round] [stroke-linejoin:round] [stroke-width:1.6]"
        viewBox="0 0 24 24"
        aria-hidden="true"
        focusable="false"
      >
        <path v-for="d in node.paths" :key="d" :d="d" />
        <circle v-if="node.hasCircle" cx="12" cy="13" r="3.5" />
      </svg>
      <strong class="mt-1.5 block text-[clamp(14px,3.5cqi,18px)] text-[#222]">{{
        $t(`sitephoto.story.diagram.${node.key}.title`)
      }}</strong>
      <p
        class="mx-auto mt-[3px] max-w-[13em] text-[clamp(12px,2.8cqi,14px)] leading-normal"
      >
        {{ $t(`sitephoto.story.diagram.${node.key}.text`) }}
      </p>
    </div>

    <span
      v-for="position in arrows"
      :key="position"
      class="relative aspect-square w-[clamp(30px,12cqi,60px)] place-self-center rounded-tr-full border-r-2 border-t-2 border-[#888]"
      :class="position"
      aria-hidden="true"
    >
      <i
        class="absolute -right-[5px] bottom-0 h-2 w-2 rotate-45 border-b-2 border-r-2 border-[#888]"
      />
    </span>
  </figure>
</template>

<script>
  export default {
    data() {
      return {
        nodes: [
          {
            key: "owner",
            position: "col-start-2 row-start-1",
            paths: ["m3 11 9-8 9 8M5 10v11h5v-6h4v6h5V10"],
          },
          {
            key: "designer",
            position: "col-start-3 row-start-2",
            paths: ["m4 16-1 5 5-1L21 7l-4-4L4 16Z", "m14 6 4 4M4 16l4 4"],
          },
          {
            key: "sitephoto",
            position: "col-start-2 row-start-3",
            paths: [
              "M5 7h3l2-3h4l2 3h3a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V9a2 2 0 0 1 2-2Z",
            ],
            hasCircle: true,
          },
          {
            key: "charity",
            position: "col-start-1 row-start-2",
            paths: [
              "M12 20 4.6 12.6a4.6 4.6 0 0 1 6.5-6.5l.9.9.9-.9a4.6 4.6 0 0 1 6.5 6.5L12 20Z",
            ],
          },
        ],
        arrows: [
          "col-start-3 row-start-1 top-[3cqi] left-[-9cqi]",
          "col-start-3 row-start-3 top-[-3cqi] left-[-9cqi] rotate-90",
          "col-start-1 row-start-3 top-[-3cqi] left-[9cqi] rotate-180",
        ],
      };
    },
  };
</script>
