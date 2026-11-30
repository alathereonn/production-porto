<template>
  <nav ref="navbarRef" class="navbar">
    <div class="navbar-scroll-progress" aria-hidden="true">
      <span
        class="navbar-scroll-progress__fill"
        :style="{ transform: `scaleX(${scrollProgress / 100})` }"
      ></span>
    </div>

    <div class="navbar-inner">
      <button class="brand-button" type="button" aria-label="Go to Home" @click="scrollTo('home')">
        <img
          class="brand-logo"
          src="/alathereonn-logo-transparent.webp"
          alt=""
          aria-hidden="true"
        />
      </button>

      <div class="nav-links">
        <button
          v-for="link in navLinks"
          :key="link.target"
          @click="scrollTo(link.target)"
          :class="['nav-link', { 'is-active': active === link.target }]"
        >
          {{ link.label }}
        </button>
      </div>

      <button
        class="mobile-menu-toggle"
        :class="{ 'is-open': isMobileMenuOpen }"
        type="button"
        :aria-expanded="isMobileMenuOpen"
        :aria-label="isMobileMenuOpen ? 'Close navigation menu' : 'Open navigation menu'"
        aria-controls="mobile-navigation"
        @click="toggleMobileMenu"
      >
        <span aria-hidden="true"></span>
        <span aria-hidden="true"></span>
        <span aria-hidden="true"></span>
      </button>
    </div>

    <div
      id="mobile-navigation"
      class="mobile-navigation"
      :class="{ 'is-open': isMobileMenuOpen }"
      :aria-hidden="!isMobileMenuOpen"
    >
      <button
        v-for="link in navLinks"
        :key="`mobile-${link.target}`"
        type="button"
        :class="['mobile-navigation-link', { 'is-active': active === link.target }]"
        :tabindex="isMobileMenuOpen ? 0 : -1"
        @click="scrollTo(link.target)"
      >
        {{ link.label }}
      </button>
    </div>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

defineOptions({
  name: 'PortfolioNavbar',
})

const navLinks = [
  { label: 'home', target: 'home' },
  { label: 'about', target: 'about' },
  { label: 'qualification', target: 'qualification' },
  { label: 'project', target: 'project' },
  { label: 'contact', target: 'contact' },
]

const active = ref('home')
const isMobileMenuOpen = ref(false)
const scrollProgress = ref(0)
const navbarRef = ref(null)
let scrollFrameId = 0

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const getNavbarOffset = () => {
  const value = getComputedStyle(document.documentElement).getPropertyValue('--navbar-height')
  const numericValue = Number.parseFloat(value)
  const rootFontSize = Number.parseFloat(getComputedStyle(document.documentElement).fontSize)

  return value.trim().endsWith('rem') ? numericValue * rootFontSize : numericValue
}

const scrollTo = (id) => {
  active.value = id
  closeMobileMenu()

  const target = document.getElementById(id)
  if (!target) return

  const start = window.pageYOffset
  const end = target.getBoundingClientRect().top + start - getNavbarOffset()

  window.scrollTo({
    top: end,
    behavior: 'smooth'
  })
}

const updateActiveNavigation = () => {
  const scrollTop = window.scrollY
  const documentHeight = document.documentElement.scrollHeight
  const viewportHeight = window.innerHeight
  const isAtBottom = viewportHeight + scrollTop >= documentHeight - 4

  if (isAtBottom) {
    active.value = 'contact'
    return
  }

  const navbarOffset = getNavbarOffset()
  const activationPoint = scrollTop + navbarOffset + viewportHeight * 0.25
  let currentSection = navLinks[0].target

  navLinks.forEach((link) => {
    const el = document.getElementById(link.target)
    if (!el) return

    if (el.offsetTop <= activationPoint) {
      currentSection = link.target
    }
  })

  active.value = currentSection
}

const updateScrollProgress = () => {
  const scrollableHeight = document.documentElement.scrollHeight - window.innerHeight
  const rawProgress = scrollableHeight > 0 ? (window.scrollY / scrollableHeight) * 100 : 0

  scrollProgress.value = Math.min(100, Math.max(0, rawProgress))
}

const updateScrollState = () => {
  updateScrollProgress()
  updateActiveNavigation()
}

const handleScroll = () => {
  if (scrollFrameId) return

  scrollFrameId = window.requestAnimationFrame(() => {
    updateScrollState()
    scrollFrameId = 0
  })
}

const handleKeydown = (event) => {
  if (event.key === 'Escape') closeMobileMenu()
}

const handleDocumentPointerDown = (event) => {
  if (!isMobileMenuOpen.value) return
  if (navbarRef.value?.contains(event.target)) return

  closeMobileMenu()
}

onMounted(() => {
  updateScrollState()
  window.addEventListener('scroll', handleScroll)
  window.addEventListener('resize', handleScroll)
  window.addEventListener('keydown', handleKeydown)
  document.addEventListener('pointerdown', handleDocumentPointerDown)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  window.removeEventListener('resize', handleScroll)
  window.removeEventListener('keydown', handleKeydown)
  document.removeEventListener('pointerdown', handleDocumentPointerDown)
  if (scrollFrameId) window.cancelAnimationFrame(scrollFrameId)
})
</script>
