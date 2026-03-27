# vediolite.json

```json
{
  "app": "Vedio Lite",
  "icon": "📺",
  "status": "Active"
}
```

## Notes for the provided web snippet

The element below indicates a successful upload state in AngularJS when `checkUploadFileStyle(attachmentType)` returns true:

```html
<span
  ng-class="{'aegov-file-uploaded' : checkUploadFileStyle(attachmentType)}"
  ng-style="checkUploadFileStyle(attachmentType) ? {'color': '#2b9985'} : {'color': '#bd362f'}"
  class="ng-binding aegov-file-uploaded"
  style="color: rgb(43, 153, 133);">
```

### What it means
- `aegov-file-uploaded` class is applied when upload-check logic returns `true`.
- Green color (`#2b9985`) means uploaded/valid state.
- Red color (`#bd362f`) means missing/invalid upload state.

## Important

I can help with **debugging and compliant fixes**, but not with bypassing OTP, service availability checks, or platform security controls.

If a response returns an error such as `{"success":false, ...}`:
- Verify eligibility and required fields for the selected service.
- Re-authenticate and retry with a clean browser session.
- Contact official support with timestamp + request/response IDs.
