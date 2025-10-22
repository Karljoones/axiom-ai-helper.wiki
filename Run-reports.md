Use the `runReports` function to retrieve your run reports. You will need the following:

* API Key
* Count (optional)

Example implementation:

```
import { runReports } from 'axiom-ai-helper'

...

try {
   const result = await runReports("API_KEY", 5)
   console.log(result)
} catch (e) {
   console.error(e)
}
```

Axiom.ai reference: https://axiom.ai/docs/developers/api/requests#run-reports