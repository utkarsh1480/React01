# Sweety | Add Reading form ki testing

**React Testing Library + Vitest • Hinglish study guide**

Is guide ko padhne ke baad tumhe khud bata paana chahiye ki **39 enter karne par test mein kya check karoge, 40 enter karne par kya badlega, aur database ke bina ye kaise pata chalega.**

> Yeh study material hai. Neeche ke commands aur code examples proposed hain. Abhi project mein test setup install nahi kiya gaya hai, aur examples execute nahi kiye gaye hain.

## Padhne ka order

1. [Ek example se socho](#1-ek-example-se-socho)
2. [Sweety ka actual flow](#2-sweety-ka-actual-flow)
3. [Tools aur setup](#3-tools-aur-setup)
4. [Element kaise dhoondhein](#4-element-kaise-dhoondhein)
5. [Mocks aur router](#5-mocks-aur-router)
6. [Pehla test](#6-pehla-test)
7. [Success aur reset](#7-success-aur-reset)
8. [Errors aur retry](#8-errors-aur-retry)
9. [Loading aur double submit](#9-loading-aur-double-submit)
10. [Dates aur dashboard](#10-dates-aur-dashboard)
11. [18 test cases](#11-18-test-cases)
12. [Run aur debug](#12-run-aur-debug)
13. [Interview aur practice](#13-interview-aur-practice)

Pehli baar chapters 1–6 padho. Phir code hide karke 39 wala test khud likhne ki koshish karo. Revision ke time seedha chapter 11 kholo.

## 1. Ek example se socho

Maan lo tumne After lunch select kiya, glucose mein `39` likha aur **Save reading** dabaya. Ab do alag sawaal hain.

1. User ko sahi error dikha?
2. Kya form ne galti se invalid reading save karne ki request bhi bhej di?

Sirf pehla check karoge toh ek serious bug miss ho sakta hai. Component error dikhane ke baad bhi API call kar sakta hai agar developer validation ke baad `return` lagana bhool gaya.

```js
expect(screen.getByRole('alert')).toHaveTextContent(
  'Value must be between 40 and 600 mg/dL.'
)
expect(createReading).not.toHaveBeenCalled()
```

Ab input `40` kar do. Expected result badal gaya. Form ko service ek baar call karni chahiye, glucose ko number banana chahiye aur successful response aane ke baad confirmation dikhana chahiye.

Is tarah **Arrange, Act, Assert** ka pattern milta hai.

| Phase | Khud se poochho | Sweety mein example |
|---|---|---|
| Arrange | Test ke shuru mein kya ready hona chahiye? | Page render, fixed date, service response |
| Act | User kya karega? | Slot choose, value type, Save click |
| Assert | Kaunsi observable baat sahi honi chahiye? | Error, exact payload, confirmation, reset |

Ek test mein ek behaviour rakho. Us behaviour ko prove karne ke liye multiple related assertions bilkul theek hain.

## 2. Sweety ka actual flow

Project mein ye files side by side kholna helpful rahega.

| File under `Frontend/src` | Kya padhna hai |
|---|---|
| `pages/AddReading.jsx` | Form state, `handleSubmit`, validation, success aur errors |
| `components/readings/TimeSlots.jsx` | Label aur radio ka relation, disable hone ka behaviour |
| `components/readings/RecentReadings.jsx` | Mount par fetch aur successful save ke baad refresh |
| `service/reading.service.js` | `createReading` aur `getReadings` ka response |
| `lib/readingDates.js` | India timezone, valid dates aur date shifting |
| `components/ui/Loader.jsx` | Loader ka `role="status"` aur portal |

```text
AddReading page khulta hai
  ├─ URL se date aur slot padhta hai
  └─ RecentReadings → getReadings()

User Save reading click karta hai
  ├─ Invalid input → alert → yahin return
  └─ Valid input → isSaving = true → createReading(payload)
       ├─ Success → confirmation, glucose aur slot reset, history refresh
       ├─ Failure → error message, entered values preserve
       └─ finally → isSaving = false
```

### Validation order kyun matter karta hai?

`handleSubmit` pehli failed condition par return karta hai. Current order hai date missing → future date → missing slot → blank value → whole number check → range check.

Agar tum blank glucose ka test likh rahe ho aur slot choose nahi kiya, tumhe “Please select a time slot.” milega. Test ko jis rule tak pahunchna hai usse pehle waali conditions valid rakho.

### Kya prove hota hai?

| Test type | Sweety mein example | Iski boundary |
|---|---|---|
| Unit | `shiftDate` leap day ko sahi handle karta hai | Ek function |
| Component | Form submit karke error ya success check karna | Real React UI, mocked reading service |
| Backend integration | Duplicate date aur slot par HTTP 409 | Express aur persistence ki actual setup par depend karta hai |
| End-to-end | Browser mein login, save, reload, Logbook mein entry | Running app aur test database |

Yahan focus component tests par hai. Duplicate error ka mock sirf ye prove karta hai ki React us message ko dikhata hai. Unique constraint aur user isolation backend ke alag tests se verify karne honge.

## 3. Tools aur setup

| Tool | Simple meaning |
|---|---|
| Vitest | `it` blocks run karta hai, failures report karta hai aur mocks deta hai |
| jsdom | Node process mein DOM APIs deta hai. Actual browser layout verify karne ke liye Chrome chahiye |
| React Testing Library | React component render karke UI query karne deta hai |
| DOM Testing Library | Role, label aur text jaise queries provide karta hai |
| user-event | Typing, focus aur clicking jaise user interactions simulate karta hai |
| jest-dom | `toBeDisabled`, `toHaveValue` aur `toBeChecked` jaise readable assertions deta hai |
| MemoryRouter | Browser address bar change kiye bina ek test URL provide karta hai |

### Future setup reference

Implementation start karne par ye commands `Frontend` directory se chalengi. `-D` packages ko development dependencies ke roop mein record karta hai.

```bash
cd ~/Sweety-Blood-Glucose-Tracker/Frontend
npm install -D vitest jsdom @testing-library/react @testing-library/dom @testing-library/jest-dom @testing-library/user-event
```

`vite.config.js` ke existing `defineConfig({ ... })` mein `plugins`, `server` aur `resolve` ke saath ek aur property add hogi. Existing proxy aur `@` alias preserve karna.

```js
test: {
  environment: 'jsdom',
  setupFiles: ['./tests/setup.js'],
},
```

`package.json` ke existing `scripts` mein ye two entries merge karni hain.

```json
{
  "test": "vitest run",
  "test:watch": "vitest"
}
```

Proposed `Frontend/tests/setup.js`

```js
import '@testing-library/jest-dom/vitest'
import { cleanup } from '@testing-library/react'
import { afterEach } from 'vitest'

afterEach(() => {
  cleanup()
})
```

`cleanup()` rendered components ko unmount karta hai. Isse previous form next test mein nahi bachta. Service mocks ki call history alag cheez hai, uske liye next chapters mein `vi.resetAllMocks()` use karenge.

## 4. Element kaise dhoondhein

`screen` rendered document mein UI dhoondhne ka interface hai. Query choose karte waqt socho ki user control ko kaise pehchanta hai.

```js
screen.getByLabelText('Reading date')
screen.getByRole('radio', { name: 'After lunch' })
screen.getByRole('textbox', { name: 'Blood glucose' })
screen.getByRole('button', { name: 'Save reading' })
screen.getByRole('alert')
```

Blood glucose input ka `type="text"` hai aur `inputMode="numeric"` hai. Mobile keyboard numeric ho sakta hai, lekin accessible role `textbox` hi hai. Date input ko label se query karna reliable hai.

| Query | Kab use karni hai | Element missing ho toh |
|---|---|---|
| `getBy...` | Abhi screen par present hona chahiye | Turant throw |
| `queryBy...` | Absence verify karni hai | `null` |
| `findBy...` | Async action ke baad aayega | Retry ke baad timeout |
| `getAllBy...` | Multiple matches expected hain | Zero matches par throw |

Single-element queries multiple matches par bhi fail karti hain. Example mein `getByText('After lunch')` ambiguous ho sakta hai jab Recent readings mein bhi After lunch likha ho. Radio ka role search scope ko precise banata hai.

```js
expect(screen.queryByRole('alert')).not.toBeInTheDocument()
expect(screen.getAllByRole('radio')).toHaveLength(4)
const message = await screen.findByText(/Saved 120 mg\/dL/)
expect(message).toBeVisible()
```

**Sweety-specific detail:** Save confirmation aur recent readings ka loader dono `role="status"` use karte hain. Save ke baad kuch time ke liye dono exist kar sakte hain. Exact confirmation text dhoondhne se loader ko galti se success samajhne se bachoge.

## 5. Mocks aur router

### Mock ka basic idea

`vi.fn()` ek function deta hai jo yaad rakhta hai kitni baar call hua aur kaunse arguments mile. Tum uski return value bhi control kar sakte ho.

```js
const add = vi.fn()
add(120)
expect(add).toHaveBeenCalledTimes(1)
expect(add).toHaveBeenCalledWith(120)
```

`vi.mock` imported module replace karta hai. Sweety mein service ke do functions mock karne padenge. `createReading` form use karta hai aur `getReadings` child component use karta hai. Sirf pehle ko mock karoge toh page render hote hi child fail ho sakta hai.

### Proposed test file ka starting block

Chapters 5–10 ke test examples same `Frontend/tests/AddReading.test.jsx` file ke liye hain. Starting block ek baar likhna. Agle chapters ke `it(...)` uske neeche aayenge. Chapter 11 ke saare cases ki list alag checklist hai.

```jsx
import { beforeEach, expect, it, vi } from 'vitest'
import { fireEvent, render, screen, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { MemoryRouter } from 'react-router-dom'
import AddReading from '@/pages/AddReading'
import { createReading, getReadings } from '@/service/reading.service'
import { getToday, shiftDate } from '@/lib/readingDates'

vi.mock('@/service/reading.service', () => ({
  createReading: vi.fn(),
  getReadings: vi.fn(),
}))

beforeEach(() => {
  vi.resetAllMocks()
  getReadings.mockResolvedValue({ data: { readings: [] } })
})

async function renderForm(url = '/logbook/new?date=2024-02-29') {
  const user = userEvent.setup()

  render(
    <MemoryRouter initialEntries={[url]}>
      <AddReading />
    </MemoryRouter>
  )

  // RecentReadings ka pehla request complete hone do.
  await screen.findByText(/No readings yet/)

  return {
    user,
    date: screen.getByLabelText('Reading date'),
    lunch: screen.getByRole('radio', { name: 'After lunch' }),
    glucose: screen.getByRole('textbox', { name: 'Blood glucose' }),
    save: screen.getByRole('button', { name: 'Save reading' }),
  }
}
```

Is helper mein `2024-02-29` ek fixed, valid past date hai. Isse aaj ki date badalne par success message ka expected text nahi badlega. Helper empty history assume karta hai. Agar populated history test karni ho, empty-state wait ko us test ke expected content se replace karna.

### Response ki shape kaise decide ki?

`AddReading.jsx` success par `response.data.reading` padhta hai. `RecentReadings.jsx` `response.data.readings` padhta hai. Isliye singular aur plural ka difference important hai.

```js
getReadings.mockResolvedValue({ data: { readings: [] } })
createReading.mockResolvedValueOnce({ data: { reading: savedReading } })
```

Yahan `savedReading` us response object ka naam hai jo success test mein define karoge. `mockResolvedValueOnce` next call ke liye fulfilled Promise deta hai. `mockRejectedValueOnce` rejected Promise deta hai. History multiple times fetch ho sakti hai, isliye uska default mock har call ke liye available hai.

`vi.clearAllMocks()` se call history clear hoti hai. `vi.resetAllMocks()` implementations ko bhi reset karta hai, isliye default history response reset ke baad set kiya hai.

## 6. Pehla test

```jsx
it('rejects 39 before sending a save request', async () => {
  const { user, lunch, glucose, save } = await renderForm()

  await user.click(lunch)
  await user.type(glucose, '39')
  await user.click(save)

  expect(screen.getByRole('alert')).toHaveTextContent(
    'Value must be between 40 and 600 mg/dL.'
  )
  expect(createReading).not.toHaveBeenCalled()
})
```

**Dry run** — Date already set hai. Lunch click se slot `AFTER_LUNCH` banta hai. Typing ke baad state mein `'39'` string hai. Digits check pass hota hai, `Number('39')` se 39 milta hai aur range check fail hota hai. Function wahin return karta hai. History read pehle hi ho chuki hai, isliye hum specifically `createReading` ki zero calls check kar rahe hain.

### Same logic ko multiple inputs par kaise chalayein?

```jsx
it.each([
  ['39', 'Value must be between 40 and 600 mg/dL.'],
  ['601', 'Value must be between 40 and 600 mg/dL.'],
  ['120.5', 'Glucose value must be a whole number.'],
  ['abc', 'Glucose value must be a whole number.'],
])('rejects glucose input %s', async (input, message) => {
  const { user, lunch, glucose, save } = await renderForm()
  await user.click(lunch)
  await user.type(glucose, input)
  await user.click(save)

  expect(screen.getByRole('alert')).toHaveTextContent(message)
  expect(createReading).not.toHaveBeenCalled()
})
```

`it.each` ki har row independent test banegi. Ye version use karo toh upar wala standalone 39 test repeat karna zaroori nahi. Blank input ke liye typing skip karo. `user.type(input, '')` kuch versions mein error deta hai.

## 7. Success aur reset

Ab valid input ka test dekho. Is baar payload, UI aur reset tino check karenge.

```jsx
it.each([40, 120, 600])('saves %i and clears the form', async value => {
  const reading = {
    date: '2024-02-29',
    slot: 'AFTER_LUNCH',
    value,
  }
  createReading.mockResolvedValueOnce({ data: { reading } })

  const { user, date, lunch, glucose, save } = await renderForm()
  await user.click(lunch)
  await user.type(glucose, String(value))
  await user.click(save)

  expect(createReading).toHaveBeenCalledTimes(1)
  expect(createReading).toHaveBeenCalledWith(reading)
  expect(await screen.findByText(
    `Saved ${value} mg/dL for 2024-02-29.`
  )).toBeVisible()

  expect(glucose).toHaveValue('')
  expect(lunch).not.toBeChecked()
  expect(date).toHaveValue('2024-02-29')
  expect(screen.queryByRole('alert')).not.toBeInTheDocument()
})
```

- `user.type` ko text chahiye, isliye `String(value)` use kiya.
- Expected payload mein `value` number hai. Agar developer string `"120"` bhej de, test fail hoga.
- Success par glucose aur slot reset hote hain. Selected date rehni chahiye, taaki same din ki next reading easily enter ho.
- `40` aur `600` inclusive boundaries hain. `39, 40, 600, 601` ka group off-by-one bugs pakadta hai.

### Recent readings bhi refresh hui?

Service ko do baar call karna aur updated value dikhana alag checks hain. UI refresh test ke liye pehle empty history, phir saved reading return karao.

```jsx
it('shows the saved reading in recent history', async () => {
  const reading = {
    id: 'sample-1', date: '2024-02-29', slot: 'AFTER_LUNCH', value: 137,
  }
  getReadings
    .mockResolvedValueOnce({ data: { readings: [] } })
    .mockResolvedValue({ data: { readings: [reading] } })
  createReading.mockResolvedValueOnce({ data: { reading } })

  const { user, lunch, glucose, save } = await renderForm()
  await user.click(lunch)
  await user.type(glucose, '137')
  await user.click(save)

  // RecentReadings ek aside hai, jiska role complementary hai.
  await waitFor(() => {
    expect(screen.getByRole('complementary')).toHaveTextContent('137 mg/dL')
  })
})
```

`waitFor` callback ko dobara run kar sakta hai. Uske andar assertion rakho. Agar click bhi andar rakh diya toh multiple submissions trigger ho sakte hain.

## 8. Errors aur retry

### Duplicate slot ya full day

User ne valid data bheja hai. Server ko pata hai ki us date ki kaunsi readings already stored hain. Test mein server ka possible response set karo.

```jsx
it.each([
  'You already have an After lunch reading for this date.',
  'You can add only 4 readings per day.',
])('displays the server message and keeps input: %s', async message => {
  createReading.mockRejectedValueOnce({
    response: { status: 409, data: { message } },
  })

  const { user, lunch, glucose, save } = await renderForm()
  await user.click(lunch)
  await user.type(glucose, '120')
  await user.click(save)

  expect(await screen.findByRole('alert')).toHaveTextContent(message)
  expect(createReading).toHaveBeenCalledTimes(1)
  expect(glucose).toHaveValue('120')
  expect(lunch).toBeChecked()
  expect(save).toBeEnabled()
})
```

Yahan save call **ek baar** expected hai. Local validation failure mein save call **zero** expected thi. Ye distinction interview mein explain kar paana useful hai.

### Network down hua, phir retry successful hua

```jsx
it('lets the user retry without typing everything again', async () => {
  const reading = { date: '2024-02-29', slot: 'AFTER_LUNCH', value: 120 }
  createReading
    .mockRejectedValueOnce(new Error('Network Error'))
    .mockResolvedValueOnce({ data: { reading } })

  const { user, lunch, glucose, save } = await renderForm()
  await user.click(lunch)
  await user.type(glucose, '120')
  await user.click(save)

  expect(await screen.findByRole('alert')).toHaveTextContent(
    'Could not save the reading. Please try again.'
  )
  expect(glucose).toHaveValue('120')
  expect(save).toBeEnabled()

  await user.click(save)

  expect(await screen.findByText('Saved 120 mg/dL for 2024-02-29.')).toBeVisible()
  expect(screen.queryByRole('alert')).not.toBeInTheDocument()
  expect(createReading).toHaveBeenCalledTimes(2)
})
```

Network error mein `error.response` absent ho sakta hai. Form ka `err.response?.data?.message` safely `undefined` dega aur fallback message dikhega. Retry mein dobara type nahi kiya. Isi se prove hota hai ki input preserve hua.

## 9. Loading aur double submit

Immediate successful mock itni jaldi resolve ho sakta hai ki test ko loading state dikhe hi na. Is test mein promise ko manually pending rakhenge. Jab assertions complete ho jaayen tab response release karenge.

```jsx
it('blocks another save while a request is pending', async () => {
  let finishSave
  const pendingSave = new Promise(resolve => {
    finishSave = resolve
  })
  createReading.mockReturnValueOnce(pendingSave)

  const { user, date, lunch, glucose, save } = await renderForm()
  await user.click(lunch)
  await user.type(glucose, '120')
  await user.click(save)

  expect(save).toBeDisabled()
  expect(save).toHaveTextContent('Saving…')
  expect(date).toBeDisabled()
  expect(glucose).toBeDisabled()
  expect(lunch).toBeDisabled()

  // Form-level guard bhi check karo, kyunki disabled button click nahi hota.
  fireEvent.submit(save.form)
  expect(createReading).toHaveBeenCalledTimes(1)

  const reading = { date: '2024-02-29', slot: 'AFTER_LUNCH', value: 120 }
  finishSave({ data: { reading } })
  expect(await screen.findByText('Saved 120 mg/dL for 2024-02-29.')).toBeVisible()
  expect(save).toBeEnabled()
})
```

`finishSave` ko response release karne wala function samjho. Har test mein ye pattern use karna zaroori nahi. Yeh tab useful hai jab pending request ke beech ka UI verify karna ho. Agar React `act(...)` warning de, manual promise resolution ko `await act(async () => { ... })` mein wrap karo aur `act` React Testing Library se import karo.

## 10. Dates aur dashboard

### Future date

```jsx
it('rejects tomorrow using the app calendar', async () => {
  const { user, date, lunch, glucose, save } = await renderForm()
  const tomorrow = shiftDate(getToday(), 1)
  fireEvent.change(date, { target: { value: tomorrow } })
  await user.click(lunch)
  await user.type(glucose, '120')
  await user.click(save)

  expect(screen.getByRole('alert')).toHaveTextContent(
    'Date cannot be in the future.'
  )
  expect(createReading).not.toHaveBeenCalled()
})
```

Date input ko ISO format `YYYY-MM-DD` chahiye. `fireEvent.change` se exact value set karna convenient hai. Is example mein browser date picker ka actual calendar test nahi hota. `getToday()` app ki India timezone use karta hai. Future rule check ho raha hai, timezone helper ki correctness ka independent proof alag test se milega.

### Dashboard se prefilled form

```jsx
it('uses the date and slot selected on the dashboard', async () => {
  const { date, lunch } = await renderForm(
    '/logbook/new?from=dashboard&date=2024-02-29&slot=AFTER_LUNCH'
  )

  expect(date).toHaveValue('2024-02-29')
  expect(lunch).toBeChecked()
  expect(screen.getByRole('link', { name: 'Go back' }))
    .toHaveAttribute('href', '/dashboard?date=2024-02-29')
})
```

`MemoryRouter` ka `initialEntries` component ke liye starting URL decide karta hai. `useSearchParams()` usi se `date`, `slot` aur `from` padhta hai. Is test mein browser ya Dashboard component ko manually open karna nahi padta.

## 11. 18 test cases

Ye planned checklist hai. Har row ko independent test ya `it.each` ki row bana sakte ho. Is table ko executed results ke roop mein submit mat karna.

| # | Input ya action | Expected UI | `createReading` calls |
|---|---|---|---|
| 1 | Form open | Date, 4 radio buttons, glucose aur Save visible | 0 |
| 2 | Date clear | Please select a reading date. | 0 |
| 3 | Tomorrow | Date cannot be in the future. | 0 |
| 4 | Slot missing, value 120 | Please select a time slot. | 0 |
| 5 | Glucose blank ya spaces | Please enter a glucose value. | 0 |
| 6 | 39 | Range error | 0 |
| 7 | 601 | Range error | 0 |
| 8 | 120.5 | Whole number error | 0 |
| 9 | abc | Whole number error | 0 |
| 10 | 40 | Success | 1 |
| 11 | 600 | Success | 1 |
| 12 | 120, After lunch | Correct date, enum and numeric value | 1 |
| 13 | Slot duplicate | API error visible, input preserved | 1 |
| 14 | Day already full | Four-readings message | 1 |
| 15 | Network down | Retry possible, fallback error | 1 before retry |
| 16 | Successful save | Slot and glucose reset, date stays | 1 |
| 17 | Pending save, second submit | Disabled controls, one request | 1 |
| 18 | Dashboard link | Prefilled date, slot and correct back URL | 0 |

Extra practice ke liye `' 120 '`, `'1e2'`, invalid slot query, history fetch failure aur retry success try karo. Expected output pehle khud predict karo, phir source se compare karo.

## 12. Run aur debug

Setup complete hone ke baad `Frontend` se run karna.

```bash
# Saare frontend tests ek baar
npm test

# Sirf reading form ki file
npm test -- tests/AddReading.test.jsx

# Sirf matching naam wale tests
npm test -- -t "rejects"

# File edit karte waqt tests repeat karna
npm run test:watch

# Production build bhi check karna
npm run build
```

`npm test` ka result tabhi meaningful hai jab test file discover hui ho. Output mein file count, passed, failed aur skipped counts dekho. Build ka pass hona alag check hai.

| Problem | Sabse pehle kya dekho |
|---|---|
| `document is not defined` | Vitest environment `jsdom` configured hai? |
| `toBeInTheDocument` missing | Setup file load hui? Import ka ending `/vitest` hai? |
| Router context error | `AddReading` ko `MemoryRouter` mein wrap kiya? |
| `getReadings is not a function` | Service mock mein dono functions hain? |
| Empty history ka wait timeout | Mock ka response `{ data: { readings: [] } }` hai? |
| Date ke badle slot error | Date control ka actual `value` inspect karo |
| Whole-number error ke badle missing-slot error | Slot click kiya aur `await` lagaya? |
| Multiple elements found | `getByRole` mein name do, ya `within` se scope narrow karo |
| Success text nahi mil raha | Mock ka singular `reading` aur selected date match karte hain? |
| Test akela pass, suite mein fail | Mocks reset, DOM cleanup aur pending promises check karo |
| Request kabhi finish nahi hoti | Pending mock ka `finishSave` call hua? |

### Failure investigate karne ki chhoti routine

1. Sirf failing test run karo.
2. Assertion se just pehle `screen.debug()` laga ke rendered HTML dekho.
3. `console.log(createReading.mock.calls)` se actual arguments dekho. Sirf fake test data log karo.
4. Check karo ki request zero, one ya multiple times gayi.
5. Expected behaviour assignment se match karo. Sirf test green karne ke liye assertion weak mat karo.
6. Debug logs hatao aur full suite dobara run karo.

## 13. Interview aur practice

**Q. Why React Testing Library?**

“I test the form through its labels, controls and visible messages. For an invalid glucose value, I check both the error message and that the save service was never called.”

**Q. Why mock the service?**

“I can simulate success, duplicate readings, network failure and slow requests in a repeatable way. I separately test the API and database rules.”

**Q. Why test both 39 and 40?**

“39 must fail and 40 must pass. Together they catch a boundary mistake such as using less-than-or-equal instead of less-than.”

**Q. Agar mock khud banaya, toh kya test genuine hai?**

Haan, agar tum real component ka behaviour check kar rahe ho. Fake response ke baad form ne input preserve kiya ya clear kiya, ye React decide karta hai. Mock ka response wahi hai jo tumne set kiya tha, bas itna assert karne se form ka behaviour prove nahi hota.

**Q. Kab `findBy` aur kab `waitFor`?**

Async result mein ek element appear hota hai toh `findBy` simple hai. Existing element ka text update ya service call count check karna ho toh `waitFor` useful hai. Fixed `setTimeout` se test latency par dependent ho jaata hai.

### Khud try karo

- [ ] Bina sample dekhe missing-slot ka test likho. Glucose 120 pehle enter karo.
- [ ] `it.each` mein `'1e2'` add karo. Socho JavaScript `Number('1e2')` ko accept karta hai, phir bhi form use kyun reject karta hai.
- [ ] Failed save ke baad slot aur value preserve hone ka test likho.
- [ ] Saved reading visible ho lekin recent history request fail ho jaaye toh dono messages kaise verify karoge?
- [ ] Ek line mein explain karo ki component tests pass hone par bhi real API test kyun chahiye.

### Official references

- [Testing Library — queries](https://testing-library.com/docs/queries/about/) for roles, labels aur query selection.
- [Testing Library — user-event](https://testing-library.com/docs/user-event/intro/) for typing aur click simulation.
- [Testing Library — async methods](https://testing-library.com/docs/dom-testing-library/api-async/) for `findBy` aur `waitFor`.
- [Vitest — mocking modules](https://vitest.dev/guide/mocking/modules) for `vi.mock`.
- [Vitest — test environments](https://vitest.dev/guide/environment) for jsdom setup.
- [React Router — MemoryRouter](https://reactrouter.com/api/declarative-routers/MemoryRouter) for test URLs.

---

**Revision shortcut** — Invalid data → clear error + zero save calls. Valid data → one correct payload + success + reset. Server error → input preserve + retry. Pending request → controls disabled + no duplicate submission.

