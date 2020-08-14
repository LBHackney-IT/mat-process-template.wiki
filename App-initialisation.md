# App initialisation

When a housing officer, manager or any other user visits any of the applications from the Hub, a certain set of very specific actions happen that initialise the app before it can be used.

When coming from Hub, the link path should always be at the root of each application, not a subdirectory. This is because the app determines where to go next based on the information passed to it from query parameters on the url.

 e.g:

- Tenancy & Household Check (THC): `https://{appBaseUrl}/thc/`
- Introductory Tenancy Visit (ITV): `https://{appBaseUrl}/itv/`
- Home Check (HC): `https://{appBaseUrl}/hc/`

## Query parameters

