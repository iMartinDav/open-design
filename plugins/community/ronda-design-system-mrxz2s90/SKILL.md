# Ronda Design System

## 1. Design Vision & Philosophy

**Inspiration:** Phantom Wallet + Betclic — premium fintech with crypto-native DNA.

The Ronda ecosystem is built on **trust, restraint, and premium execution**. We create interfaces that feel as polished as top-tier consumer apps while handling serious financial operations.

**Core Principles:**

- **Restraint Over Decoration:** One accent color. One animation per interaction. Three effects is noise.
- **Hierarchy Through Typography:** Giant display numbers dominate, ALL-CAPS labels orient, body text explains.
- **Deep Black Canvas:** Near-black backgrounds (#090910) make content pop and feel premium.
- **Native Physics:** Spring animations, rubber-banding, haptic thresholds — interactions that feel physical.
- **Progressive Confidence:** Complex crypto (Safe multisig, escrow, ERC-4337) is invisible to users; they see Apple Pay.

---

## 2. Typography Scale

**SF Pro Rounded** for display, **SF Pro** for body, **SF Mono** for numbers/addresses.

| Token | Size | Weight | Design | Usage |
| :--- | :--- | :--- | :--- | :--- |
| `displayLarge` | 56pt | Heavy | Rounded | Hero balances, primary amounts |
| `displayMedium` | 40pt | Bold | Rounded | Secondary amounts, totals |
| `displaySmall` | 32pt | Bold | Rounded | Card headers, confirmations |
| `titleLarge` | 24pt | Bold | Rounded | Section titles |
| `titleMedium` | 20pt | Semibold | Rounded | Card titles |
| `titleSmall` | 17pt | Semibold | Default | List item titles |
| `bodyLarge` | 17pt | Regular | Default | Primary body text |
| `bodyMedium` | 15pt | Regular | Default | Secondary body text |
| `bodySmall` | 13pt | Regular | Default | Tertiary text, captions |
| `labelLarge` | 13pt | Semibold | Default | ALL-CAPS labels (tracking: 1.2) |
| `labelMedium` | 11pt | Semibold | Default | ALL-CAPS labels (tracking: 1.0) |
| `labelSmall` | 10pt | Medium | Default | ALL-CAPS labels (tracking: 0.8) |
| `monoLarge` | 17pt | Medium | Monospaced | Amounts in lists |
| `monoMedium` | 15pt | Medium | Monospaced | Transaction hashes |
| `monoSmall` | 13pt | Medium | Monospaced | Addresses, IDs |

---

## 3. Color System

**Dark mode only** — our brand lives in deep black.

### Backgrounds
| Token | Value | Opacity | Usage |
| :--- | :--- | :--- | :--- |
| `background` | #090910 | 100% | Base canvas |
| `surface` | white | 4% | Subtle elevation |
| `surfaceElevated` | white | 8% | Cards, buttons |
| `surfacePressed` | white | 12% | Active states |

### Brand (ONE accent, used sparingly)
| Token | Value | Usage |
| :--- | :--- | :--- |
| `primary` | #8A5CFF | CTAs, active tab, accent text |
| `primaryMuted` | #8A5CFF @ 15% | Accent backgrounds |
| `primaryHover` | #A37AFF | Pressed state |

### Semantic Status
| Token | Value | Muted | Usage |
| :--- | :--- | :--- | :--- |
| `success` | #33D499 | 15% | Completed, positive trends |
| `warning` | #FFB840 | 15% | Pending, attention needed |
| `error` | #FF5A66 | 15% | Failed, destructive |

### Typography Colors
| Token | Opacity | Usage |
| :--- | :--- | :--- |
| `textPrimary` | 100% white | Headlines, amounts |
| `textSecondary` | 55% white | Body text, descriptions |
| `textTertiary` | 35% white | Labels, placeholders |
| `textInverse` | 100% black | On colored backgrounds |

### Borders & Dividers
| Token | Opacity | Usage |
| :--- | :--- | :--- |
| `border` | 10% white | Card borders |
| `borderSubtle` | 6% white | Nested borders |
| `divider` | 8% white | List separators |

---

## 4. Layout & Spacing

### Spacing Scale
| Token | Value | Usage |
| :--- | :--- | :--- |
| `xs` | 4pt | Tight inline spacing |
| `sm` | 8pt | Related element spacing |
| `md` | 16pt | Standard padding, component gaps |
| `lg` | 24pt | Section spacing, card padding |
| `xl` | 32pt | Major section breaks |
| `xxl` | 48pt | Hero element breathing room |

### Corner Radii
| Token | Value | Usage |
| :--- | :--- | :--- |
| `sm` | 8pt | Badges, small chips |
| `md` | 12pt | Buttons, inputs |
| `lg` | 16pt | Cards, list containers |
| `xl` | 24pt | Modal cards |
| `xxl` | 32pt | Full-screen sheets |
| `full` | 9999pt | Pills, avatars |

### Screen Layout Rules
- Horizontal edge padding: `lg` (24pt)
- Hero balance occupies top 40% of viewport
- Action bar pinned to bottom (not scrolling)
- Bottom safe area spacer: 100pt for floating tab bar

---

## 5. Component Library

### Buttons

| Style | Background | Usage |
| :--- | :--- | :--- |
| `PrimaryButtonStyle` | `primary` solid | Main CTA, one per screen |
| `SecondaryButtonStyle` | `surfaceElevated` + border | Alternative actions |
| `BouncyButtonStyle` | Inherited | Wraps any button for scale + haptic |
| `IconButton` | Circle, surface/ghost/primary | Toolbar actions |

**Button physics:**
- Scale to 0.97 on press
- Spring animation: response 0.35, damping 0.7
- Haptic: `.light` on tap, `.medium` on significant action

### Cards

| Component | Usage |
| :--- | :--- |
| `PremiumCard` | Standard elevated container with border |
| `LiquidCard` | Glass effect for hero elements (use sparingly) |

Card rules:
- `surfaceElevated` background
- 1px `border` stroke
- `xl` corner radius (24pt)
- `lg` padding (24pt)

### Inputs

`PremiumTextFieldStyle`:
- `surface` background
- 1px `border` stroke (switches to `primary` on focus)
- `md` corner radius
- `bodyLarge` font

### Special Components

| Component | Description |
| :--- | :--- |
| `FloatingTabBar` | Phantom-style pill bar, icons only, dot indicator |
| `SlideToConfirmButton` | Betclic-style swipe gesture for critical actions |
| `TrendBadge` | Capsule with arrow + percentage, success/error color |
| `DSLabel` | ALL-CAPS text with tracking |
| `IconButton` | Circle button with surface/ghost/primary variants |
| `SafeAreaBottomSpacer` | 100pt spacer for floating tab bar |

### Loading States

Use `.skeleton(isLoading:)` modifier:
- Applies `.redacted(reason: .placeholder)`
- Adds animated shimmer gradient
- Automatic toggle based on TCA state

---

## 6. Motion & Interaction

### Animation Curves (Betclic physics)

| Token | Response | Damping | Usage |
| :--- | :--- | :--- | :--- |
| `springSnappy` | 0.35s | 0.7 | Button presses, tab switches |
| `springBouncy` | 0.5s | 0.6 | Slide-to-confirm, card reveals |
| `springSmooth` | 0.6s | 0.8 | Screen transitions |
| `easeOutQuick` | 0.2s | - | Micro-interactions |
| `easeInOutMedium` | 0.3s | - | Opacity fades |

### Gesture Physics

**Rubber-banding formula:**
```swift
func rubberband(overshoot: CGFloat, dimension: CGFloat, constant: CGFloat = 0.55) -> CGFloat {
    (overshoot * dimension * constant) / (dimension + constant * abs(overshoot))
}
```

**Slide-to-confirm:**
- Track width: 280pt
- Thumb size: 56pt
- Confirm threshold: 90% of max offset
- Haptic at 95% threshold (`.medium`)
- Success haptic on confirm (`.success`)

### Haptic Feedback

| Event | Style |
| :--- | :--- |
| Button tap | `.light` |
| Tab switch | `.light` |
| Significant action | `.medium` |
| Transaction success | `.success` |
| Error | `.error` |
| Slide threshold reached | `.medium` |

---

## 7. Screen Patterns

### Dashboard
1. **Header:** Avatar + greeting label + notification icon (aligned, not decorated)
2. **Hero Balance:** Giant display number + trend badge (40% of viewport)
3. **Quick Actions:** Horizontal row of `QuickActionPill` (Deposit/Send/Withdraw)
4. **Active Circles:** Cards with progress ring, CTA button
5. **Security Prompt:** Chevron row for Face ID setup
6. **Bottom:** `SafeAreaBottomSpacer` for floating tab bar

### Circles Detail
1. **Hero:** Pool total in `displayLarge`, USDC label
2. **Payout Card:** Date + amount with calendar icon
3. **Members List:** Avatar + name + status badge
4. **Payment CTA:** `SlideToConfirmButton` for contributions

### Auth Flow
1. **Ambient Gradient:** Two radial purple orbs, subtle animation
2. **Logo:** Hexagon in circle with glow
3. **Form Card:** `surfaceElevated` background, step indicator for registration
4. **CTA:** Full-width primary button
5. **Toggle:** Footnote link to switch login/register

---

## 8. Accessibility

- **Dynamic Type:** Use `DesignSystem.Typography` tokens (they use system scaling)
- **VoiceOver:** Every interactive element has `.accessibilityLabel()` and `.accessibilityIdentifier()`
- **Contrast:** All text passes WCAG AA (4.5:1 for body, 3:1 for large text)
- **Reduce Motion:** Check `UIAccessibility.isReduceMotionEnabled` before complex animations
- **Touch Targets:** Minimum 44pt for all interactive elements

---

## 9. Implementation Checklist

```swift
import DesignSystem

// ✅ Use semantic colors
DesignSystem.Colors.primary // not Color(red: 0.54, ...)

// ✅ Use typography tokens
DesignSystem.Typography.displayLarge() // not .system(size: 56, ...)

// ✅ Use spacing tokens
DesignSystem.Spacing.lg // not CGFloat(24)

// ✅ Use animation tokens
DesignSystem.Animation.springSnappy // not .spring(response: 0.35, ...)

// ✅ Apply button styles
.buttonStyle(.primary)
.buttonStyle(.bouncy)

// ✅ Use component library
DSLabel("SECTION TITLE", size: .large)
TrendBadge(value: 4.2, label: "+$502.30")
SlideToConfirmButton("SLIDE TO PAY") { ... }
```

---

## 10. Anti-Patterns (Don't Do This)

- ❌ Multiple accent colors competing
- ❌ `floating3D()` on every icon
- ❌ Glass effect on every card
- ❌ Section titles when cards are self-explanatory
- ❌ Default iOS tab bar (use `FloatingTabBar`)
- ❌ Cyan/teal secondary color
- ❌ Shadows in addition to glass effects
- ❌ Emoji as feature icons
- ❌ Loading spinners without skeleton states

## Provenance

Formalized by Open Design from candidate 053cfdf2-cfde-48a0-ae4e-69e24b9cce30.
