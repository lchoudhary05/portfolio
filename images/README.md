# Portfolio Images Guide

## 📁 Image Structure

Place your images in this folder to use them in your portfolio:

### Profile Photos
- **Hero Section**: `IMG_5912.jpeg` (already configured)
- **About Section**: `IMG_5912.jpeg` (already configured)

### Project Images
For better project presentation, consider adding:

1. **E-Commerce Platform**: `ecommerce-screenshot.jpg` or `ecommerce-preview.png`
2. **Task Management App**: `taskapp-screenshot.jpg` or `taskapp-preview.png`
3. **Data Analytics Dashboard**: `dashboard-screenshot.jpg` or `dashboard-preview.png`

### Image Recommendations
- **Format**: JPG, PNG, or WebP
- **Size**: 400x300px or 800x600px for project images
- **Quality**: Optimize for web (under 200KB per image)
- **Aspect Ratio**: 4:3 or 16:9 for project screenshots

### How to Add Project Images
1. Add your project image to this folder
2. Update the HTML in `index.html` to use your image:

```html
<div class="project-image">
    <img src="images/your-project-image.jpg" alt="Project Description" class="project-screenshot">
</div>
```

3. Add CSS for project images in `styles.css`:

```css
.project-screenshot {
    width: 100%;
    height: 100%;
    object-fit: cover;
}
```

### Current Setup
Your profile photo (`IMG_5912.jpeg`) is already configured in both the hero and about sections. The portfolio will automatically use this image and provide fallback icons if the image is missing.
