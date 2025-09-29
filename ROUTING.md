# Hash-Based Routing Documentation

## Overview
Eaglercraft Central now features a modern hash-based routing system that provides proper URL navigation while maintaining the single-page application structure.

## Available Routes

### Main Navigation Routes
- `/#/clients` - Client launchers and downloads
- `/#/servers` - Server directory with search and filtering
- `/#/resources` - Mods, resource packs, and development tools
- `/#/discord` - Community hub and Discord integration

### Default Behavior
- Accessing `/` or no hash defaults to `/#/clients`
- Invalid routes automatically redirect to `/#/clients`

## Features Implemented

### 1. URL Navigation
- Clean hash-based URLs (`/#/clients`, `/#/servers`, etc.)
- Browser back/forward button support
- Bookmarkable URLs for each section
- Direct URL access to specific sections

### 2. Visual Enhancements
- Dynamic breadcrumb navigation showing current path
- Smooth transition effects between pages
- Active navigation state management
- Loading indicators during navigation

### 3. Technical Features
- Hash change detection for URL updates
- Popstate event handling for browser navigation
- Console logging for debugging navigation
- Automatic page title updates based on current route

## Navigation Methods

### 1. Click Navigation
Users can click on navigation buttons in the header to switch between sections.

### 2. Direct URL Access
Users can directly visit:
- `https://yoursite.com/#/clients`
- `https://yoursite.com/#/servers`
- `https://yoursite.com/#/resources` 
- `https://yoursite.com/#/discord`

### 3. Browser Navigation
- Back button returns to previous section
- Forward button moves to next section in history
- Refresh preserves current section

## Code Structure

### Navigation Links
```html
<a href="#/clients" class="nav-btn" data-page="clients">CLIENTS</a>
```

### JavaScript Functions
- `showPage(pageId)` - Main page switching logic
- `handleHashChange()` - Handles URL hash changes
- `getCurrentPageFromHash()` - Extracts current page from URL
- `updateBreadcrumb(pageId)` - Updates breadcrumb navigation

### CSS Enhancements
- Smooth transitions for page switches
- Breadcrumb styling with techy effects
- Loading indicators and visual feedback

## Browser Compatibility
- Works in all modern browsers that support HTML5 History API
- Fallback support for older browsers through hash navigation
- No server-side configuration required

## Benefits
1. **SEO Friendly**: Each section has a unique, bookmarkable URL
2. **User Experience**: Browser navigation works as expected
3. **Performance**: No page reloads, instant navigation
4. **Accessibility**: Proper navigation flow and keyboard support
5. **Development**: Easy to extend with new routes

## Future Enhancements
- Add sub-routes for specific clients or servers
- Implement route parameters for search queries
- Add route guards for premium content
- Include analytics tracking for navigation patterns
