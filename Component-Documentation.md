### Back Component
#### Description
Meant to go back to the previous page the user selected. There are a few options to display a custom alert if you're on a page that should have a confirmation.
```
<Back 
    warn={///*required: boolean}
    onBack={//custom function executes on click}
    alertMessage={//asks user question}
    alertConfirmText={//confirms question}
    confirmAction={//confirm button functions}
    alertDenyText={//denies question}
    denyAction={//deny button functions}
>
```

### TimeSelector Component
#### Description
A specific form section/component where a user can select for a specific day/date and time. This is primarily used for selecting from available times.

```
<TimeSelector
    type = { // *required: "teacher" / "room" }
    id = { // *required: int }
    initialSelect{ // *required: boolean. determines if you're setting an ongoing schedule or a 1 time schedule }
    />
```
    