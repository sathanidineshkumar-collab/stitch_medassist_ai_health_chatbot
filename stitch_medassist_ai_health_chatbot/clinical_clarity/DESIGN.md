---
name: Clinical Clarity
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#424656'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#727687'
  outline-variant: '#c2c6d8'
  surface-tint: '#0054d6'
  primary: '#0050cb'
  on-primary: '#ffffff'
  primary-container: '#0066ff'
  on-primary-container: '#f8f7ff'
  inverse-primary: '#b3c5ff'
  secondary: '#52606c'
  on-secondary: '#ffffff'
  secondary-container: '#d5e4f3'
  on-secondary-container: '#586673'
  tertiary: '#b60009'
  on-tertiary: '#ffffff'
  tertiary-container: '#de211c'
  on-tertiary-container: '#fff6f4'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae1ff'
  primary-fixed-dim: '#b3c5ff'
  on-primary-fixed: '#001849'
  on-primary-fixed-variant: '#003fa4'
  secondary-fixed: '#d5e4f3'
  secondary-fixed-dim: '#b9c8d7'
  on-secondary-fixed: '#0f1d28'
  on-secondary-fixed-variant: '#3a4854'
  tertiary-fixed: '#ffdad5'
  tertiary-fixed-dim: '#ffb4aa'
  on-tertiary-fixed: '#410001'
  on-tertiary-fixed-variant: '#930005'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 800px
  gutter: 1rem
  margin-mobile: 1.25rem
  margin-desktop: 2rem
  stack-sm: 0.5rem
  stack-md: 1rem
  stack-lg: 2rem
---

## Brand & Style
The design system is centered on the concept of "Clinical Clarity"—a fusion of professional medical authority and gentle human empathy. The brand personality is calm, reassuring, and impeccably organized, designed to reduce the cognitive load and anxiety often associated with medical inquiries.

The visual style is **Modern Minimalism**. It prioritizes extreme legibility and spaciousness to ensure information is never overwhelming. By utilizing a "Soft-Tech" approach, we combine the precision of a high-end medical device with the approachability of a trusted caregiver. The UI feels airy, intentional, and clean, utilizing whitespace not just as a design element, but as a functional tool to help users focus on one medical detail at a time.

## Colors
The palette is rooted in a "Healing Blue" spectrum. 
- **Primary Blue (#0066FF):** Used for primary actions and active states to signal competence and stability.
- **Secondary Blue (#E1F0FF):** A tint used for background surfaces and AI message bubbles to create a soft, non-threatening environment.
- **Urgency Red (#FF3B30):** Reserved exclusively for "Red-Flag" symptoms and emergency directives. It is never used for branding, only for critical alerts.
- **Neutrals:** We use a cool-toned gray scale to maintain a crisp, sterile (but not cold) environment. Backgrounds should favor pure white (#FFFFFF) to maximize the sense of cleanliness.

## Typography
We utilize **Inter** across all levels for its exceptional legibility and neutral, professional tone. 

The type hierarchy is strictly enforced to guide users through complex medical text. Body text is set with generous line heights (1.5–1.6) to prevent fatigue. For critical medical instructions or emergency warnings, the weight increases to Semibold (600) to ensure the eye is drawn immediately to the most important content. Numerical data (dosages, times) should always use tabular figures for clarity.

## Layout & Spacing
This design system utilizes a **Fixed Grid** centered layout for desktop to mimic the narrow, focused nature of a medical chart, while transitioning to a full-width fluid layout for mobile devices.

The spacing rhythm is built on an 8px base unit. In a conversational context, vertical "stacking" spacing is critical:
- 8px (stack-sm) between related elements like a label and an input.
- 16px (stack-md) between message bubbles from the same sender.
- 32px (stack-lg) between distinct conversational turns or sections.
Margins are generous to prevent the UI from feeling "claustrophobic," which is vital for maintaining a calm user experience.

## Elevation & Depth
Depth is conveyed through **Tonal Layers** rather than heavy shadows. 
- **Level 0 (Background):** Pure White (#FFFFFF).
- **Level 1 (Chat Bubbles/Cards):** Off-white or extremely soft blue (#F8FAFC) with a subtle 1px border (#E2E8F0).
- **Level 2 (Emergency Alerts):** Uses a soft ambient shadow (0px 4px 20px rgba(0, 0, 0, 0.05)) to float above the interface, signaling that it requires immediate interaction.

This flat, layered approach ensures the UI feels lightweight and modern, avoiding the "heavy" feeling of traditional software.

## Shapes
We adopt a **Rounded** shape language. 
- **Message Bubbles:** Use a 1rem (16px) radius. To differentiate senders, the user's bubble has a sharp bottom-right corner, while the AI's bubble has a sharp bottom-left corner.
- **Buttons and Inputs:** Follow the 0.5rem (8px) standard for a balanced, modern feel.
- **Emergency Cards:** Use a larger 1.5rem (24px) radius to soften the visual impact of alarming information, making it feel "contained" and manageable.

## Components
- **Message Bubbles:** User bubbles are high-contrast (Primary Blue with white text); AI bubbles are low-contrast (Secondary Blue with dark text) to indicate the AI is a "background" assistant.
- **Emergency Warning Box:** A high-visibility component with a thick 4px left border in Urgency Red, a light red background, and a "Call Emergency Services" primary action button.
- **Action Chips:** Used for quick-replies (e.g., "Yes," "No," "Explain more"). These should be outlined with 1px light gray and have a hover state that fills with Primary Blue.
- **Input Field:** A large, clear text area at the bottom of the screen with a "Send" icon. It should expand vertically but never obscure more than 40% of the chat history.
- **Symptom Tracker Card:** A specialized list component with checkboxes, using large hit areas for accessibility, especially for users who may have limited dexterity.
- **Status Indicators:** Small "System Pulse" animations in the header to show the AI is processing, maintaining the feeling of a live, attentive assistant.