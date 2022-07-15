# Input

## Attributes
1. label: Text up to the input
2. v-model: A variable so changed value will be set to.
3. icon: an Iconify icon.
4. placeholder: A hint-text before typing a value.
5. type: Default input types.

## Slot
Slot elements will be set to the left of the input. In `Usage` used a button for an action.

## Usage
```HTML
<UiInput v-model="model" w="96" icon="i-clarity-email-solid" label="Label" placeholder="Placeholder" type="text">
  <!-- Action Buttons -->
  <button>Add</button>
</UiInput>
```