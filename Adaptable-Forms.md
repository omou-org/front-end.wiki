# Purpose
We want a framework to easily create forms that will:
1. Create and store specified field values
2. Validate all fields
3. Create sections to group fields
4. Fill field values when editing an existing object
5. Dynamically generate form + fields based on route parameters

# Components
```
<Form
  base={ // Required Object: the fields + field structures to render }
  initialData= { // Required Object: the initial data to populate the fields with }
  title={ // Required String: the title to display at the top of the form }
  onSubmit={ // Required Function: to call when the form is submitted }
  receipt={ // Optional React Component: displays how to render form receipt. Will default to <FormReceipt/> component. 
  />
```