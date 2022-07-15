# 1. Input
**Attributes**
1. label: Text up to the input
2. v-model: A variable so changed value will be set to.
3. icon: an Iconify icon.
4. placeholder: A hint-text before typing a value.
5. type: Default input types.

**Slot**
Slot elements will be set to the left of the input. In `Usage` used a button for an action.

**Usage**
```HTML
<UiInput v-model="model" w="96" icon="i-clarity-email-solid" label="Label" placeholder="Placeholder" type="text">
  <!-- Action Buttons -->
  <button>Add</button>
</UiInput>
```

***

# 2. Dropdown

**Attributes**
1. label: Text up to the input
2. v-model: A variable so changed value will be set to. If we pass array of objects (id, value) then id will be returned.
3. icon: an Iconify icon.
4. placeholder: A hint-text before typing a value.
5. type: Default input types.
6. list: Array of objects which has two keys (id, value).
7. multiple: If we add multiple attribute then user can select multiple items and the data that returned to the model will be as string of array (which need to be parsed to convert it to array data type).

**Slot**
Slot elements will be set to the left of the input. In `Usage` used a button for an action.

**Usage**
```HTML
<UiDropdown v-model="dropdown" :list="[
  {id: 1, value: 'John'},
  {id: 2, value: 'Jane'},
]" label="Select One" placeholder="Type to search" icon="i-bxs-search" multiple w="96">
  <button>Save</button>
</UiDropdown>
```