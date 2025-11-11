If you use AI to augment your coding, bounce ideas off of, or whatever, here is a quick copy-and-paste prompt to get you started.

```javascript
I am integrating my Foundry VTT module with Coffee Pub Blacksmith. Please review the following architecture documents to understand how the module works:

## ARCHITECTURE
- **Core**: https://github.com/Drowbe/coffee-pub-blacksmith/wiki/Architecture:-Core
- **Hook Manager**: https://github.com/Drowbe/coffee-pub-blacksmith/wiki/Architecture:-Hook-Manager
- **Socket Manager**: https://github.com/Drowbe/coffee-pub-blacksmith/wiki/Socket-Manager

## API DOCUMENTATION
- **Core API**: https://github.com/Drowbe/coffee-pub-blacksmith/wiki/API:-Core-Blacksmith
- **Toolbar API**: https://github.com/Drowbe/coffee-pub-blacksmith/wiki/API:-Toolbar
- **Menubar API**: https://github.com/Drowbe/coffee-pub-blacksmith/wiki/API:-Menubar
- **OpenAI API**: https://github.com/Drowbe/coffee-pub-blacksmith/wiki/API-OpenAI
- **Stats API**: https://github.com/Drowbe/coffee-pub-blacksmith/wiki/API:-Stats

## CRITICAL REQUIREMENTS
- **Function Dependencies**: All menubar onClick functions must be self-contained with all dependencies imported
- **Module Scope**: onClick functions execute in Blacksmith's context, not your module's context
- **API Access**: Use `game.modules.get('coffee-pub-blacksmith')?.api` to access Blacksmith APIs

## TESTING REQUIREMENTS
- Include test functions for any new integrations
- Verify API availability before use
- Test error handling and fallback behavior
- Ensure compatibility with Blacksmith's lifecycle

## INTEGRATION GOALS
[Describe what you want to achieve - e.g., "Add a custom tool to the menubar", "Send notifications", "Use the hook system", etc.]

Please follow best practices as outlined in the documentation. Please do not change any code until we agree on a plan.

```