# Design Guidelines - Islamic Quran Application

## Design Approach

**Reference-Based + Islamic Design Principles**
Draw inspiration from leading Islamic applications (Quran.com, Golden Quran, Muslim Pro) while establishing a distinctive, reverent aesthetic. The design must balance modern web standards with traditional Islamic visual language.

## Core Design Principles

**1. Reverence & Clarity**
- Clean, uncluttered layouts that honor the sacred content
- Generous whitespace around Quranic text and religious content
- Subtle Islamic geometric patterns as decorative accents, not dominant elements
- Professional, dignified presentation throughout

**2. Arabic-First Design**
- RTL (Right-to-Left) layout structure as primary
- Exceptional Arabic typography hierarchy
- Text must be easily readable with proper line spacing (1.8-2.0 for Arabic)

## Typography System

**Arabic Fonts:**
- Primary: "Amiri" or "Scheherazade New" (Google Fonts) for Quranic text
- Secondary: "Cairo" or "Tajawal" for UI elements and headings
- Tertiary: "Noto Naskh Arabic" for body text in stories/hadith

**Hierarchy:**
- Quranic Verses: 24-32px, weight 400-500
- Surah Names: 28-36px, weight 600-700
- Section Headers: 20-24px, weight 600
- Tafsir/Stories Text: 16-18px, weight 400
- UI Labels: 14-16px, weight 500

## Layout System

**Spacing Primitives:** Use Tailwind units of 3, 4, 6, 8, 12, 16, 20
- Consistent padding: p-6 for cards, p-8 for sections
- Generous margins between content blocks: mb-12 to mb-20
- Tight spacing for related elements: gap-3 to gap-4

**Container Strategy:**
- Main content: max-w-4xl for Quran reading
- Wide layouts: max-w-6xl for grid sections
- Narrow reading: max-w-3xl for stories/hadith

## Component Library

### Navigation
**Top Navigation Bar:**
- Fixed position with semi-transparent backdrop blur
- Logo/App name (right side for RTL)
- Main sections: القرآن | الأذكار | المسبحة | القصص النبوية
- Icon-based mobile menu (hamburger left side)
- Prayer time indicator (small, subtle)

### Quran Section
**Surah List View:**
- Card-based grid (2 columns on tablet, 3 on desktop)
- Each card: Surah name (Arabic + transliteration), number of verses, revelation type (مكية/مدنية)
- Ornamental separator between surah number and name
- Subtle border with hover elevation

**Quran Reader:**
- Full-width reading area with max-w-4xl container
- Verse-by-verse display with large, clear Arabic text
- Verse numbers in decorative circular badges
- Tafsir toggle button per verse (expandable panel)
- Audio player bar (sticky bottom): Play/pause, reciter selector, progress bar, volume
- Surah navigation (previous/next) with smooth transitions

**Tafsir Panel:**
- Expandable section below each verse
- Slightly inset with subtle border
- Smaller font size than Quran text
- Multi-tafsir tabs if multiple interpretations available

### Adhkar Section
**Category Cards:**
- Grid layout: 2 columns mobile, 3 desktop
- Categories: أذكار الصباح | أذكار المساء | أذكار النوم | بعد الصلاة
- Icon + title + description
- Count badge if applicable

**Adhkar Detail View:**
- Full-screen scrollable list
- Each dhikr in bordered card
- Large Arabic text with repetition counter
- Progress indicator showing completion
- Increment button (large, accessible)
- Reset functionality

### Tasbih (Digital Counter)
**Full-Screen Counter Interface:**
- Centered, dominant counter display (very large: 72-96px)
- Circular button below (150-200px diameter) for tapping
- Reset button (small, top-right corner)
- Optional: Visual feedback on tap (ripple effect, scale animation)
- Counter types selector: 33 | 99 | Custom
- History log (minimized, expandable)

### Prophetic Stories Section
**Stories Grid:**
- Card layout with story title, category tag, excerpt
- 1 column mobile, 2 columns tablet+
- Clear "Read More" action

**Story Reader:**
- Full-width, centered content (max-w-3xl)
- Story title as large heading
- Metadata: Category, narrator chain if applicable
- Body text with optimal reading line-length
- Related stories section at bottom

### Shared Components

**Audio Player (for Quran):**
- Modern player controls: Play/pause (large center button)
- Reciter selector dropdown with photos/names
- Progress scrubber with time stamps
- Playback speed control (0.75x, 1x, 1.25x)
- Next/previous ayah buttons
- Download button for offline listening

**Cards:**
- Rounded corners (rounded-lg to rounded-xl)
- Subtle shadow with hover lift effect
- Padding: p-6 to p-8
- Border: 1px with appropriate treatment

**Buttons:**
- Primary: Large, rounded, sufficient padding (px-8 py-3)
- Secondary: Outline style with border
- Icon buttons: Circular for actions
- Blurred backgrounds when overlaying images

## Images Strategy

**Hero Sections:**
- Homepage: Majestic architectural Islamic image (mosque interior, geometric dome)
- Quran section: Elegant Quran manuscript or calligraphy (subtle, not overwhelming)
- Stories section: Historical Islamic art/calligraphy

**Image Treatment:**
- Overlay gradient for text readability
- Subtle blur on background images with content overlay
- Respectful, tasteful imagery only

**Image Descriptions:**
1. **Homepage Hero**: Wide panoramic image of Islamic geometric patterns or mosque architecture, 60vh height
2. **Quran Header**: Elegant Arabic calligraphy or manuscript page, 40vh
3. **Stories Header**: Historical Islamic illustration, 35vh

## Accessibility & RTL

- Full RTL layout support (dir="rtl" on root)
- Keyboard navigation for all interactive elements
- High contrast ratios for text readability (WCAG AAA for religious text)
- Screen reader support with proper Arabic ARIA labels
- Touch targets: minimum 44x44px
- Focus indicators on all interactive elements

## Animations

**Minimal, Purposeful Motion:**
- Smooth page transitions (300ms ease)
- Card hover elevations (subtle)
- Counter increment animation (scale + number change)
- Audio waveform visualization (optional, subtle)
- **Avoid**: Flashy effects, distracting movements

## Responsive Breakpoints

- Mobile: < 768px (single column, stacked navigation)
- Tablet: 768px - 1024px (2 columns, full navigation)
- Desktop: > 1024px (3 columns where applicable, optimal reading width)

**Mobile Priorities:**
- Bottom tab navigation for main sections
- Larger touch targets for Tasbih
- Simplified audio player controls
- Full-screen reading experience

---

**Design Philosophy**: Create a serene, focused environment for spiritual engagement. Every element should serve the user's connection with the content. Elegance through simplicity, reverence through clarity.