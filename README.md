# TaskFlow — Task Management Mobile App
### Complete UI/UX Design Documentation (Portfolio Project)

**Platform:** iOS / Android (Mobile-first)
**Frame Size:** 390 × 844px (iPhone 14/15 base frame)
**Mode:** Light mode only
**Tool:** Figma
**Style:** Modern SaaS, clean, minimalist

---

## 1. UX RESEARCH

### 1.1 Problem Statement
People juggling work, study, and personal responsibilities struggle to keep track of daily tasks across scattered tools — sticky notes, messy notes apps, and generic to-do lists. They lack a single, visually clear system that helps them **prioritize**, **track progress**, and **stay motivated** without feeling overwhelmed by complexity (the way many "productivity" apps do).

> **Design challenge:** How might we help busy individuals organize their day, build consistent habits, and visualize their productivity — in an app that feels lightweight, not like another chore?

### 1.2 Target Audience
- Age: 18–40
- Students, freelancers, remote workers, early-career professionals
- Comfortable with smartphones, already use 1–2 productivity/calendar apps
- Value simplicity over feature-bloat (vs. tools like Notion/ClickUp)
- Motivated by visible progress (streaks, stats, completion %)

### 1.3 User Personas

**Persona 1 — "Organized Olivia"**
- Age: 27, Marketing Coordinator
- Tech comfort: High
- Goals: Wants one app to manage work deadlines + personal errands
- Frustrations: Currently uses 3 apps (calendar, notes, reminders) — nothing syncs or feels cohesive
- Quote: *"I just want to open one app and know exactly what my day looks like."*

**Persona 2 — "Student Sam"**
- Age: 21, University Student
- Tech comfort: Medium-high
- Goals: Wants to build better study habits, track assignment deadlines, feel a sense of accomplishment
- Frustrations: Gets overwhelmed by cluttered apps with too many menus; abandons to-do apps within a week
- Quote: *"If it's not simple, I won't stick with it."*

### 1.4 User Pain Points
- Too many steps to add a simple task
- No visual sense of progress or productivity trends
- Reminders feel disconnected from actual task context
- Overly "corporate" tools feel heavy for personal use
- Lack of positive reinforcement after completing tasks

### 1.5 User Goals
- Add and organize tasks in under 10 seconds
- See "what's due today" at a glance
- Get gentle, well-timed reminders
- Visualize weekly/monthly productivity
- Feel a small sense of reward when completing tasks

---

## 2. USER FLOW

```
[Splash Screen]
      ↓
[Onboarding 1] → [Onboarding 2] → [Onboarding 3]
      ↓
[Login] ←→ [Sign Up]
      ↓
[Home Dashboard] ─────────────────────────┐
   ↓            ↓              ↓          ↓
[Create Task] [Task Details] [Analytics] [Profile/Settings]
   ↓                ↓
[Task saved →     [Edit / Delete /
back to Dashboard] Mark Complete]
```

**Flow Narrative:**
1. **Splash Screen** → brand intro (1.5s auto-transition)
2. **Onboarding (3 screens)** → value proposition carousel → Sign Up/Login
3. **Sign Up / Login** → toggle link between the two; successful auth → Home Dashboard
4. **Home Dashboard** → central hub: Today's tasks, quick stats, FAB to add task, bottom nav to Analytics/Profile
5. **Create Task** → modal/bottom-sheet flow → Save → returns to Dashboard with new task visible + success toast
6. **Task Details** → tapping any task card opens full detail → edit, set reminder, mark complete, delete
7. **Productivity Analytics** → accessed via bottom nav → charts/streaks/completion rate
8. **Profile/Settings** → accessed via bottom nav or avatar tap → account info, preferences, logout

---

## 3. WIREFRAMES (Low-Fidelity Structure)

### 3.1 Splash Screen
- Centered logo (mark + wordmark), vertically centered
- Background: solid brand color or soft gradient
- No text below — purely a brand moment

### 3.2 Onboarding (3 screens)
- Top 60%: full-bleed illustration
- Below: Headline (bold, 22px) + supporting text (14px, 2 lines max)
- Pagination dots (center, below text)
- Bottom: "Skip" (text button, top-right corner instead) + "Next"/"Get Started" primary button
- Screen 1: "Organize your day" | Screen 2: "Stay on track with reminders" | Screen 3: "Track your productivity"

### 3.3 Login Screen
- Top: Back arrow (optional) + "Welcome Back" headline + subtext
- Form: Email input → Password input (with show/hide toggle)
- "Forgot Password?" link (right-aligned, below password)
- Primary button: "Log In" (full width)
- Divider: "or continue with"
- Social login buttons (Google/Apple) — secondary/outline style
- Bottom: "Don't have an account? Sign Up" (link)

### 3.4 Sign Up Screen
- Same structural pattern as Login
- Fields: Full Name → Email → Password → Confirm Password
- Checkbox: "I agree to Terms & Privacy Policy"
- Primary button: "Create Account"
- Bottom link back to Login

### 3.5 Home Dashboard
- Top bar: Greeting ("Good morning, Olivia") + avatar icon (top-right)
- Summary card row (horizontal scroll or 2-col grid): "Tasks Today," "Completed," "Streak"
- Section header: "Today's Tasks" + filter/sort icon
- Task list: vertical stack of task cards (checkbox, title, time, priority tag/color)
- Floating Action Button (FAB): bottom-right, "+" icon
- Bottom navigation: Home / Analytics / Add (center, elevated) / Notifications / Profile

### 3.6 Create Task (Bottom Sheet / Modal)
- Drag handle at top
- Title: "New Task" + close (X) icon
- Input: Task name (large, primary text field)
- Input: Description (optional, multiline)
- Row of selectable chips: Date, Time, Priority (Low/Medium/High), Category/Tag
- Reminder toggle switch
- Primary button: "Save Task" (full width, sticky bottom)

### 3.7 Task Details
- Top bar: Back arrow + Edit (pencil) icon + Delete (trash) icon
- Task title (large, bold) + category tag/chip
- Metadata rows: Due date, Time, Priority, Reminder status (icon + label pattern)
- Description block
- Subtasks checklist (optional, expandable)
- Bottom: Primary button "Mark as Complete" (changes state with animation)

### 3.8 Productivity Analytics
- Top bar: "Your Productivity" title + date range selector (Week/Month toggle)
- Hero stat card: Completion rate % (large number + ring/donut chart)
- Bar chart: Tasks completed per day (last 7 days)
- Streak counter card (flame icon + number)
- List: "Most Productive Day" / "Category Breakdown" (mini horizontal bars)

### 3.9 Profile / Settings
- Top: Avatar (large, centered) + Name + Email
- "Edit Profile" button (outline, small)
- Settings list (grouped cards): Notifications, Theme, Reminder Defaults, Account, Privacy Policy, Help & Support
- Bottom: "Log Out" (text button, red/destructive color)

---

## 4. UI DESIGN SYSTEM

### 4.1 Color Palette

| Role | Color | HEX |
|---|---|---|
| Primary (Brand) | Indigo | `#4F46E5` |
| Primary Hover/Pressed | Deep Indigo | `#4338CA` |
| Secondary Accent | Mint Green (success/complete) | `#10B981` |
| Warning/High Priority | Amber | `#F59E0B` |
| Error/Destructive | Red | `#EF4444` |
| Background | Off-White | `#F9FAFB` |
| Surface (Cards) | White | `#FFFFFF` |
| Border/Divider | Light Gray | `#E5E7EB` |
| Text Primary | Charcoal | `#111827` |
| Text Secondary | Gray | `#6B7280` |
| Text Disabled | Light Gray | `#9CA3AF` |

All text/background pairings meet **WCAG AA contrast (4.5:1 minimum)** for body text.

### 4.2 Typography System
**Font:** Inter (or Poppins as alternative) — clean, geometric, excellent for SaaS UI

| Style | Size | Weight | Line Height | Use |
|---|---|---|---|---|
| Display | 28px | Bold (700) | 36px | Onboarding headlines |
| H1 | 24px | Bold (700) | 32px | Screen titles |
| H2 | 18px | SemiBold (600) | 26px | Section headers |
| Body Large | 16px | Regular (400) | 24px | Primary content |
| Body | 14px | Regular (400) | 20px | Secondary content |
| Caption | 12px | Medium (500) | 16px | Tags, metadata, timestamps |
| Button Text | 16px | SemiBold (600) | 20px | All buttons |

### 4.3 Spacing System (8px Base Grid)
`4 / 8 / 12 / 16 / 24 / 32 / 40 / 48 px`
- Screen horizontal padding: **20px**
- Card internal padding: **16px**
- Gap between cards: **12px**
- Section vertical spacing: **24px**
- Component internal gap (icon-to-text): **8px**

### 4.4 Button Styles
| Type | Background | Text | Radius | Height | States |
|---|---|---|---|---|---|
| Primary | `#4F46E5` | White | 12px | 52px | Hover `#4338CA`, Pressed scale 0.97, Disabled `#C7D2FE` |
| Secondary (Outline) | Transparent, 1.5px border `#4F46E5` | `#4F46E5` | 12px | 52px | Hover bg `#EEF2FF` |
| Text Button | None | `#4F46E5` | — | Auto | Hover underline |
| Destructive | `#EF4444` | White | 12px | 52px | Pressed `#DC2626` |
| FAB | `#4F46E5` (circle) | White icon | 50% (28px) | 56×56px | Shadow elevation, scale 0.95 on tap |

### 4.5 Input Fields
- Height: 52px, Radius: 12px
- Default: 1px border `#E5E7EB`, bg `#FFFFFF`
- Focused: 1.5px border `#4F46E5`, subtle shadow glow
- Error: 1.5px border `#EF4444` + helper text below in red
- Placeholder text: `#9CA3AF`
- Label above field: 13px, SemiBold, `#374151`
- Padding: 16px horizontal, 14px vertical

### 4.6 Card Components
- Background: `#FFFFFF`
- Radius: 16px
- Padding: 16px
- Shadow: `0px 2px 8px rgba(0,0,0,0.05)`
- Border (optional, subtle): 1px `#F3F4F6`
- **Task Card structure:** Checkbox (left) → Title + metadata (middle, stacked) → Priority tag/chip (right)

### 4.7 Icons & Illustrations
- Icon set: **Phosphor Icons** or **Lucide Icons** (outline style, 24px grid, 1.5–2px stroke) — consistent, modern, minimal
- Illustrations (onboarding): Use a flat, geometric illustration style with brand indigo + mint accent colors (recommend **Storyset** or **unDraw**, recolored to match palette)
- Empty states: simple line illustration + friendly microcopy

---

## 5. HIGH-FIDELITY SCREEN SPECIFICATIONS

### 5.1 Splash Screen
- Background: `#4F46E5` (full bleed)
- Logo mark (white, 64×64px) centered, wordmark "TaskFlow" below in white, 20px SemiBold
- Auto-advances after 1.5s to Onboarding (first launch) or Dashboard (returning user)

### 5.2 Onboarding Screens (×3)
- Background: `#F9FAFB`
- Illustration area: 390×420px, centered
- Headline: H1, centered, `#111827`
- Subtext: Body, centered, `#6B7280`, max 2 lines
- Pagination dots: 8px circles, active = `#4F46E5` (24px pill), inactive = `#E5E7EB`
- "Skip" text button top-right (16px from top/right edge)
- Primary button bottom (fixed, 24px from bottom edge)

### 5.3 Login Screen
- Header: "Welcome Back 👋" (H1) + "Log in to continue" (Body, gray)
- 2 input fields + "Forgot Password?" link (right-aligned, Caption size, `#4F46E5`)
- Primary button "Log In"
- Divider with "or continue with" centered text + line on each side
- 2 outline social buttons side-by-side (Google / Apple icon + label)
- Bottom-fixed: "Don't have an account? **Sign Up**" — Sign Up in brand color

### 5.4 Sign Up Screen
- Mirrors Login structure with 4 fields + Terms checkbox row
- Checkbox: 20×20px, radius 4px, checked state = `#4F46E5` fill + white check

### 5.5 Home Dashboard
- Top: Greeting "Good morning, Olivia" (H2) + date (Caption, gray) — avatar (40px circle) top-right
- Stats row: 3 mini cards (Today / Completed / Streak) — equal width, 8px gap, each with icon + number + label
- "Today's Tasks" header + filter icon (right)
- Task cards stacked, 12px gap, scrollable
- FAB (+) bottom-right, 24px margin, elevated above bottom nav
- Bottom nav: 5 items, active state = filled icon + `#4F46E5` label; center item is the elevated Add button

### 5.6 Add New Task (Bottom Sheet)
- Sheet rises to 85% screen height, radius 24px top corners
- Drag handle (4×40px, `#E5E7EB`) centered top
- Large input for task title (H2 size, placeholder "What do you need to do?")
- Description field (Body, multiline, 3 rows)
- Horizontal chip row: Date picker chip, Time picker chip, Priority chip (color-coded dropdown), Category chip
- Reminder row: label + toggle switch (on = `#4F46E5`)
- Sticky bottom: "Save Task" primary button, full width, 20px margin

### 5.7 Task Detail Screen
- Top bar: back arrow, edit icon, delete icon (right-aligned icon group)
- Title (H1) + category chip below it
- Info grid (2-column): Due Date | Time, Priority | Reminder — each as icon+label pairs
- Description paragraph (Body, gray)
- Subtasks list (optional): checkbox rows
- Bottom-fixed button: "Mark as Complete" — on tap, transforms to filled green state with checkmark animation + brief confetti/pulse micro-animation, then auto-navigates back after 800ms

### 5.8 Productivity Analytics Screen
- Top: "Your Productivity" (H1) + segmented control (Week / Month) top-right
- Hero card: Donut/ring chart (large, center) showing completion % with `#4F46E5` ring on `#E5E7EB` track, number centered inside (e.g., "78%")
- Bar chart card below: 7 vertical bars (days of week), `#4F46E5` bars with rounded tops
- Streak card: flame icon (`#F59E0B`) + "5 Day Streak" bold text
- Category breakdown: horizontal mini progress bars per category with color dots

### 5.9 Profile Screen
- Avatar (96px circle, centered) + Name (H1) + Email (Body, gray) — centered block
- "Edit Profile" outline button below, small size
- Settings grouped list: each row = icon (left) + label + chevron (right), inside white card containers, divided by 1px hairlines
- Groups: **Preferences** (Notifications, Theme, Default Reminder Time), **Account** (Edit Profile, Change Password), **Support** (Help Center, Privacy Policy, About)
- "Log Out" text button, centered, `#EF4444`, bottom of screen with 40px bottom margin

---

## 6. FIGMA SPECIFICATIONS

### 6.1 Frame Setup
- Create a Figma page named **"Mobile Screens"**
- Frame preset: iPhone 14/15 → 390 × 844px
- Frame naming convention: `01_Splash`, `02_Onboarding_1`, `03_Onboarding_2`, `04_Onboarding_3`, `05_Login`, `06_SignUp`, `07_Home_Dashboard`, `08_Add_Task`, `09_Task_Details`, `10_Analytics`, `11_Profile`

### 6.2 Grid System
- Layout grid: **4-column grid**, 20px margins, 16px gutter (Figma: Layout Grid → Columns → Count 4, Margin 20, Gutter 16)
- Baseline grid (optional): 8px rows for vertical rhythm

### 6.3 Auto Layout Settings
- **Screen root frame:** Auto Layout, direction Vertical, padding 20px (horizontal), gap 24px between sections, resizing: Fill container width / Hug height (scrollable content area set to Fixed height with overflow: scroll)
- **Task Card component:** Auto Layout Horizontal, padding 16px, gap 12px, alignment: center, corner radius 16px, fill `#FFFFFF`
- **Button component:** Auto Layout Horizontal, padding 16px/24px, gap 8px (icon+text), alignment center, fixed height 52px, width: Fill container or Hug (per variant)
- **Bottom Navigation:** Auto Layout Horizontal, space-between alignment, padding 12px vertical, fixed height 72px, pinned to bottom (Frame → Scroll behavior: "Fixed position when scrolling")
- **Bottom Sheet (Add Task):** Auto Layout Vertical, padding 24px, gap 16px, corner radius 24px (top only)

### 6.4 Component Structure (Component Library Page)
Create a separate page: **"Design System"** with sections:
- **Colors** — color swatches as styles (apply via Local Styles)
- **Typography** — text styles matching section 4.2, named `Display`, `H1`, `H2`, `Body/Large`, `Body/Default`, `Caption`, `Button`
- **Buttons** — base component `Button` with variants:
  - Property `Type`: Primary / Secondary / Text / Destructive
  - Property `State`: Default / Hover / Pressed / Disabled
  - Property `Size`: Large / Small
  - Property `Icon`: True / False
- **Inputs** — base component `Input Field` with variants:
  - Property `State`: Default / Focused / Error / Disabled
  - Property `Type`: Text / Password / TextArea
- **Cards** — `Task Card` component with variants:
  - Property `Priority`: Low / Medium / High
  - Property `Status`: Incomplete / Complete
- **Tags/Chips** — `Chip` component, Property `Color`: Indigo/Green/Amber/Red, Property `State`: Selected/Unselected
- **Nav Bar** — `Bottom Navigation` component, Property `Active Tab`: Home/Analytics/Add/Notifications/Profile
- **Icons** — imported icon set as individual components, organized in a frame grid named `Icons/Library`

### 6.5 Naming Conventions
- Layers: `Section/Element-Descriptor` style, e.g. `Header/Greeting-Text`, `TaskCard/Checkbox`, `Nav/Icon-Home`
- Components: PascalCase with slash for variant grouping, e.g. `Button/Primary`, `Input/Default`
- Frames (screens): `##_ScreenName` (zero-padded number prefix for ordering in the layers panel)
- Color styles: `Primary/500`, `Primary/600`, `Neutral/100`...`Neutral/900`, `Success/500`, `Warning/500`, `Error/500`
- Text styles: `Display`, `Heading/H1`, `Heading/H2`, `Body/Large`, `Body/Default`, `Caption`, `Button/Text`

---

## 7. MICROINTERACTIONS

| Interaction | Behavior |
|---|---|
| **Button Tap** | Scale 0.97 + opacity 0.9 on press (Smart Animate, 100ms, Ease Out); release returns to 1.0 (150ms) |
| **Button Hover (for prototype demo)** | Background darkens one shade; 120ms ease |
| **Task Checkbox Tap** | Checkbox fills with `#10B981`, checkmark draws in (Smart Animate, 200ms), task title gets strikethrough + opacity fades to 0.5; card briefly shifts down in list order (300ms ease) |
| **Task Completion Full Animation** | On "Mark as Complete": button morphs from indigo to green fill, checkmark icon scales in (spring), small radial pulse/confetti burst (optional Lottie), then screen auto-navigates back after ~800ms |
| **Loading State** | Skeleton screens (gray pulsing blocks, `#E5E7EB` ↔ `#F3F4F6`, 1s loop) for Dashboard/Analytics while data "loads"; spinner (indigo, 24px) for button-level loading (e.g., "Save Task" shows spinner replacing text on tap) |
| **Success Notification (Toast)** | Slides up from bottom, green-tinted card (`#ECFDF5` bg, `#10B981` icon), text "Task added successfully," auto-dismisses after 2.5s (Smart Animate: position Y + opacity) |
| **Error Notification** | Same toast pattern, red-tinted (`#FEF2F2` bg, `#EF4444` icon) |
| **Bottom Sheet Open/Close** | Slide up from bottom (Smart Animate, 250ms, Ease Out) with background dim overlay fading in (opacity 0 → 0.4) |
| **Pull/Swipe to Delete (Task Card)** | Swipe left reveals red delete action behind card (Figma prototype: use a second "swiped" variant frame connected via drag interaction or simple tap-to-simulate for demo purposes) |

---

## 8. PROTOTYPE FLOW (Figma Clickable Prototype)

### 8.1 Connections Map
1. **Splash → Onboarding 1**: Trigger "After Delay" 1500ms, Animation: Smart Animate / Dissolve
2. **Onboarding 1 → 2 → 3**: Trigger "On Tap" (Next button or swipe gesture), Animation: Smart Animate (slide left), 300ms Ease In Out
3. **Onboarding (any) → Login**: "Skip" button, Animation: Dissolve
4. **Onboarding 3 → Sign Up**: "Get Started" primary button
5. **Login ↔ Sign Up**: Bottom link taps, Animation: Smart Animate (slide), 250ms
6. **Login → Home Dashboard**: "Log In" button tap (simulate success), Animation: Dissolve, 200ms
7. **Sign Up → Home Dashboard**: Same pattern
8. **Home Dashboard → Add Task**: FAB tap, Overlay: Open as Overlay, Position: Bottom, Animation: Move In (bottom), 250ms Ease Out
9. **Add Task → Home Dashboard**: "Save Task" tap, Animation: Move Out (bottom) + show Success Toast overlay (auto-close after delay)
10. **Home Dashboard → Task Details**: Tap any Task Card, Animation: Smart Animate (slide right→ none, just dissolve or push), 200ms
11. **Task Details → Home Dashboard**: Back arrow tap OR "Mark as Complete" (with delay trigger after animation), Animation: Smart Animate
12. **Home Dashboard → Analytics**: Bottom nav "Analytics" icon tap, Animation: Instant/Smart Animate (no transition, since it's tab-style navigation)
13. **Home Dashboard → Profile**: Bottom nav "Profile" icon tap or avatar tap, Animation: Instant
14. **Profile → Log Out → Login**: "Log Out" tap, Animation: Dissolve

### 8.2 Prototype Settings Checklist
- Set the **first frame** (Splash) as the prototype starting point (flag icon)
- Use **Smart Animate** for all transitions involving shared component states (buttons, checkboxes) so Figma interpolates automatically
- Group bottom nav as a single reusable component instance across all main screens so tab-switching feels seamless — use "Smart Animate" with matching layer names across frames
- Use **Overlay** interaction type for Add Task (bottom sheet) and Toasts so they appear above existing content without losing scroll position
- Test the full prototype in **Presentation View** end-to-end before exporting/sharing the portfolio case study link

---

## DESIGN RATIONALE SUMMARY

- **Indigo as primary brand color**: conveys trust, focus, and productivity — common in modern SaaS/productivity tools (Notion, Todoist, Linear) while remaining distinctive with the mint-green success accent.
- **Rounded 12–16px corners throughout**: reinforces a friendly, approachable feel appropriate for a daily-use personal tool (vs. sharp corners which feel more enterprise/clinical).
- **8px spacing system**: ensures visual rhythm and makes the design easy to scale/maintain — a hallmark of professional, production-ready design systems.
- **Bottom sheet for task creation (not a full new screen)**: keeps users contextually anchored to the dashboard, reducing perceived friction for a high-frequency action.
- **Dedicated Analytics screen**: directly addresses the user goal of visualizing productivity, reinforcing motivation and habit formation (a key differentiator from generic to-do apps).
- **Light mode only, AA-contrast compliant**: keeps the portfolio piece focused and accessible, demonstrating UX maturity without scope creep into theming systems.

---

## NEXT STEPS TO BUILD IN FIGMA (Step-by-Step)

1. Create a new Figma file → name it "TaskFlow — Task Management App."
2. Set up pages: `Design System`, `Wireframes`, `Mobile Screens`, `Prototype`.
3. Build color & text styles first (Section 4.1, 4.2) so every screen references them.
4. Build core components in this order: Button → Input → Chip → Task Card → Bottom Nav → Top Bar.
5. Block out low-fi wireframes (gray boxes, no styling) for all 11 screens to validate layout/hierarchy.
6. Convert wireframes to high-fidelity screens using the component library, following Section 5 specs exactly.
7. Apply Auto Layout to every screen and component (Section 6.3) for responsive consistency.
8. Wire up the clickable prototype per Section 8.
9. Export a case study cover (1440×1024px) summarizing problem → process → solution for your portfolio site/Behance/Dribbble.
10. Write a 300–500 word case study narrative pairing this document's rationale with final screenshots.
