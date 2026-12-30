<script setup lang="ts">
import { businessInfo } from '~/data/business'

const config = useRuntimeConfig()
const requestUrl = useRequestURL()
const siteOrigin = requestUrl.origin || config.public.siteUrl
const canonicalUrl = `${siteOrigin}/`
const ogImageUrl = `${siteOrigin}/images/logo.jpg`

useSeoMeta({
  title: `${businessInfo.name} | سيبها لناسها`,
  description: businessInfo.tagline,
  keywords:
    'الزناتي لنقل ورفع الأثاث, شركة الزناتي, نقل موبيليا الاسكندرية, نقل اثاث الاسكندرية, ونش هيدروليك, تغليف الاثاث, فك وتركيب اثاث',
  ogSiteName: businessInfo.fullName,
  ogLocale: 'ar_AR',
  ogType: 'website',
  ogUrl: canonicalUrl,
  ogTitle: `${businessInfo.name} | سيبها لناسها`,
  ogDescription: businessInfo.tagline,
  ogImage: ogImageUrl,
  ogImageWidth: 1200,
  ogImageHeight: 1200,
  ogImageAlt: businessInfo.fullName,
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessInfo.name} | سيبها لناسها`,
  twitterDescription: businessInfo.tagline,
  twitterImage: ogImageUrl,
})

useHead({
  link: [{ rel: 'canonical', href: canonicalUrl }],
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({
        '@context': 'https://schema.org',
        '@type': 'MovingCompany',
        name: businessInfo.fullName,
        description: businessInfo.tagline,
        url: canonicalUrl,
        logo: ogImageUrl,
        image: ogImageUrl,
        telephone: ['+201128304458', '+201286093022'],
        priceRange: '$$',
        address: {
          '@type': 'PostalAddress',
          streetAddress: 'الإسكندرية، مصر',
          postalCode: '21500',
          addressLocality: 'الإسكندرية',
          addressRegion: 'الإسكندرية',
          addressCountry: 'EG',
        },
        geo: {
          '@type': 'GeoCoordinates',
          latitude: 31.2001,
          longitude: 29.9187,
        },
        areaServed: [
          { '@type': 'City', name: 'الإسكندرية' },
          { '@type': 'Country', name: 'مصر' },
        ],
        openingHoursSpecification: [
          {
            '@type': 'OpeningHoursSpecification',
            dayOfWeek: [
              'Monday',
              'Tuesday',
              'Wednesday',
              'Thursday',
              'Friday',
              'Saturday',
              'Sunday',
            ],
            opens: '00:00',
            closes: '23:59',
          },
        ],
      }),
    },
  ],
})
</script>

<template>
  <div>
    <HeroSection />
    <ServicesSection />
    <GallerySection />
    <WhyUsSection />
    <ProcessSection />
    <TestimonialsSection />
    <ArticlesSection />
    <ContactSection />
  </div>
</template>
