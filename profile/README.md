<div align="center">

# Rozie.js

**One component to rule them all,**
**one source to find them,**
**one syntax to bring them all,**
**and in the bundle bind them.**

</div>

---

Write a component **once**, in a Vue/Alpine-flavored block syntax — Rozie compiles it to
idiomatic **React, Vue, Svelte, Angular, Solid, and Lit**. Not wrappers. Not a runtime
framework. Real, hand-written-looking source for every target.

Named for the Rosetta Stone: one inscription, many languages.

## See it

One `.rozie` file:

```html
<rozie name="Counter">
<data>
{ count: 0 }
</data>
<script>
const increment = () => { $data.count += 1 }
</script>
<template>
<button @click="increment">Count: {{ $data.count }}</button>
</template>
</rozie>
```

…becomes idiomatic source in every framework — each using its *own* native reactivity,
not a shared runtime shim *(attribute-passthrough plumbing elided for clarity)*:

```tsx
// React — useState
import { useState, useCallback } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);
  const increment = useCallback(() => setCount(prev => prev + 1), []);
  return <button onClick={increment}>Count: {count}</button>;
}
```

```vue
<!-- Vue — ref -->
<script setup lang="ts">
import { ref } from 'vue';
const count = ref(0);
const increment = () => { count.value += 1 };
</script>

<template>
  <button @click="increment">Count: {{ count }}</button>
</template>
```

```svelte
<!-- Svelte — $state rune -->
<script lang="ts">
let count = $state(0);
const increment = () => { count += 1 };
</script>

<button onclick={increment}>Count: {count}</button>
```

Same source also emits Angular (signals), Solid, and Lit.

## Who it's for

Component-library and design-system authors who today hand-maintain separate React, Vue,
Svelte, and Angular bindings for a library that does its real work in vanilla JS. Write the
definition once; ship idiomatic consumers for all six.

## Built with Claude

Rozie was designed and built by a frontend engineer working alongside Claude (Anthropic's
AI) — not *generated* by it, **built with** it. Every architectural call, every compiler
edge case, every cross-framework quirk was reasoned through, tested, and verified by a
developer who knew what "idiomatic" had to mean in six different frameworks at once.

I'll be honest: I couldn't have built this alone. Six target frameworks, each with its own
reactivity model and its own footguns, is more surface than one person usually holds in
their head. AI is what made it tractable for one engineer to ship.

That's the part worth sitting with. It's an anxious moment for developers and AI — and
Rozie is a small data point for the optimistic case: AI in the hands of someone who
understands the craft is a force multiplier for building real tools for real developers.
Not a replacement for the engineer. An amplifier of one.

Rozie's whole premise is refusing to pick a side in the framework wars. It was built in
that same spirit about AI: what matters is whether the thing works, not which side of the
debate it came from. The output is here — idiomatic, compiled, and working. I'm happy to
let it speak for itself.

## Status

🚧 **Pre-release.** The compiler targets all six frameworks today; packages are being
prepared for their first public publish.
