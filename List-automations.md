Use the `listAutomations` function to list your automations. You will need the following:

* API Key

Example implementation:

```
import { listAutomations } from 'axiom-ai-helper'

...

try {
   const result = await listAutomations("API_KEY")
   console.log(result)
} catch (e) {
   console.error(e)
}
```

Axiom.ai reference: https://axiom.ai/docs/developers/api/requests#list-of-automations