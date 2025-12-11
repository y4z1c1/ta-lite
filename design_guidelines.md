# Design Guidelines: Aircraft Turnaround Operations App

## Architecture Decisions

### Authentication
**No authentication required.** This is a utility/operations-focused app for managing turnaround tasks. Data can be stored locally with mock flight data. No profile/settings screen needed as this is a specialized operations tool.

### Navigation
**Stack Navigation** - Linear flow from list to detail view:
- Root: Flight List screen (displays all active flights)
- Detail: Flight Detail screen (pushed onto stack when flight is tapped)
- Standard iOS-style back navigation from detail to list

### Screen Specifications

#### 1. Flight List Screen
**Purpose:** Display all active flights requiring turnaround management

**Layout:**
- **Header:** Custom header with Turkish Airlines logo (left), "Active Flights" title (center), no right button
  - Height: 60px
  - Background: #FFFFFF with subtle bottom border
  - Logo: 32px height, positioned 12px from left edge
- **Main Content:** Scrollable list of flight cards
  - ScrollView with vertical scroll
  - Safe area insets: top (headerHeight + 16px), bottom (insets.bottom + 16px)

**Components:**
- Flight cards (repeating list items) containing:
  - Flight number (bold, 18px)
  - Stand/Gate location (14px, secondary text)
  - STA (Scheduled Time of Arrival) - small label with time
  - STD (Scheduled Time of Departure) - small label with time
  - Visual status indicator (colored accent stripe on left edge)
- Cards should have 12-16px padding, 8px border radius, subtle shadow (shadowOffset: {width: 0, height: 1}, shadowOpacity: 0.08, shadowRadius: 3)
- 12px vertical spacing between cards
- 16px horizontal margins from screen edges

#### 2. Flight Detail Screen
**Purpose:** Display and manage the 7 core turnaround tasks for a selected flight

**Layout:**
- **Header:** Default navigation header with back button (left), flight number as title (center), no right button
  - Background: #FFFFFF
- **Main Content:** Scrollable task list
  - ScrollView with vertical scroll
  - Safe area insets: top (16px), bottom (insets.bottom + 16px)
  - Flight summary card at top (flight number, gate, STA, STD) - 16px margins
  - Task cards below (7 tasks in order)

**Components:**
- Flight summary card (non-interactive):
  - Larger text for flight details
  - Same styling as list cards but with expanded information
- Task cards (7 items, displaying in this order):
  1. Aircraft On-Block
  2. Cleaning
  3. Catering
  4. Fueling
  5. Baggage Offload
  6. Baggage Onload
  7. Boarding
- Each task card contains:
  - Task name (16px, medium weight)
  - Status indicator icon (Feather icons from @expo/vector-icons)
  - Status label: "Pending", "In Progress", or "Completed"
  - Color-coded left border (grey for pending, #E30A17 for in-progress, #28A745 for completed)
  - Tappable area for status updates with press feedback (opacity: 0.7)

## Design System

### Color Palette
- **Primary:** #E30A17 (Turkish Airlines red) - primary actions, active states, in-progress indicators
- **Background:** #FFFFFF (white) - main screen backgrounds, card backgrounds
- **Text Primary:** #1C1C1C (near black) - main text, headings
- **Text Secondary:** #666666 - labels, secondary information
- **Surface Secondary:** #F5F5F5 (light grey) - subtle backgrounds, dividers
- **Accent:** #C9082A (deep red) - hover states, pressed states
- **Success:** #28A745 (green) - completed task indicators
- **Pending:** #9E9E9E (grey) - pending task indicators

### Typography
**Font Families:** Roboto (primary) with Open Sans as fallback
- **Headings (Flight Number):** 18px, weight: 600 (semi-bold), color: #1C1C1C
- **Task Names:** 16px, weight: 500 (medium), color: #1C1C1C
- **Body Text (Gate, Times):** 14px, weight: 400 (regular), color: #666666
- **Labels (STA/STD labels):** 12px, weight: 400 (regular), color: #666666, uppercase
- **Status Text:** 14px, weight: 500 (medium), color varies by status

### Visual Design Principles
- **Card-based layout:** All content grouped in white cards with 8px border radius
- **Generous white space:** Minimum 12-16px padding inside cards, 16px horizontal screen margins
- **Minimal shadows:** Use subtle drop shadows only on cards (never on buttons)
  - Card shadow: shadowOffset: {width: 0, height: 1}, shadowOpacity: 0.08, shadowRadius: 3
- **Touch-friendly targets:** Minimum 44px tap target height for all interactive elements
- **Visual feedback:** All tappable cards reduce opacity to 0.7 on press
- **Color-coded status:** Left border stripe on cards indicates status at a glance
- **Clean typography:** Ample line-height (1.4-1.5) for readability on mobile

### Assets Required
1. **Turkish Airlines Logo** (provided) - Use at 32px height in header, ensure crisp rendering at 2x/3x resolutions
2. **System Icons** - Use Feather icons from @expo/vector-icons:
   - "clock" for time indicators
   - "map-pin" for gate/stand location
   - "check-circle" for completed tasks
   - "circle" for pending tasks
   - "arrow-right-circle" for in-progress tasks
   - "chevron-right" for navigation affordance on list cards

### Interaction Design
- Tapping a flight card navigates to Flight Detail screen with slide-from-right transition
- Tapping a task card toggles status: Pending → In Progress → Completed → Pending
- Status changes should have immediate visual feedback (color change, icon change)
- No loading states needed (local mock data)
- Standard iOS back swipe gesture support for navigation

### Accessibility
- Minimum 14px font size for all body text
- Color is not the only indicator of status (use icons + text labels)
- All interactive elements have clear visual affordance (cards have subtle shadow)
- Adequate color contrast ratios (WCAG AA compliant): #1C1C1C on #FFFFFF, #666666 on #FFFFFF