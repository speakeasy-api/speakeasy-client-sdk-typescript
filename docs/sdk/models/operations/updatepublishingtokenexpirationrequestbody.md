# UpdatePublishingTokenExpirationRequestBody

The publishing token to update

## Example Usage

```typescript
import { UpdatePublishingTokenExpirationRequestBody } from "@speakeasy-api/speakeasy-client-sdk-typescript/sdk/models/operations";

let value: UpdatePublishingTokenExpirationRequestBody = {
  validUntil: new Date("2026-10-04T17:11:35.948Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `tokenName`                                                                                   | *string*                                                                                      | :heavy_minus_sign:                                                                            | The new name for the publishing token.                                                        |
| `validUntil`                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | The new expiration date for the publishing token.                                             |