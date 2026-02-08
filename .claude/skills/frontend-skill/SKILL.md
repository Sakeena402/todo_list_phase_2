---
name: frontend-skill
description: Build responsive pages, reusable components, layouts, styling, and animations using Next.js and Framer Motion.
---

# Frontend Skill

## Instructions

1. **Page & Layout Structure**
   - Create pages using Next.js App Router
   - Organize layouts for reusability
   - Ensure responsive design across devices

2. **Component Design**
   - Build reusable and composable React components
   - Apply consistent styling (CSS Modules, Tailwind, or styled-components)
   - Maintain clear separation of concerns

3. **Styling**
   - Use modern design practices
   - Maintain consistent spacing, colors, typography
   - Ensure accessibility (semantic HTML, ARIA)

4. **Animations**
   - Implement smooth animations with Framer Motion
   - Use fade, slide, scale, and motion variants for UI feedback
   - Animate page transitions and component entry/exit

## Best Practices
- Keep components small and reusable
- Mobile-first responsive approach
- Ensure performance by minimizing unnecessary re-renders
- Follow consistent design system and patterns
- Test animations for smoothness and accessibility

## Example Structure
```jsx
import { motion } from "framer-motion";

export default function Hero() {
  return (
    <motion.section
      initial={{ opacity: 0, y: -20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.5 }}
      className="hero-section"
    >
      <div className="hero-content">
        <h1>Catchy Headline</h1>
        <p>Supporting text goes here.</p>
        <button className="cta-button">Get Started</button>
      </div>
    </motion.section>
  );
}
