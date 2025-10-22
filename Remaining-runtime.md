Use the `remainingRuntime` function to check your remaining runtime. You will need the following:

* API Key

Example implementation:

```
import { remainingRuntime } from 'axiom-ai-helper'

...

try {
   const result = await remainingRuntime("API_KEY")
   console.log(result)
} catch (e) {
   console.error(e)
}
```

Axiom.ai reference: https://axiom.ai/docs/developers/api/requests#remaining-runtime