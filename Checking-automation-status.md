Use the `checkStatus` or `runData` functions to check the status of your automation. You will need the following:

* API Key
* Automation name

Example implementation:

```
import { checkStatus } from 'axiom-ai-helper'

...

try {
   const result = await checkStatus("AUTOMATION_NAME", "API_KEY")
   console.log(result)
} catch (e) {
   console.error(e)
}
```

Axiom.ai reference: https://axiom.ai/docs/developers/api/requests#automation-status-and-results