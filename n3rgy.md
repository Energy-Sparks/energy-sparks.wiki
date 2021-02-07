# Notes from meeting 5/2/2021

## Homebrew
- test the api using the https://homebrew.n3rgy.com/demo.html site (Raspberry Pi..!)
- 3 endpoints - demo, diagnose, data
- special endpoint to try to backfill missing dates (not part of api, yet)
- can use Homebrew to set up consent (but trusted consent not available from UI in live..)

## Nesting of MPANs and MPRN
- where MPAN and MPRN both exist, both will be available at top level
- i.e. ../mpan/electricity/.. and ../mprn/gas/..
- and will also be in nested format

## Elements
- number of elements can be 1 (normal), 2 (multiple devices), 3 (polyphase)
- never seen 2 or 3 IRL

## Dates
- readings data has "available cache" start and end dates
- these are dates for which data is cached in n3rgy database
- however, there may be dates outside that range in the meters - just not in cache yet
- they will likely keep requesting until they have all data
- they will store data going back 13 months from first requests (stored indefinitely)

## Inventory
- inventory only available on live (never implemented in sandbox)
- need to request the inventory, then poll every e.g. 5 seconds until it's available
- could look at installation date for expected earliest data
- could look at postcode for location confirmation

## status
- use error codes, 404 - not in DCC, 403 - exists but no consent

