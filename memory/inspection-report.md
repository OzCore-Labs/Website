# Inspection Report: Audit and Remove Team Information from 0zCore Corporate Website

## Project Overview
- **Project:** 0zCore Technologies Ltd corporate website and Investors Deck
- **Framework:** React + Vite (TypeScript)
- **Repository:** ozcore-labs2

## 1. Frontend Framework & Application Structure
- **Framework:** React 18 with Vite build tool
- **Routing:** React Router DOM (3 routes: /, /deck, /work-order)
- **Styling:** Tailwind CSS with framer-motion for animations
- **Components:** Functional components with hooks

## 2. Homepage (`src/pages/Home.tsx`)

### Meet the Team Section (Lines 847-940)
**Location:** Section with `id="team"` 
**Content:** 9 team member profiles with photographs:
- Oswald O. - Founder / Lead Geospatial Strategist (oswald-o.jpg)
- Ireoluwa O. - GIS Developer (ireoluwa-o.png)
- Lawrence F. - GIS / AI Specialist (lawrence-f.jpg)
- Dolapo F. - Surveyor / GIS Analyst (dolapo-f.jpg)
- Oluwanifemi A. - Assistant GIS Analyst (oluwanifemi-a.jpg)
- Ibrahim A. - Assistant GIS Analyst & Surveyor (ibrahim-a.png)
- Oluwatobiloba - GIS Intern (oluwatobiloba.jpg)
- Abiola A. - GIS Intern (abiola-a.jpg)
- Issac O. - Full Stack developer Intern (sticker.png - used as placeholder)

**Structure:** Auto-carousel grid layout with circular photos, names, and roles
**CSS Classes:** `py-16 md:py-32 bg-zinc-900/30`, `auto-carousel`, `snap-x`, member cards with `w-[140px]`, rounded images

### Other Team References (Preserve)
- Line 41: "Our infrastructure is cloud-native, our team works across time zones" - general statement in FAQ answer, keep as is
- Lines 1013, 1088: `teams@ozcorelabs.com` email links - institutional contact, keep

### Navigation (Preserve)
- Main nav: Systems, Work, Vision, About, FAQ, Contact, "Work With Us" (no explicit "Team" link)
- Mobile nav: Same links plus "Work With Us"
- Footer: Email and LinkedIn only (no team link)

## 3. Investors Deck (`src/pages/InvestorDeck.tsx`)

### The Team Section (Lines 481-534)
**Location:** Section after "Why Nigeria" section
**Content:** Team member profiles using `teamMembers` array data
**Structure:** Grid layout (sm:2, lg:4 columns) with circular photos, names, and roles

### Team Members Array (Lines 24-34)
```typescript
const teamMembers = [
  { name: "Oswald O.", role: "Founder / Lead Geospatial Strategist" },
  { name: "Ireoluwa O.", role: "GIS Developer" },
  { name: "Lawrence F.", role: "GIS / AI Specialist" },
  { name: "Dolapo F.", role: "Surveyor / GIS Analyst" },
  { name: "Oluwanifemi A.", role: "GIS Data Engineer" },
  { name: "Ibrahim A.", role: "Survey & GIS Analyst Assistant" },
  { name: "Oluwatobiloba", role: "GIS Intern" },
  { name: "Abiola A.", role: "GIS Intern" },
  { name: "Issac O.", role: "Full Stack Developer Intern" },
];
```

### Other Team References (Preserve)
- Line 274: "Hire core team — GIS engineers, AI/ML specialists" in roadmap - general future planning, keep
- InvestorDeck nav: Only "Back to Home" link (no team link)

## 4. Supporting Files

### README.md
- Contains team/development process documentation - not part of the live website, review separately if needed
- Contains "Built by 0zCore Labs" - keep

### index.html
- Line 67: "security teams worldwide" in Organization schema description - general term, keep
- Line 70: `teams@ozcorelabs.com` email - institutional contact, keep

### netlify/functions/*.js
- Contain "Teams" as ConnectorKind enum values - backend email routing, not website team profiles

### Contact Images (public/ directory)
Team photographs located:
- `public/oswald-o.jpg`
- `public/ibrahim-a.png` 
- `public/oluwatobiloba.jpg`
- `public/abiola-a.jpg`
- `public/dolapo-f.jpg`
- `public/lawrence-f.jpg`
- `public/ireoluwa-o.png`
- `public/oluwanifemi-a.jpg`

These are referenced in Home.tsx and InvestorDeck.tsx. Some may be used elsewhere; needs verification.

### Reusable Components (Preserve)
- `ParticleConstellation.tsx` - visual background effect
- `DataConstellation.tsx` - visual background effect  
- `ContactSection.tsx` - contact information section (keep)
- `WorkOrderForm.tsx` - work request form (keep)
- `App.tsx` - routing (keep, just remove team route references if any)

## 5. Dependencies & Shared Components
- No shared components exclusively for team display found
- Team section uses motion/div/grid patterns common across the site
- No other pages reference the team members data structure

## 6. Risks & Dependencies
- **Low risk:** Team sections are isolated and don't affect other functionality
- **Medium risk:** Removing team members removes associated image files - verify if images are used elsewhere
- **Low risk:** Email `teams@ozcorelabs.com` is institutional contact, should be preserved
- **No breaking routes:** No dedicated team route exists; team sections are internal pages sections

## Summary of Files Requiring Modification

### Home.tsx
- Remove "Meet the Team" section (lines 847-940)
- Consider reorganization of surrounding content

### InvestorDeck.tsx
- Remove "The Team" section (lines 481-534)
- Remove `teamMembers` array (lines 24-34) or keep if used elsewhere

### Image Files (verify usage)
- Team photographs may need removal if orphaned

### No other files require changes for navigation/footer team links (none exist)