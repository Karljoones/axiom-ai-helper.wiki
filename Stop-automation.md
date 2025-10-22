Use the `stop` function to stop your automation. You will need the following:

* The ViewerURL retrieved from a `trigger` call

For example: `"https://vnc.axiom.ai/vnc_lite.html?host=c-0023-v4-proxy.axiom.ai&port=443&autoconnect=true&password=PW&scale=local"`

Example implementation:

```
import { stop } from 'axiom-ai-helper'

...

try {
   const result = await stop("VIEWER_URL")
   console.log(result)
} catch (e) {
   console.error(e)
}
```

Axiom.ai reference: https://axiom.ai/docs/developers/api/requests#stop-automation