# Contributing

Thank you for your interest in contributing to the RAG Process Visualizer! This document provides guidelines and instructions for contributing.

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- Git
- Basic knowledge of React, TypeScript, and Next.js
- Familiarity with RAG concepts

### Setting Up Development Environment

1. **Fork the Repository**
   ```bash
   # Fork on GitHub, then clone your fork
   git clone https://github.com/YOUR_USERNAME/RAG_Visualizer.git
   cd RAG_Visualizer
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Create a Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **Start Development Server**
   ```bash
   npm run dev
   ```

## Contribution Guidelines

### Code Style

- Follow TypeScript best practices
- Use functional components with hooks
- Follow existing code patterns
- Use meaningful variable and function names
- Add comments for complex logic

### Commit Messages

Use clear, descriptive commit messages:

```
feat: Add real-time pipeline progress tracking
fix: Resolve chunking issue with special characters
docs: Update API documentation
style: Format code with Prettier
refactor: Simplify embedding generation logic
test: Add tests for chunking API
chore: Update dependencies
```

### Pull Request Process

1. **Update Your Branch**
   ```bash
   git fetch origin
   git rebase origin/main
   ```

2. **Test Your Changes**
   ```bash
   npm run build
   npm run lint
   ```

3. **Create Pull Request**
   - Provide clear description
   - Reference related issues
   - Include screenshots for UI changes
   - Ensure all tests pass

4. **Respond to Feedback**
   - Address review comments
   - Update code as needed
   - Keep PR updated with main branch

## Areas for Contribution

### 🐛 Bug Fixes

- Fix existing bugs
- Improve error handling
- Enhance error messages
- Add input validation

### ✨ New Features

- Real API integrations (OpenAI, Cohere, etc.)
- Advanced chunking strategies
- Multiple embedding models
- Export/import functionality
- Batch processing
- Analytics dashboard

### 📚 Documentation

- Improve existing documentation
- Add code comments
- Create tutorials
- Write blog posts
- Add examples

### 🎨 UI/UX Improvements

- Enhance visual design
- Improve accessibility
- Add animations
- Mobile optimization
- Dark mode support

### ⚡ Performance

- Optimize algorithms
- Reduce bundle size
- Improve loading times
- Add caching
- Optimize re-renders

### 🧪 Testing

- Add unit tests
- Add integration tests
- Add E2E tests
- Improve test coverage

## Development Workflow

### Making Changes

1. **Identify the Issue/Feature**
   - Check existing issues
   - Discuss in issues if needed
   - Get approval for large changes

2. **Write Code**
   - Follow code style
   - Add comments
   - Write tests if applicable

3. **Test Locally**
   - Test all affected features
   - Check for regressions
   - Verify on different browsers

4. **Submit PR**
   - Write clear description
   - Link to related issues
   - Request review

### Code Review

- All PRs require review
- Be open to feedback
- Address comments promptly
- Keep discussions constructive

## Project Structure

```
RAG_Visualizer/
├── app/              # Next.js app directory
│   ├── api/          # API routes
│   └── page.tsx      # Main page
├── components/       # React components
├── public/          # Static assets
└── docs/            # Documentation
```

## Coding Standards

### TypeScript

- Use strict mode
- Define interfaces for all data structures
- Avoid `any` type
- Use type inference where appropriate

### React

- Use functional components
- Prefer hooks over class components
- Keep components small and focused
- Use proper prop types

### Styling

- Use Tailwind CSS utilities
- Follow existing color scheme
- Ensure responsive design
- Maintain accessibility

### API Routes

- Validate all inputs
- Handle errors gracefully
- Return consistent response format
- Add proper error messages

## Testing

### Running Tests

```bash
# Run all tests
npm test

# Run with coverage
npm run test:coverage

# Run specific test
npm test -- ComponentName
```

### Writing Tests

- Test user interactions
- Test API endpoints
- Test edge cases
- Test error handling

## Documentation

### Code Documentation

- Add JSDoc comments for functions
- Document complex algorithms
- Explain design decisions
- Update README when needed

### Wiki Updates

- Keep wiki pages current
- Add examples
- Update screenshots
- Fix broken links

## Questions?

- Open an issue for questions
- Check existing issues first
- Be respectful and patient
- Provide context in questions

## Recognition

Contributors will be:
- Listed in CONTRIBUTORS.md
- Mentioned in release notes
- Credited in relevant files

## Code of Conduct

- Be respectful and inclusive
- Welcome newcomers
- Provide constructive feedback
- Focus on what's best for the project

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

Thank you for contributing to RAG Process Visualizer! 🎉

