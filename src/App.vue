<template>
  <div class="site-shell">
    <header class="topbar" :class="{ scrolled: hasScrolled }">
      <a class="brand" href="#home" aria-label="EITS Travel home">
        <img src="/assets/logo.png" alt="EITS Travel logo" />
        <span>EITS Travel</span>
      </a>

      <nav class="desktop-nav" aria-label="Primary navigation">
        <a v-for="item in navItems" :key="item.href" :href="item.href">{{ item.label }}</a>
      </nav>

      <div class="header-actions">
        <a class="facebook-link" :href="facebookUrl" target="_blank" rel="noreferrer" aria-label="EITS Travel on Facebook">
          <Facebook :size="22" fill="currentColor" aria-hidden="true" />
        </a>
        <a class="call-chip" :href="`tel:+86${phone}`">
          <Phone :size="18" />
          <span>{{ phone }}</span>
        </a>
      </div>
    </header>

    <main id="home">
      <section class="hero" aria-label="EITS Travel highlights">
        <div
          v-for="(slide, index) in heroSlides"
          :key="slide.src"
          class="hero-slide"
          :class="{ active: activeSlide === index }"
        >
          <img :src="slide.src" :alt="slide.alt" />
        </div>
        <div class="hero-scrim"></div>
        <div class="hero-copy reveal">
          <p class="eyebrow">Established 2011</p>
          <h2 style="color: antiquewhite;">China travel expertise with a national service network.</h2>
          <p>
            EITS Travel is built from Guangdong Guangda International Travel Service:
            a licensed outbound travel operator, China Top Ten Brand honoree, and
            trusted partner for Chinese travelers, groups, and business travel.
          </p>
          <div class="hero-actions">
            <a class="primary-btn" href="#packages">Explore Services</a>
            <a class="secondary-btn" :href="whatsappUrl">WhatsApp Us</a>
          </div>
        </div>
        <div class="hero-dots" aria-label="Carousel pagination">
          <button
            v-for="(_, index) in heroSlides"
            :key="index"
            :class="{ active: activeSlide === index }"
            :aria-label="`Show slide ${index + 1}`"
            @click="activeSlide = index"
          ></button>
        </div>
      </section>

      <section id="about" class="section about-grid reveal">
        <div class="section-copy">
          <p class="eyebrow">About EITS Travel</p>
          <h2>Guangdong Guangda International Travel Service, presented in English.</h2>
          <p>
            Founded in 2011 with outbound travel license L-GD-CJ00520, the company
            has grown from Guangzhou headquarters into a travel service network covering
            Shanghai, Chengdu, Shenzhen, Dongguan, Foshan, Changsha, Xiamen, Hangzhou,
            Tianjin, Guizhou, Gansu, Jiangxi, and many Guangdong cities.
          </p>
          <div class="stats">
            <div><strong>300+</strong><span>service outlets</span></div>
            <div><strong>10M+</strong><span>annual travelers served</span></div>
            <div><strong>L-GD-CJ00520</strong><span>outbound license</span></div>
          </div>
        </div>
        <article class="leader-card">
          <div class="portrait-frame">
            <img src="/assets/labeled/chairman_portrait_zhang_jing_01.jpg" alt="Chairman Zhang Jing" />
          </div>
          <div>
            <p class="eyebrow">Leadership</p>
            <h3>Zhang Jing</h3>
            <p>
              Chairman of the travel group, with a journey from licensed guide to travel
              entrepreneur and group leadership.
            </p>
          </div>
        </article>
      </section>

      <section class="section pdf-feature reveal">
        <div class="pdf-copy">
          <p class="eyebrow">EITS Travel  Insight</p>
          <h2>Organized for high-volume travel service.</h2>
          <p>
            EITS Travel runs through a practical operating system: leadership sets
            direction, the general office coordinates execution, and specialist teams
            handle administration, operations, reception, and product development.
            This structure helps travelers get faster responses, clearer routing,
            reliable guide support, and coordinated service from inquiry to return.
          </p>
        </div>
        <figure class="visual-frame">
          <div class="org-visual" aria-label="Rebuilt EITS Travel organization chart in English">
            <div class="org-node org-root">General Manager</div>
            <div class="org-node org-office">General Office</div>
            <div class="org-lanes">
              <div v-for="group in orgGroups" :key="group.name" class="org-group">
                <div class="org-node org-head">{{ group.name }}</div>
                <div class="org-children">
                  <span v-for="child in group.children" :key="child">{{ child }}</span>
                </div>
              </div>
            </div>
          </div>
        </figure>
      </section>

      <section class="section pdf-feature reverse reveal">
        <div class="pdf-copy">
          <p class="eyebrow">Historical Insight</p>
          <h2>From guide experience to a national travel platform.</h2>
          <p>
            The company grew from frontline guide work into a licensed travel platform.
            Each stage added capability: tour planning, hotel resources, meeting service,
            outbound qualification, regional branches, and a broader partner network
            that now supports both leisure travelers and business groups.
          </p>
        </div>
        <figure class="visual-frame">
          <div class="timeline-visual" aria-label="Rebuilt EITS Travel company timeline in English">
            <article v-for="item in timelineItems" :key="item.period" class="timeline-item">
              <span>{{ item.period }}</span>
              <h3>{{ item.title }}</h3>
              <p>{{ item.text }}</p>
            </article>
          </div>
        </figure>
      </section>

      <section class="section honors-section reveal">
        <div class="section-heading">
          <p class="eyebrow">China Top Brand</p>
          <h2>Recognized travel brand, proven for trust and scale.</h2>
          <p>
            Trust matters in travel. EITS Travel presents a track record of industry
            recognition, association membership, credit standing, and long-term service
            reputation, giving customers and partners confidence when planning group
            tours, outbound journeys, and business travel programs.
          </p>
        </div>
        <figure class="wide-pdf-frame">
          <img src="/assets/pdf-pages/page-07.jpg" alt="EITS Travel China Top Ten Brand honors from PDF" loading="lazy" />
        </figure>
      </section>

      <section id="packages" class="section red-band reveal">
        <div class="section-heading">
          <p class="eyebrow">What We Do</p>
          <h2>End-to-end travel services for leisure, business, and groups.</h2>
        </div>
        <div class="service-grid">
          <article v-for="service in services" :key="service.title" class="service-card">
            <img :src="service.image" :alt="service.alt" loading="lazy" />
            <div>
              <component :is="service.icon" :size="26" />
              <h3>{{ service.title }}</h3>
              <p>{{ service.text }}</p>
            </div>
          </article>
        </div>
      </section>

      <section class="section product-proof reveal">
        <div class="section-heading">
          <p class="eyebrow">Product System</p>
          <h2>Curated destination products for outbound travelers.</h2>
        </div>
        <div class="product-grid">
          <article v-for="product in productCards" :key="product.title" class="product-card">
            <button type="button" @click="openLightbox(product.image, product.title)">
              <img :src="product.image" :alt="product.alt" loading="lazy" />
            </button>
            <div>
              <p class="eyebrow">{{ product.region }}</p>
              <h3>{{ product.title }}</h3>
              <p>{{ product.text }}</p>
            </div>
          </article>
        </div>
      </section>

      <section id="advantages" class="section split-section reveal">
        <div class="image-stack">
          <img src="/assets/display/office-reception.jpg" alt="EITS Travel service desk" />
          <img src="/assets/display/office-team.jpg" alt="EITS Travel office team" />
        </div>
        <div class="section-copy">
          <p class="eyebrow">Why Partners Choose Us</p>
          <h2>Reliable resources, transparent service, and stronger value.</h2>
          <ul class="check-list">
            <li>Qualified domestic and outbound travel operations.</li>
            <li>Global route sourcing with nationwide service capability.</li>
            <li>Transparent contracts, practical service, and quick supplier settlement.</li>
            <li>Digital marketing, membership sharing, and offline service support.</li>
          </ul>
        </div>
      </section>

      <section id="team" class="section team-section reveal">
        <div class="section-heading">
          <p class="eyebrow">Team And Branch Network</p>
          <h2>Route specialists for Southeast Asia, hotels, tickets, wellness, and custom travel.</h2>
          <p>
            Behind the network are operators with focused destination and service
            experience. Their roles cover ground handling, air-ticket resources,
            Guangdong hotel supply, wellness travel, Indonesia and Bali programs,
            and Thailand small-group service.
          </p>
        </div>
        <div class="team-grid">
          <article v-for="member in teamMembers" :key="member.name" class="team-card">
            <img :src="member.image" :alt="`${member.name} profile from PDF`" loading="lazy" />
            <div>
              <p class="eyebrow">{{ member.focus }}</p>
              <h3>{{ member.name }}</h3>
              <p>{{ member.summary }}</p>
              <a :href="`tel:${member.phone}`">{{ member.phone }}</a>
            </div>
          </article>
        </div>
      </section>

      <section id="gallery" class="section gallery-section reveal">
        <div class="section-heading">
          <p class="eyebrow">Gallery</p>
          <h2>Travel with us.</h2>
        </div>
        <div class="gallery-grid">
          <figure v-for="image in galleryImages" :key="image.src" class="gallery-card">
            <button type="button" @click="openLightbox(image.src, image.label)">
              <img :src="image.src" :alt="image.alt" loading="lazy" />
            </button>
            <figcaption>{{ image.label }}</figcaption>
          </figure>
        </div>
      </section>

      <section id="faq" class="section faq-section reveal">
        <div class="section-heading">
          <p class="eyebrow">FAQ</p>
          <h2>Planning with EITS Travel.</h2>
        </div>
        <div class="faq-list">
          <details v-for="faq in faqs" :key="faq.q">
            <summary>{{ faq.q }}</summary>
            <p>{{ faq.a }}</p>
          </details>
        </div>
      </section>
    </main>

    <footer id="contact" class="footer">
      <div class="footer-brand">
        <img src="/assets/logo.png" alt="EITS Travel logo" />
        <p>
          EITS Travel creates polished travel experiences for groups, families,
          businesses, and partners across China and worldwide destinations.
        </p>
      </div>
      <div>
        <h3>Quick Links</h3>
        <a v-for="item in navItems" :key="`footer-${item.href}`" :href="item.href">{{ item.label }}</a>
      </div>
      <div class="social-links">
        <h3>Social</h3>
        <a :href="facebookUrl" target="_blank" rel="noreferrer"><Facebook :size="18" aria-hidden="true" />Facebook</a>
        <a href="https://instagram.com" target="_blank" rel="noreferrer"><Instagram :size="18" aria-hidden="true" />Instagram</a>
        <a href="https://linkedin.com" target="_blank" rel="noreferrer"><Linkedin :size="18" aria-hidden="true" />LinkedIn</a>
      </div>
      <div>
        <h3>Address</h3>
        <p>Guangzhou, Guangdong, China</p>
        <a :href="`tel:+86${phone}`">{{ phone }}</a>
        <a href="mailto:eits0063@163.com">eits0063@163.com</a>
      </div>
      <section class="footer-codes">
        <h3>Scan to connect</h3>
        <ContactCodes @expand="openLightbox" />
      </section>
    </footer>

    <aside v-if="showCodes" class="floating-codes" aria-label="Scan to connect">
      <strong>Scan to connect</strong>
      <button type="button" aria-label="Close QR codes" @click="showCodes = false">
        <X :size="18" />
      </button>
      <ContactCodes @expand="openLightbox" />
    </aside>

    <a class="whatsapp-float" :href="whatsappUrl" target="_blank" rel="noreferrer" aria-label="Contact EITS Travel on WhatsApp">
      <svg width="36" height="36" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
        <path fill-rule="evenodd" d="M12 .5a11.45 11.45 0 0 0-9.94 17.14L.45 23.55l6.05-1.59A11.45 11.45 0 1 0 12 .5Zm0 1.94a9.51 9.51 0 1 1-4.9 17.66l-.35-.2-3.53.92.94-3.44-.23-.37A9.51 9.51 0 0 1 12 2.44Z"/>
        <path d="M8.2 6.4c-.32 0-.65.13-.92.43-.45.48-1.23 1.3-1.23 2.81 0 1.53 1.12 3.02 1.28 3.23.16.21 2.2 3.5 5.51 4.77 2.68 1.03 3.26.74 3.86.51.6-.23 1.94-1.03 2.2-2.04.27-1.02.27-1.32.19-1.5-.08-.17-.3-.25-.62-.41l-2.52-1.2c-.33-.12-.55-.18-.78.16l-1.13 1.39c-.2.23-.39.26-.72.1a9.27 9.27 0 0 1-4.12-3.61c-.18-.31 0-.48.15-.64.75-.85 1-1.19.8-1.67L9.2 6.82c-.17-.4-.4-.42-.58-.42Z"/>
      </svg>
    </a>

    <nav class="mobile-tabs" aria-label="Mobile navigation">
      <a v-for="item in mobileItems" :key="item.href" :href="item.href">
        <component :is="item.icon" :size="23" />
        <span>{{ item.label }}</span>
      </a>
    </nav>

    <div v-if="lightboxImage" class="lightbox" role="dialog" aria-modal="true" :aria-label="`Full screen image: ${lightboxTitle}`" @click.self="closeLightbox">
      <button class="lightbox-close" type="button" aria-label="Close full screen image" @click="closeLightbox">
        <X :size="28" />
      </button>
      <img :src="lightboxImage" :alt="lightboxTitle" />
      <p>{{ lightboxTitle }}</p>
    </div>
  </div>
</template>

<script setup>
import ContactCodes from './ContactCodes.vue'
import { computed, onMounted, onUnmounted, ref } from 'vue'
import {
  BriefcaseBusiness,
  Building2,
  Camera,
  CircleHelp,
  Compass,
  Facebook,
  Home,
  Images,
  Instagram,
  Landmark,
  Linkedin,
  Palmtree,
  Phone,
  Plane,
  Ship,
  Users,
  X,
} from 'lucide-vue-next'

const phone = '19128900116'
const facebookUrl = 'https://www.facebook.com/profile.php?id=61594406580244'
const showCodes = ref(true)
const hasScrolled = ref(false)
const activeSlide = ref(0)
const lightboxImage = ref('')
const lightboxTitle = ref('')
let slideTimer

const whatsappUrl = computed(() => `https://wa.me/86${phone}?text=Hello%20EITS%20Travel%2C%20I%20would%20like%20to%20plan%20a%20trip.`)

const navItems = [
  { label: 'Home', href: '#home' },
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#packages' },
  { label: 'Team', href: '#team' },
  { label: 'Gallery', href: '#gallery' },
  { label: 'FAQ', href: '#faq' },
]

const mobileItems = [
  { label: 'Home', href: '#home', icon: Home },
  { label: 'Services', href: '#packages', icon: Compass },
  { label: 'Gallery', href: '#gallery', icon: Images },
  { label: 'Contact', href: '#contact', icon: Phone },
]

const heroSlides = [
  { src: '/assets/pdf-pages/page-18.jpg', alt: 'EITS Travel annual traveler collage from PDF' },
  { src: '/assets/pdf-pages/page-17.jpg', alt: 'EITS Travel group tour photos from PDF' },
  { src: '/assets/pdf-pages/page-14.jpg', alt: 'EITS Travel digital tourism alliance event from PDF' },
  { src: '/assets/pdf-pages/page-07.jpg', alt: 'EITS Travel China Top Ten Brand honors from PDF' },
]

const services = [
  { icon: Plane, image: '/assets/ai-services/outbound-tours.png', alt: 'Chinese travelers receiving outbound tour support at the airport', title: 'Outbound and Domestic Tours', text: 'Russia, Europe, Southeast Asia, domestic China, and private group itineraries.' },
  { icon: Ship, image: '/assets/ai-services/cruise-charter.png', alt: 'Chinese family boarding a cruise with red luggage', title: 'Cruises and Charter Travel', text: 'Cruise programs, charter resources, island routes, and premium sea-based journeys.' },
  { icon: BriefcaseBusiness, image: '/assets/ai-services/corporate-travel.png', alt: 'Chinese business travelers arriving at a conference hotel', title: 'Corporate Travel', text: 'Business trips, conferences, meetings, exhibitions, and team-building travel.' },
  { icon: Landmark, image: '/assets/ai-services/study-visa.png', alt: 'Chinese family consulting a study tour and visa advisor', title: 'Study and Visa Support', text: 'Study tours, camps, overseas education support, destination planning, and visa coordination.' },
  { icon: Palmtree, image: '/assets/labeled/tour_product_poster_08.jpg', alt: 'Phuket custom travel poster extracted from PDF', title: 'Custom Experiences', text: 'Wellness stays, outdoor travel, yacht events, road trips, and bespoke itineraries.' },
  { icon: Building2, image: '/assets/display/office-reception.jpg', alt: 'EITS Travel office extracted from PDF', title: 'Partner Operations', text: 'Branch support, multi-brand operations, hotels, cars, ground handling, and transfers.' },
]

const orgGroups = [
  {
    name: 'Integrated Department',
    children: ['HR & Administration', 'Finance', 'Legal'],
  },
  {
    name: 'Operations Center',
    children: ['E-commerce', 'Peer Travel', 'Local Ground Handling', 'Chain Partners'],
  },
  {
    name: 'Reception Center',
    children: ['Dispatch', 'Customer Service', 'Tour Guides'],
  },
  {
    name: 'Product Center',
    children: ['Guangdong Routes', 'Domestic China', 'Outbound Travel', 'Destination Fun'],
  },
]

const timelineItems = [
  {
    period: '2005-2010',
    title: 'Guide Roots',
    text: 'Started from tour guiding and travel planning, building practical frontline service experience.',
  },
  {
    period: '2011-2016',
    title: 'Company Foundation',
    text: 'Guangzhou Guangda International Travel Service was formally established in 2011, then expanded into hotels and meeting services.',
  },
  {
    period: '2017-2019',
    title: 'Outbound Qualification',
    text: 'Won Guangdong credit recognition, gained outbound travel qualification, and opened branches including Shenzhen, Foshan, Chengdu, and Inner Mongolia.',
  },
  {
    period: '2020-2023',
    title: 'Rapid Branch Growth',
    text: 'Built a large branch network across Guangdong and beyond, with more than 100 branch and outlet openings in the period.',
  },
  {
    period: '2024-2025',
    title: 'National Expansion',
    text: 'Continued expansion across Guangzhou, Shenzhen, Dongguan, Huizhou, Zhuhai, and other operating locations.',
  },
  {
    period: '2026+',
    title: 'Travel Plus Future',
    text: 'Positioned tourism as a high-certainty growth track for the coming decade.',
  },
]

const galleryImages = [
  { src: '/assets/labeled/tour_product_poster_07.jpg', alt: 'Dubai tour poster extracted from PDF', label: 'Dubai Premium Route' },
  { src: '/assets/labeled/tour_product_poster_14.jpg', alt: 'Singapore and Malaysia poster extracted from PDF', label: 'Singapore And Malaysia' },
  { src: '/assets/labeled/tour_product_poster_05.jpg', alt: 'Russia tour poster extracted from PDF', label: 'Russia Outbound Route' },
  { src: '/assets/labeled/tour_product_poster_04.jpg', alt: 'Europe tour poster extracted from PDF', label: 'France And Italy' },
  { src: '/assets/display/office-reception.jpg', alt: 'EITS Travel office', label: 'Service Center' },
  { src: '/assets/display/office-team.jpg', alt: 'EITS Travel office workspace', label: 'Operations Team' },
  { src: '/assets/labeled/traveler_group_gallery_01.jpg', alt: 'Chinese group tour photo from PDF', label: 'Chinese Travelers' },
  { src: '/assets/labeled/traveler_group_gallery_13.jpg', alt: 'Chinese group travel route from PDF', label: 'Team Travel' },
  { src: '/assets/labeled/partnership_signing_05.jpg', alt: 'Partner signing ceremony from PDF', label: 'Partner Signing' },
  { src: '/assets/labeled/tour_product_poster_03.jpg', alt: 'Outbound tour poster from PDF', label: 'Outbound Products' },
  { src: '/assets/labeled/brand_event_and_media_01.jpg', alt: 'Company annual event from PDF', label: 'Annual Meeting' },
  { src: '/assets/labeled/chairman_portrait_zhang_jing_01.jpg', alt: 'Chairman Zhang Jing portrait', label: 'Leadership' },
]

const productCards = [
  { image: '/assets/labeled/tour_product_poster_07.jpg', alt: 'Dubai product poster extracted from PDF', region: 'Middle East', title: 'Dubai Premium Route', text: 'Luxury city travel with Dubai hotels, landmark visits, and curated outbound group service.' },
  { image: '/assets/labeled/tour_product_poster_14.jpg', alt: 'Singapore and Malaysia product poster extracted from PDF', region: 'Southeast Asia', title: 'Singapore And Malaysia', text: 'Short-haul island, city, and family-friendly travel products for Chinese outbound travelers.' },
  { image: '/assets/labeled/tour_product_poster_05.jpg', alt: 'Russia product poster extracted from PDF', region: 'Europe And Eurasia', title: 'Russia Route', text: 'Classic outbound route covering major cultural landmarks and group-friendly services.' },
  { image: '/assets/labeled/tour_product_poster_04.jpg', alt: 'France and Italy product poster extracted from PDF', region: 'Europe', title: 'France And Italy', text: 'European sightseeing route with heritage cities, scenic towns, and premium itinerary design.' },
  { image: '/assets/labeled/tour_product_poster_03.jpg', alt: 'Spain and Portugal product poster extracted from PDF', region: 'Europe', title: 'Spain And Portugal', text: 'Iberian culture route with city landmarks, coastal scenery, and group tour operations.' },
  { image: '/assets/labeled/tour_product_poster_01.jpg', alt: 'Antarctica product poster extracted from PDF', region: 'Polar Travel', title: 'Antarctica Expedition', text: 'Long-haul expedition product from the brochure, positioned for high-end adventure travelers.' },
  { image: '/assets/labeled/tour_product_poster_10.jpg', alt: 'Royal Caribbean cruise product poster extracted from PDF', region: 'Cruise', title: 'Royal Caribbean Cruise', text: 'Cruise product for ocean travel, family holidays, and premium group journeys.' },
  { image: '/assets/labeled/tour_product_poster_11.jpg', alt: 'Thailand product poster extracted from PDF', region: 'Thailand', title: 'Bangkok And Pattaya', text: 'Thailand leisure route with temples, beaches, family-friendly travel, and ground service support.' },
  { image: '/assets/labeled/tour_product_poster_13.jpg', alt: 'Greece product poster extracted from PDF', region: 'Mediterranean', title: 'Greece Island Route', text: 'Mediterranean island travel with blue-and-white scenery and vacation-oriented itinerary planning.' },
  { image: '/assets/labeled/tour_product_poster_14.jpg', alt: 'Phuket product poster extracted from PDF', region: 'Thailand', title: 'Phuket Island', text: 'Beach escape product for Phuket and nearby islands, suitable for small groups and private travel.' },
]

const openLightbox = (src, title) => {
  lightboxImage.value = src
  lightboxTitle.value = title
  document.body.classList.add('modal-open')
}

const closeLightbox = () => {
  lightboxImage.value = ''
  lightboxTitle.value = ''
  document.body.classList.remove('modal-open')
}

const teamMembers = [
  {
    name: 'Yin Guochen',
    focus: 'Malaysia Ground Services',
    image: '/assets/team/yin-guochen.jpg',
    phone,
    summary: '30 years in tourism, covering domestic, inbound, outbound, and overseas ground handling with guides, operations staff, and a fleet of more than 100 vehicles.',
  },
  {
    name: 'Zhao Shaohua',
    focus: 'Air Tickets And Corporate Travel',
    image: '/assets/team/zhao-shaohua.jpg',
    phone: '18863981241',
    summary: '15 years focused on peer air-ticket resources and company custom travel, including team tickets, exhibitions, business visits, research travel, hotels, and visas.',
  },
  {
    name: 'Xu Xuexin',
    focus: 'Guangdong Hotels And Local Services',
    image: '/assets/team/xu-xuexin.jpg',
    phone: '18665060985',
    summary: '15+ years in Guangdong hotel booking, hot springs, beach resorts, meeting hotels, villas, scenic tickets, yachts, dining, cars, and tailored routes.',
  },
  {
    name: 'Yang Nian',
    focus: 'Wellness Travel And Special Trains',
    image: '/assets/team/yang-nian.jpg',
    phone: '13560287788',
    summary: 'Leads wellness-focused travel products, senior travel trains, cross-border trains, charter trains, global cruises, Vietnam, Laos, and wholesale routes.',
  },
  {
    name: 'Fan Zhen',
    focus: 'Indonesia And Bali',
    image: '/assets/team/fan-zhen.jpg',
    phone: '18827785668',
    summary: '10+ years in Indonesia tourism, with Bali and Indonesia ground service, private tours, honeymoon trips, family study travel, volcano routes, and conference reception.',
  },
  {
    name: 'Guan Hua',
    focus: 'Thailand Ground Services',
    image: '/assets/team/guan-hua.jpg',
    phone: '13677482575',
    summary: '21 years in tourism, supporting Bangkok and Pattaya ground handling, online-arrival groups, high-quality small groups, private small groups, and offline teams.',
  },
]

const faqs = [
  { q: 'What type of travel does EITS Travel arrange?', a: 'We arrange outbound and domestic tours, private trips, corporate travel, cruises, study trips, visa support, airport transfers, hotels, cars, ground handling, and custom group programs.' },
  { q: 'Can the company support large groups?', a: 'Yes. The company profile highlights a wide branch network, large annual traveler volume, and dedicated resources for groups, meetings, conferences, and partner operations.' },
  { q: 'Does EITS Travel offer business and conference travel?', a: 'Yes. Corporate travel, meetings, exhibitions, study programs, and team-building trips are part of the company service scope.' },
  { q: 'How can I start planning a trip?', a: 'Use the highlighted phone number or the WhatsApp button. Share your destination, travel dates, group size, budget, and preferred experience style.' },
]

const onScroll = () => {
  hasScrolled.value = window.scrollY > 18
  document.querySelectorAll('.reveal').forEach((node) => {
    const rect = node.getBoundingClientRect()
    if (rect.top < window.innerHeight * 0.94 && rect.bottom > 0) node.classList.add('visible')
  })
}

onMounted(() => {
  onScroll()
  requestAnimationFrame(onScroll)
  window.setTimeout(onScroll, 350)
  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('hashchange', onScroll)
  slideTimer = window.setInterval(() => {
    activeSlide.value = (activeSlide.value + 1) % heroSlides.length
  }, 5200)
})

onUnmounted(() => {
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('hashchange', onScroll)
  window.clearInterval(slideTimer)
  document.body.classList.remove('modal-open')
})
</script>
