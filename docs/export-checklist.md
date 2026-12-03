# Workflow export checklist

1. In n8n open the workflow > top-right menu > Download.
2. Open the JSON and search for: `access_token`, `EAA`, `Bearer`, your Sheet ID,
   Drive folder ID, Page ID.
3. Replace each with a placeholder such as `YOUR_PAGE_ID`.
4. Save as `workflow/facebook-video-poster.json`.
5. If a token was ever pasted into a node, revoke and regenerate it, even if
   you removed it before committing.
