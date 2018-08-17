After you've configured the settings you are ready to use this plugin. It's used through the global `craft` variable in twig. We have made it really easy and logical to use. The table below explains how it works:

### Variables

The variables below simply return the exact same as the Waitwhile API does. Currently this uses the v1 API for Waitwhile.

| Variable  | API Reference | Implemented |
| ------------- | ------------- | ------------- |
| craft.waitwhile.getWaitlist  | [Retrieve a waitlist](https://api.waitwhile.com/docs/#tag-Waitlists)  | Yes  |
| craft.waitwhile.getAllWaitlists  | [List all waitlists](https://api.waitwhile.com/docs/#tag-Waitlists)  | Yes  |
| craft.waitwhile.getWaitlistStatus  | [Waitlist waitlist status](https://api.waitwhile.com/docs/#tag-Waitlists)  | Yes  |
| craft.waitwhile.getWaitingGuests  | [List all waiting guests](https://api.waitwhile.com/docs/#tag-Guests)  | Yes  |

### Twig Extension

We've added some twig filters for ease of use with the business hours and estimated wait time. Simply use the filter `waitwhile_unix_ms_to_human` to convert the unix ms timestamp to a `HH:mm` format, or `waitwhile_unix_ms_to_minutes` to convert the unix ms timestamp to minutes.
