# Event App Design System Profile

This repository contains a comprehensive JSON-based design system profile extracted from event app UI screenshots. The system is designed to help AI assistants and developers replicate the design consistently.

## Files Overview

### 1. `design_system_profile.json`
The core design system containing:
- **Color Palette**: Primary (coral, navy), neutrals, and semantic colors
- **Typography**: Font families, size scale, and text styles
- **Spacing**: Consistent spacing units and scale
- **Border Radius**: From sharp to organic shapes
- **Shadows**: Elevation system
- **Components**: Detailed specs for buttons, cards, inputs, navigation, etc.
- **Layouts**: Screen-specific structures
- **Patterns**: Organic shapes, floating elements, colorful accents
- **Animations**: Transitions and micro-interactions
- **Guidelines**: Design principles and dos/don'ts

### 2. `component_templates.json`
Detailed component structures including:
- **Onboarding Screen**: With organic backgrounds and character illustrations
- **Event List Screen**: Scrollable cards with search functionality
- **Event Detail Screen**: Hero images with comprehensive event information
- **Bottom Navigation**: Fixed navigation with floating action button
- **Interaction States**: Hover, active, and disabled states for all components

### 3. `implementation_guide.json`
Practical implementation details:
- **CSS Framework** recommendations
- **React Component** structures and props
- **Layout Patterns**: Mobile-first responsive design
- **Icon System**: Sizes and usage guidelines
- **Organic Shapes**: Multiple implementation methods
- **Color Usage**: Hierarchy and distribution
- **Micro-interactions**: Detailed animation specs
- **Accessibility**: WCAG compliance guidelines
- **Performance**: Optimization strategies
- **Code Examples**: Ready-to-use React and CSS snippets

## Design Characteristics

### Visual Style
- **Modern & Playful**: Organic shapes, bright colors, rounded corners
- **High Contrast**: Clear visual hierarchy with dark navy on light backgrounds
- **Depth**: Strategic use of shadows for elevation
- **Movement**: Subtle animations and transitions

### Key Elements
1. **Organic Blob Shapes**: Used as decorative backgrounds
2. **Coral CTAs**: Distinctive call-to-action buttons
3. **Card-based Layouts**: Information organized in rounded cards
4. **Avatar Groups**: Overlapping circular avatars for attendees
5. **Bottom Navigation**: Dark navy with centered FAB

## Usage in Cursor/AI Development

To use these profiles in Cursor or other AI-assisted development:

1. Reference the design tokens from `design_system_profile.json` for consistent styling
2. Use `component_templates.json` as blueprints for building UI components
3. Follow `implementation_guide.json` for best practices and code examples

### Example Usage:
```javascript
// When building a button component, reference:
// design_system_profile.json → components.button
// component_templates.json → specific button implementations
// implementation_guide.json → React component structure

const Button = ({ variant = 'primary', children, ...props }) => {
  const styles = {
    primary: 'bg-coral text-white hover:bg-coral-dark',
    secondary: 'bg-navy text-white hover:bg-navy-dark',
    // ... other variants from the design system
  };
  
  return (
    <button 
      className={`px-6 py-3 rounded-xl font-semibold transition-all ${styles[variant]}`}
      {...props}
    >
      {children}
    </button>
  );
};
```

## Color Palette Quick Reference
- **Primary Coral**: `#FF6B6B`
- **Dark Navy**: `#2B2D42`
- **Cream Background**: `#FDEAE5`
- **Pure White**: `#FFFFFF`
- **Accent Yellow**: `#FFD93D`
- **Accent Purple**: `#6C5CE7`

## Contributing
When adding new components or patterns:
1. Maintain consistency with existing design tokens
2. Update all three JSON files appropriately
3. Include implementation examples where relevant