Use the `trigger` function to trigger your automation. You will need the following:

* API Key
* Automation name

Example implementation:

```
import { trigger } from 'axiom-ai-helper'

...

try {
   const result = await trigger("AUTOMATION_NAME", "API_KEY")
   console.log(result)
} catch (e) {
   console.error(e)
}
```

Axiom.ai reference: https://axiom.ai/docs/developers/api/requests#triggering-an-automation