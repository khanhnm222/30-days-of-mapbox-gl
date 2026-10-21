# Contributing to 30 Days of Mapbox GL JS

Thank you for your interest in contributing to this project! 🎉

We welcome contributions from everyone, whether you're fixing a typo, improving documentation, adding examples, or creating new content.

## Ways to Contribute

### 1. Report Issues 🐛
Found a bug or error in the tutorials? Please [open an issue](../../issues/new) with:
- **Clear title**: Describe the problem concisely
- **Description**: What's wrong and where
- **Steps to reproduce**: How to see the issue
- **Expected vs Actual**: What should happen vs what happens
- **Screenshots**: If applicable
- **Environment**: Browser, OS, Node version

### 2. Improve Documentation 📝
- Fix typos or grammatical errors
- Clarify confusing explanations
- Add more examples
- Translate to other languages
- Improve code comments

### 3. Add Examples 💡
- Create additional code examples
- Add real-world use cases
- Contribute exercises and solutions
- Share best practices

### 4. Enhance Content 🚀
- Add new topics or days
- Improve existing lessons
- Create supplementary materials
- Add video tutorials or screenshots

## Getting Started

### 1. Fork the Repository

Click the "Fork" button at the top right of the repository page.

### 2. Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/30-days-of-mapbox-gl.git
cd 30-days-of-mapbox-gl
```

### 3. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

Branch naming conventions:
- `feature/` - New features or content
- `fix/` - Bug fixes
- `docs/` - Documentation improvements
- `style/` - Code style/formatting
- `refactor/` - Code refactoring

Examples:
- `feature/add-day-31`
- `fix/day-03-marker-bug`
- `docs/improve-readme`

### 4. Make Your Changes

Follow the guidelines below for different types of contributions.

### 5. Test Your Changes

```bash
# Navigate to the day you modified
cd day-XX-topic-name

# Install dependencies
npm install

# Test the application
npm run dev

# Build to ensure no errors
npm run build
```

### 6. Commit Your Changes

Write clear, descriptive commit messages:

```bash
git add .
git commit -m "feat: add example for custom markers in day-03"
```

Commit message format:
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Formatting, missing semicolons, etc.
- `refactor:` - Code refactoring
- `test:` - Adding tests
- `chore:` - Maintenance tasks

### 7. Push to Your Fork

```bash
git push origin feature/your-feature-name
```

### 8. Create a Pull Request

1. Go to your fork on GitHub
2. Click "New Pull Request"
3. Select your branch
4. Fill in the PR template:
   - **Title**: Clear, descriptive title
   - **Description**: What changes and why
   - **Related Issues**: Link related issues
   - **Screenshots**: If applicable
   - **Checklist**: Complete the checklist

## Contribution Guidelines

### Code Style

#### TypeScript/React
- Use **TypeScript** for all code
- Use **functional components** with hooks
- Use **meaningful variable names**
- Add **type annotations** where helpful
- Follow **React best practices**

```tsx
// Good
const [isLoading, setIsLoading] = useState<boolean>(false)
const mapContainer = useRef<HTMLDivElement>(null)

// Avoid
const [loading, setLoading] = useState(false)
const ref = useRef(null)
```

#### Formatting
- Use **2 spaces** for indentation
- Use **single quotes** for strings
- Add **trailing commas** in objects/arrays
- Use **semicolons**

```tsx
// Good
const marker = new mapboxgl.Marker({
  color: '#FF0000',
  draggable: true,
});

// Avoid
const marker = new mapboxgl.Marker({
  color: "#FF0000",
  draggable: true
})
```

### Documentation Style

#### README Structure
Each day should have this structure:

```markdown
# Day XX: Topic Name

## Mục tiêu
[Learning objectives]

## Kiến thức cần có
[Prerequisites]

## Nội dung
[Main content with sections]

## Giải thích
[Detailed explanations]

## Best Practices
[Best practices list]

## Troubleshooting
[Common issues and solutions]

## Bài tập
[Exercises]

## Tài liệu tham khảo
[References]

## Tiếp theo
[Link to next day]
```

#### Writing Style
- **Be clear and concise**: Avoid unnecessary jargon
- **Use examples**: Show, don't just tell
- **Be consistent**: Follow existing patterns
- **Both languages**: Provide Vietnamese and English versions
- **Code comments**: Explain complex logic
- **Visual aids**: Add screenshots or diagrams when helpful

#### Vietnamese Content
- Use proper Vietnamese grammar and spelling
- Technical terms can be in English if commonly used
- Add Vietnamese translation for key concepts

#### English Content
- Use clear, simple English
- Avoid complex sentence structures
- Be beginner-friendly

### Code Examples

#### Complete and Runnable
All code examples should be:
- **Complete**: Include all necessary imports
- **Runnable**: Can be copy-pasted and work
- **Tested**: Verified to work correctly
- **Commented**: Explain non-obvious parts

```tsx
// ✅ Good Example
import { useEffect, useRef } from 'react'
import mapboxgl from 'mapbox-gl'
import 'mapbox-gl/dist/mapbox-gl.css'

mapboxgl.accessToken = import.meta.env.VITE_MAPBOX_TOKEN

export default function App() {
  const mapContainer = useRef<HTMLDivElement>(null)
  const map = useRef<mapboxgl.Map | null>(null)

  useEffect(() => {
    if (map.current) return // Initialize only once
    
    map.current = new mapboxgl.Map({
      container: mapContainer.current!,
      style: 'mapbox://styles/mapbox/streets-v12',
      center: [106.6297, 10.8231],
      zoom: 12
    })

    return () => map.current?.remove()
  }, [])

  return <div ref={mapContainer} style={{ width: '100%', height: '100vh' }} />
}
```

```tsx
// ❌ Incomplete Example
const map = new Map({...})
map.flyTo(...)
```

### Dependencies

#### Adding New Dependencies
- **Justify**: Explain why the dependency is needed
- **Check size**: Avoid large dependencies
- **Check maintenance**: Use actively maintained packages
- **Update package.json**: Add to both dependencies and devDependencies as appropriate

#### Current Stack
- React 18+
- TypeScript 5+
- Vite 5+
- Mapbox GL JS 3+

Don't add unnecessary dependencies. Use what's already in the stack.

### File Organization

####