# Troubleshooting

Common issues and solutions for the RAG Process Visualizer.

## Installation Issues

### Port Already in Use

**Problem:** Port 3000 is already in use.

**Solution:**
```bash
# Kill the process using port 3000
lsof -ti:3000 | xargs kill -9

# Or use a different port
PORT=3001 npm run dev
```

### Module Not Found Errors

**Problem:** `Module not found` errors after installation.

**Solution:**
```bash
# Clean install
rm -rf node_modules package-lock.json
npm install
```

### TypeScript Errors

**Problem:** TypeScript compilation errors.

**Solution:**
```bash
# Update TypeScript
npm install -D typescript@latest

# Clear Next.js cache
rm -rf .next
npm run dev
```

## Runtime Issues

### Application Won't Start

**Problem:** `npm run dev` fails to start.

**Solutions:**
1. Check Node.js version (requires 18+):
   ```bash
   node --version
   ```

2. Update dependencies:
   ```bash
   npm update
   ```

3. Clear Next.js cache:
   ```bash
   rm -rf .next
   ```

### Blank Page or White Screen

**Problem:** Browser shows blank page.

**Solutions:**
1. Check browser console for errors
2. Clear browser cache
3. Try incognito/private mode
4. Check if JavaScript is enabled
5. Verify the dev server is running

### API Endpoints Not Working

**Problem:** API calls return errors.

**Solutions:**
1. Verify the dev server is running
2. Check network tab in browser DevTools
3. Ensure correct API endpoint URLs
4. Check for CORS issues (shouldn't occur in Next.js)

### Chunking Not Working

**Problem:** Documents aren't being chunked.

**Solutions:**
1. Verify document text is not empty
2. Check chunk size is within valid range (50-500)
3. Check browser console for errors
4. Verify API endpoint is accessible

### Embeddings Not Generating

**Problem:** Embedding generation fails or hangs.

**Solutions:**
1. Ensure chunks exist before generating embeddings
2. Check browser console for errors
3. Verify API endpoint is responding
4. Try with smaller number of chunks

### Vector DB Storage Fails

**Problem:** Storage button doesn't work or fails.

**Solutions:**
1. Ensure embeddings are generated first
2. Check that embeddings array is not empty
3. Verify API endpoint is accessible
4. Check browser console for errors

### Query Not Working

**Problem:** Queries don't return results.

**Solutions:**
1. **Most Common:** Ensure Vector DB storage is complete
2. Verify embeddings are stored
3. Check query text is not empty
4. Ensure documents have been processed
5. Try a different query

### No Retrieval Results

**Problem:** Retrieval returns no relevant chunks.

**Solutions:**
1. Check if embeddings match the query
2. Try a more specific query
3. Verify documents contain relevant content
4. Check similarity scores in console
5. Try adjusting chunk size

### Generation Returns Empty Response

**Problem:** Generation stage shows no response.

**Solutions:**
1. Verify retrieval returned results
2. Check that context chunks exist
3. Verify API endpoint is working
4. Check browser console for errors

## UI/UX Issues

### Pipeline Tracker Not Updating

**Problem:** Progress tracker doesn't reflect current state.

**Solutions:**
1. Refresh the page
2. Check React DevTools for state
3. Verify stage completion logic
4. Check for JavaScript errors

### Styling Issues

**Problem:** UI looks broken or misaligned.

**Solutions:**
1. Clear browser cache
2. Hard refresh (Ctrl+Shift+R or Cmd+Shift+R)
3. Check Tailwind CSS is loading
4. Verify all CSS files are imported

### Animations Not Working

**Problem:** Animations don't play or are choppy.

**Solutions:**
1. Check browser supports CSS animations
2. Verify Framer Motion is installed
3. Check for JavaScript errors
4. Try disabling browser extensions

### Mobile Layout Issues

**Problem:** Layout breaks on mobile devices.

**Solutions:**
1. Check viewport meta tag
2. Verify responsive classes are applied
3. Test on actual device, not just emulator
4. Check Tailwind responsive breakpoints

## Performance Issues

### Slow Chunking

**Problem:** Chunking takes too long.

**Solutions:**
1. Reduce chunk size for faster processing
2. Process smaller documents
3. Check for large document sizes
4. Optimize chunking algorithm if needed

### Slow Embedding Generation

**Problem:** Embeddings take too long to generate.

**Solutions:**
1. This is expected - embeddings are computationally intensive
2. Process fewer chunks at once
3. Consider using real API with better performance
4. Check network connection if using real APIs

### Browser Freezing

**Problem:** Browser becomes unresponsive.

**Solutions:**
1. Process smaller documents
2. Reduce number of chunks
3. Close other browser tabs
4. Check browser memory usage
5. Use a more powerful device

## Data Issues

### Chunks Not Displaying

**Problem:** Chunks are created but not shown.

**Solutions:**
1. Check React state is updating
2. Verify chunks array is not empty
3. Check component rendering logic
4. Look for console errors

### Embeddings Lost After Refresh

**Problem:** Embeddings disappear on page refresh.

**Solution:** This is expected behavior - data is stored in React state. For persistence, implement:
- Local storage
- Database storage
- Session storage

### State Not Persisting

**Problem:** Pipeline state resets unexpectedly.

**Solutions:**
1. This is normal - state is in-memory
2. Implement persistence if needed
3. Use browser's session storage
4. Consider database storage for production

## Browser-Specific Issues

### Chrome Issues

**Problem:** Specific issues in Chrome.

**Solutions:**
1. Update Chrome to latest version
2. Clear cache and cookies
3. Disable extensions
4. Check Chrome DevTools console

### Firefox Issues

**Problem:** Specific issues in Firefox.

**Solutions:**
1. Update Firefox to latest version
2. Clear cache
3. Disable extensions
4. Check Firefox DevTools console

### Safari Issues

**Problem:** Specific issues in Safari.

**Solutions:**
1. Update Safari to latest version
2. Clear cache
3. Enable JavaScript
4. Check Safari Web Inspector

## Getting Help

If you're still experiencing issues:

1. **Check the Console**: Browser DevTools console often has error messages
2. **Review Logs**: Check terminal/console for server errors
3. **GitHub Issues**: Open an issue on GitHub with:
   - Error messages
   - Steps to reproduce
   - Browser and OS information
   - Screenshots if applicable

## Common Error Messages

### "Invalid text input"
- **Cause:** Empty or invalid document text
- **Solution:** Ensure text is provided and is a string

### "Invalid chunks input"
- **Cause:** Chunks array is empty or malformed
- **Solution:** Verify chunks are created before embedding

### "Failed to process query"
- **Cause:** Vector DB not ready or missing embeddings
- **Solution:** Complete Vector DB storage first

### "Module not found"
- **Cause:** Missing dependencies
- **Solution:** Run `npm install`

## Prevention Tips

1. **Always check prerequisites** before starting
2. **Follow installation steps** in order
3. **Keep dependencies updated**
4. **Use supported browsers**
5. **Check console** for early error detection
6. **Test with sample documents** first
7. **Complete each stage** before moving to next

