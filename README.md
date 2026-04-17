# Frontend Mentor - Social proof section solution

This is a solution to the [Social proof section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-proof-section-6e0qTv_bA).

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the section depending on their device's screen size
- See hover states for all interactive elements on the page

### Screenshot

![](./images/desktop-preview.png)

### Links

- Solution URL: [GitHub Repository](https://github.com/jabssdev/social-proof-section)
- Live Site URL: [GitHub Pages Link](https://jabssdev.github.io/social-proof-section/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (Variables)
- Flexbox
- CSS Grid
- Mobile-first workflow
- **Modern A11y & SEO Practices** (Meta tags, ARIA labels, semantic structure)

### What I learned

In this project, I reinforced my knowledge of modern layout and the importance of accessibility from the base structure of the HTML.

**1. Mastery of Grid and Flexbox for Complex Layouts:**
I learned to combine both tools. I used Grid for the macro distribution (placing the hero and ratings section side by side) and Flexbox for the micro-positioning (aligning stars and text within the cards).

The staggered effect was achieved elegantly using `align-self` in Flex and `transform` for the testimonials:

```css
/* Escalonado de Calificaciones con Flexbox */
#rating-1 {
	align-self: flex-start;
}
#rating-2 {
	align-self: center;
}
#rating-3 {
	align-self: flex-end;
}

/* Escalonado de Testimonios con Transform */
#testimonial-2 {
	transform: translateY(1.6rem);
}
#testimonial-3 {
	transform: translateY(3.2rem);
}
```

**2. Accessibility and Semantic Structure:**
It's not just about looking good, but about being usable by everyone. I implemented `aria-label` to give screen readers context about groups of decorative elements like stars.

```html
<div class="ratings-container" aria-label="Customer ratings from various platforms">
	<!-- Tarjetas de calificación -->
</div>
```

**3. Proactive SEO:**
Use of meta description tags and optimized titles to ensure that the project is not just a design exercise, but a page ready to be indexed.

## Author

- Frontend Mentor - [@jabssdev](https://www.frontendmentor.io/profile/yourusername)
- Twitter - [@jabssdev](https://www.twitter.com/yourusername)
