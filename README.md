# Balance - Interactive Tilt-Responsive Shapes

A mobile-first interactive webpage featuring a stack of 2D shapes that react to your phone's tilt, creating a playful balancing experience.

## Features

- **Device Tilt Control**: Uses Device Orientation API to detect phone tilt
- **Smooth Physics**: Shapes wobble and rotate based on tilt with smooth easing
- **Responsive Seesaw**: Bottom bar tilts in sync with your phone
- **Pastel Aesthetics**: Soft gradient-shaded shapes in lavender, pink, and blue tones
- **Dark Purple Background**: Elegant #3d2656 background color
- **Touch Controls**:
  - Single tap "Reset Stack" button to restore the stack
  - Two-finger tap on canvas for quick reset
- **Mobile-First Design**: Optimized for smartphone screens

## How to Use

1. Open `index.html` in a mobile browser
2. On iOS devices, tap "Enable Tilt" and grant permission
3. On Android, tilt detection starts automatically
4. Tilt your phone left/right to see the shapes and seesaw respond
5. Tap "Reset Stack" to restore the initial position

## Shape Stack (Bottom to Top)

1. **Seesaw Base** - Pink gradient pivot triangle with rotating bar
2. **Capsule** - Lavender rounded rectangle
3. **Circle** - Pink sphere
4. **Rectangle** - Light blue rounded box
5. **Half-Circle** - Light pink arc
6. **Triangle** - Purple pyramid

## Technical Details

- Pure HTML5 Canvas rendering
- No external dependencies
- Device Orientation API for gyroscope data
- RequestAnimationFrame for smooth 60fps animation
- Radial gradients for soft 3D shading effect
- Smooth easing functions for natural motion

## Browser Compatibility

- iOS Safari 13+ (requires permission prompt)
- Android Chrome/Firefox
- Any modern mobile browser with Device Orientation API support

## Local Testing

For local testing with device orientation on iOS, you may need to serve over HTTPS. You can use:

```bash
# Python 3
python3 -m http.server 8000

# Or use any local HTTPS server
```

Then access via `http://localhost:8000` on your mobile device.
