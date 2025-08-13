# Public API

This repository currently contains no JavaScript modules or exported functions. All functionality is static HTML. If you introduce JavaScript, document public APIs using the template below.

## Function documentation template

- Name: `doSomething`  
- Signature:
  ```ts
  function doSomething(input: string, options?: { verbose?: boolean }): Result
  ```
- Description: One-line summary of what the function does.
- Parameters:
  - `input` (string): Description
  - `options.verbose` (boolean, optional): Description
- Returns: `Result` — Description
- Errors: List known errors/exceptions
- Example:
  ```js
  import { doSomething } from './lib/do-something.js';

  const result = doSomething('value', { verbose: true });
  console.log(result);
  ```

## Component documentation template (for UI or HTML snippets)

- Name: `HeroBanner`
- Purpose: Short description of the component's role
- Markup:
  ```html
  <section class="hero">
    <h1>Title</h1>
    <p>Subtitle</p>
  </section>
  ```
- Props/Attributes: List and describe
- Accessibility: Keyboard/focus/ARIA guidance
- Examples: Add code samples demonstrating typical usage