<template>
  <footer class="bg-black px-4 pt-16 text-white">
    <div class="dh-container space-y-16">
      <div class="grid grid-cols-1 gap-10 md:grid-cols-4">
        <section class="text-center md:text-left">
          <h4 class="mb-3 text-sm font-bold text-[#A3A3A3]">
            {{ $t("footer.contactTitle") }}
          </h4>
          <address class="space-y-1 text-base not-italic text-gray-300">
            <p
              v-for="detail in contactDetails"
              :key="detail.labelKey"
              class="flex flex-col text-sm"
            >
              <span class="text-xs uppercase tracking-[0.3em] text-gray-500">
                {{ $t(detail.labelKey) }}
              </span>
              <a
                v-if="detail.href"
                :href="detail.href"
                class="font-semibold transition hover:text-yellow-500"
              >
                {{ detail.value }}
              </a>
              <span v-else>{{ detail.value }}</span>
            </p>
          </address>
        </section>

        <nav class="text-center md:text-left" aria-label="Footer navigation">
          <h4 class="mb-3 text-sm font-bold text-[#A3A3A3]">
            {{ $t("footer.navigationTitle") }}
          </h4>
          <ul class="space-y-2 text-[#858585]">
            <li v-for="(link, index) in navLinks" :key="index">
              <a
                :href="link.href"
                class="transition-colors hover:text-yellow-500"
              >
                {{ $t(link.labelKey) }}
              </a>
            </li>
          </ul>
        </nav>

        <section class="text-center md:col-span-2 md:text-left">
          <h4 class="mb-4 text-sm font-bold text-[#A3A3A3]">
            {{ $t("footer.ctaHeading") }}
          </h4>
          <a
            :href="`mailto:${brandLink.email}`"
            class="break-all text-2xl font-bold text-[#B8B8B8] transition-colors hover:text-yellow-500 md:text-4xl"
            >{{ brandLink.email }}</a
          >
          <div class="mt-8">
            <p class="mb-2 text-sm text-[#A3A3A3]">
              {{ $t("footer.socialHeading") }}
            </p>
            <ul
              class="flex flex-wrap justify-center gap-2 md:justify-start"
              aria-label="Social media links"
            >
              <li v-for="link in socialLinks" :key="link.label">
                <a
                  :href="link.href"
                  class="group flex h-9 w-9 items-center justify-center transition"
                  target="_blank"
                  rel="noopener"
                >
                  <img
                    :src="iconSources[link.icon]"
                    :alt="link.label"
                    class="object-contain opacity-[0.52] transition group-hover:opacity-80"
                  />
                </a>
              </li>
            </ul>
          </div>
        </section>
      </div>

      <section class="space-y-6">
        <h1
          class="text-4xl font-bold tracking-tight text-[#424242] md:text-6xl lg:text-8xl"
        >
          {{ $t("footer.tagline") }}
        </h1>
        <div
          class="flex flex-col border-t border-[#333333] py-4 text-center text-xs text-[#666666] md:text-sm"
        >
          <small class="my-2 md:my-0">
            {{ $t("footer.copyright") }}
          </small>
        </div>
      </section>
    </div>
  </footer>
</template>

<script>
  import InstagramIcon from "@/assets/icons/Instagram.svg";
  import YoutubeIcon from "@/assets/icons/Youtube.svg";
  import LineIcon from "@/assets/icons/Line.svg";
  import BehanceIcon from "@/assets/icons/Behance.svg";
  import { BRAND_LINK } from "@/constants/link.js";

  export default {
    name: "AppFooter",
    data() {
      return {
        brandLink: BRAND_LINK,
        navLinks: [
          { labelKey: "footer.nav.siteshot", href: "/siteshot" },
          { labelKey: "footer.nav.sitenear", href: "/sitenear" },
          { labelKey: "footer.nav.siteecho", href: "/siteecho" },
          {
            labelKey: "footer.nav.app",
            href: BRAND_LINK.website,
          },
          { labelKey: "footer.nav.notebook", href: "/notebook" },
          { labelKey: "footer.nav.photography", href: "/sitephoto" },
        ],
        contactDetails: [
          {
            labelKey: "footer.contact.email",
            value: BRAND_LINK.email,
            href: `mailto:${BRAND_LINK.email}`,
          },
        ],
        iconSources: {
          instagram: InstagramIcon,
          youtube: YoutubeIcon,
          line: LineIcon,
          behance: BehanceIcon,
        },
      };
    },
    computed: {
      instagramHref() {
        const path = this.$route.path;
        if (path.startsWith("/sitephoto")) {
          return BRAND_LINK.instagram.sitephoto;
        }
        if (path.startsWith("/siteshot")) {
          return BRAND_LINK.instagram.siteshot;
        }
        if (path.startsWith("/sitenear")) {
          return BRAND_LINK.instagram.sitenear;
        }
        if (path === "/" || path.startsWith("/application")) {
          return BRAND_LINK.instagram.kaiji;
        }
        return BRAND_LINK.instagram.default;
      },
      socialLinks() {
        return [
          {
            label: "YouTube",
            href: BRAND_LINK.youtube,
            icon: "youtube",
          },
          {
            label: "Instagram",
            href: this.instagramHref,
            icon: "instagram",
          },
          {
            label: "Behance",
            href: BRAND_LINK.behance,
            icon: "behance",
          },
          // {
          //   label: "LINE",
          //   href: BRAND_LINK.line,
          //   icon: "line",
          // },
        ];
      },
    },
  };
</script>

<style scoped></style>
