# Timesheet Timezone Conversation

## User

The timesheet test is failing. Where do I start investigating this code?

## Assistant

I traced the failing assertion into the timesheet implementation and ran the smallest relevant test command.

The failing test is in [timesheets.test.ts](/Users/dhiraj/Downloads/21-timesheet-timezones/src/server/timesheets.test.ts). It expects Reni's `22:15Z` entry on November 17 to be counted as November 18 in Sofia.

Two issues needed to be separated:

- Under Node 20.19.5, Vitest did not start because that version is below the project's stated Node requirement.
- Under Node 22.22.3, Vitest ran and found one failing assertion.

The project README specifies Node 22.22.2+ or 24.15+. The test can be run with:

```bash
export PATH="$HOME/.nvm/versions/node/v22.22.3/bin:$PATH"
npm test -- src/server/timesheets.test.ts
```

The failing assertion is:

```ts
expect(days['2026-11-18']).toBe(90)
```

It receives `0` because [timesheets.ts](/Users/dhiraj/Downloads/21-timesheet-timezones/src/server/timesheets.ts) groups entries using [dayOf()](/Users/dhiraj/Downloads/21-timesheet-timezones/src/server/weeks.ts), and `dayOf()` currently returns the UTC date.

`2026-11-17T22:15:00Z` is November 17 in UTC, but Sofia is two hours ahead and is on November 18.

## User

How does the `Date` function take `owner.timeZone`?

## Assistant

`Date` represents an instant, while `owner.timeZone` determines how that instant is displayed locally. `Date` itself does not accept a timezone parameter.

Use `Intl.DateTimeFormat`:

```ts
export function dayOf(instant: string, timeZone: string) {
  const parts = new Intl.DateTimeFormat('en-CA', {
    timeZone,
    year: 'numeric',
    month: '2-digit',
    day: '2-digit'
  }).formatToParts(new Date(instant))

  const values = Object.fromEntries(
    parts
      .filter((part) => part.type !== 'literal')
      .map((part) => [part.type, part.value])
  )

  return `${values.year}-${values.month}-${values.day}`
}
```

Then pass the employee timezone when grouping:

```ts
const ofDay = entries.filter(
  (entry) => dayOf(entry.startedAt, owner.timeZone) === date
)
```

For Sofia, this conversion is correct:

```ts
dayOf('2026-11-17T22:15:00Z', 'Europe/Sofia')
// "2026-11-18"
```

Using `Intl.DateTimeFormat` also handles daylight-saving time changes for IANA zones such as `Europe/Sofia`.