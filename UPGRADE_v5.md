# Poppu Playground v5 — PRESCHOOL POLISH UPGRADE

## Task
Upgrade GAME-FC77E0 to meet Brian's Poppu preschool brand standard (target: 8.5+/10).
Brian rejected v4 at 6/10: "Kualitas visual harus ditingkatkan. Animasi, warna, dan interaksi harus lebih polished."

## Current State (v4)
- Working 3-level game: Sunny Meadow → Cloudy Dreamland → Golden Sunset Valley
- FAL-generated assets in `assets-v4/`: poppu-v4.png, star-v4.png, trampoline-v4.png, door-v4.png, bg-meadow.png, bg-clouds.png, bg-sunset.png
- Has: squash-stretch, particles on collect, star glow, door glow, Web Audio SFX, mobile controls
- Missing: ambient life, character idle animation, parallax, juice, preschool-grade transitions

## v5 Requirements — ALL MUST BE IMPLEMENTED

### 1. AMBIENT PARTICLES (critical for preschool wow factor)
- **Butterflies**: 3-5 gentle butterflies floating lazily in each level (different colors per level)
- **Floating sparkles**: 8-12 gentle golden sparkles drifting upward across the scene
- **Floating flower petals/leaves**: meadow=pink petals, clouds=white sparkles, sunset=orange leaves
- All ambient particles should be soft, slow, and dreamy — NOT frantic

### 2. POPPU CHARACTER ANIMATION (preschool identity)
- **Idle breathing**: subtle scale pulse (0.98x-1.02x) every 2 seconds
- **Ear/tail wiggle**: subtle rotation animation on idle
- **Blink**: Poppu blinks every 3-5 seconds (draw a semi-transparent line over eyes)
- **Walk cycle**: gentle up-down bob (exists but make it smoother)
- **Jump anticipation**: slight squash BEFORE jump, then stretch in air, squash on land
- **Happy bounce**: after collecting a star, Poppu does a tiny happy hop

### 3. PARALLAX SCROLLING
- Camera follows Poppu horizontally (smooth lerp)
- Background sky stays fixed
- Mid-ground hills scroll at 0.3x speed
- Foreground grass/flowers scroll at 0.6x speed
- Clouds drift slowly at their own pace (0.1x)

### 4. JUICY INTERACTIONS
- **Star collect**: BIGGER particle burst (25+ sparkles), brief screen flash (white overlay fade), star leaves a sparkle trail as it disappears
- **Trampoline**: visual squash of trampoline on contact, Poppu gets a stretch effect, bigger particle burst, subtle screen shake
- **Door**: when all stars collected, door gets a pulsing rainbow glow, sparkle particles orbit the door
- **Level complete**: confetti rain (50+ particles in celebration colors), Poppu dances
- **Victory**: fireworks particles, Poppu celebration animation, rainbow text

### 5. JUICY UI/HUD (preschool friendly)
- Rounded pill-shaped score container with soft gradient
- Animated star counter (number bounces when incremented)
- Level name in a soft pastel bubble
- Instruction text: softer, more inviting tone
- Mobile controls: larger, softer, with subtle glow

### 6. SMOOTH TRANSITIONS
- Level complete: NOT a jarring overlay. Instead: Poppu walks into door, screen fades to white, new level fades in
- Victory: confetti + fireworks before showing congratulations overlay
- Start screen: animated Poppu waving, floating stars, soft pulsing "tap to start"

### 7. AUDIO UPGRADES
- Softer, more melodic tones (use sine/triangle waves, lower volume)
- Collect: ascending chime (higher quality)
- Bounce: springy "boing" sound
- Door: magical sparkle sound
- Level complete: cheerful melody
- Victory: triumphant but gentle fanfare
- Background ambient: optional soft chime every 8-10 seconds

### 8. BACKGROUND ART FIX
- Paint soft ground shadow under Poppu (semi-transparent ellipse)
- Add subtle ground details: small flowers, grass tufts (procedural OK since they're tiny details)
- Each level should feel LIVELY, not static

### 9. TECHNICAL
- Single index.html, vanilla JS, zero dependencies
- Write over existing index.html
- Use ASSET_BASE = 'assets-v4/'
- Canvas: 960x540
- All assets already exist, do NOT regenerate
- Target 60fps on mid-range devices
- Zero JS errors

### 10. PRESCHOOL QUALITY CHECKLIST
- [ ] No harsh colors — everything soft pastels or warm tones
- [ ] No sudden/jarring movements
- [ ] Character is always cute and friendly
- [ ] Success is celebrated with joy (not just "you did it")
- [ ] Everything feels bouncy, soft, and magical
- [ ] Would a 3-year-old smile at this?
