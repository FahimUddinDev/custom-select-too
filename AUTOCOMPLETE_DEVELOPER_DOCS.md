# AutocompleteInput Class - Developer Documentation

## Overview

The `AutocompleteInput` class is a reusable JavaScript component that provides autocomplete functionality for HTML input fields. It supports both static suggestion lists and dynamic async search, with features like keyboard navigation, cascading dropdowns, and error handling.

## Table of Contents

1. [Installation & Setup](#installation--setup)
2. [Basic Usage](#basic-usage)
3. [Constructor Parameters](#constructor-parameters)
4. [Configuration Options](#configuration-options)
5. [Public Methods](#public-methods)
6. [Event Handlers](#event-handlers)
7. [Data Format](#data-format)
8. [Advanced Features](#advanced-features)
9. [Examples](#examples)
10. [Troubleshooting](#troubleshooting)

## Installation & Setup

### HTML Structure Required

```html
<div class="relative rounded error_wrapper">
  <label for="myInput" class="text-16 text-black">Label Text</label>
  <div class="relative mt-1.5">
    <div class="flex gap-2">
      <div class="w-full relative">
        <div class="flex items-center relative">
          <input
            id="myInput"
            type="text"
            placeholder="Enter text..."
            class="w-full rounded outline-none focus:outline-none px-4 py-3 border border-gray-300 bg-white"
            autocomplete="off"
          />
          <svg
            class="absolute right-3 transform transition-transform"
            width="12"
            height="6"
            viewBox="0 0 12 6"
            fill="none"
          >
            <path
              d="M11 1L6 5L0.999999 0.999999"
              stroke="#0A192F"
              stroke-width="1.5"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
          </svg>
        </div>
        <div
          id="myInput-suggestions"
          class="suggestions-container absolute w-full bg-white border border-gray-300 rounded mt-1 hidden max-h-[200px] overflow-y-auto z-10 shadow-lg"
        ></div>
      </div>
    </div>
  </div>
  <input type="hidden" id="selectedMyInput" name="my_input_id" value="" />
  <p class="text-12 pt-1 text-red-500 hidden error-message">
    Error message will be shown here
  </p>
</div>
```

### CSS Classes Required

```css
.suggestion-item:hover {
  background-color: #f3f4f6;
}

.suggestion-item.selected {
  background-color: #3b82f6;
  color: white;
}

.loading-spinner {
  border: 2px solid #f3f3f3;
  border-top: 2px solid #3498db;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

.error-border {
  border-color: #ef4444 !important;
}

.suggestions-container {
  z-index: 1000;
}
```

## Basic Usage

### Simple Autocomplete

```javascript
// Create instance
const autocomplete = new AutocompleteInput(
  "myInput", // Input element ID
  "myInput-suggestions", // Suggestions container ID
  {
    onSelect: (item) => {
      console.log("Selected:", item);
    },
  }
);

// Set suggestions
const suggestions = [
  { value: "1", label: "Option 1" },
  { value: "2", label: "Option 2" },
  { value: "3", label: "Option 3" },
];

autocomplete.setSuggestions(suggestions);
```

### Async Search

```javascript
const autocomplete = new AutocompleteInput(
  "searchInput",
  "searchInput-suggestions",
  {
    onSearch: async (query) => {
      const response = await fetch(`/api/search?q=${query}`);
      return await response.json();
    },
    debounceTime: 500,
    minSearchLength: 2,
  }
);
```

## Constructor Parameters

### `AutocompleteInput(inputId, suggestionsId, options)`

| Parameter       | Type   | Required | Description                     |
| --------------- | ------ | -------- | ------------------------------- |
| `inputId`       | string | Yes      | ID of the input element         |
| `suggestionsId` | string | Yes      | ID of the suggestions container |
| `options`       | object | No       | Configuration options           |

## Configuration Options

| Option            | Type          | Default    | Description                                   |
| ----------------- | ------------- | ---------- | --------------------------------------------- |
| `onSelect`        | function      | `() => {}` | Callback when item is selected                |
| `onSearch`        | function      | `null`     | Async search function                         |
| `debounceTime`    | number        | `300`      | Debounce delay in milliseconds                |
| `minSearchLength` | number        | `0`        | Minimum characters to trigger search          |
| `defaultSelect`   | string/number | `null`     | Value to auto-select when suggestions are set |

### Option Details

#### `onSelect(item, instance)`

Called when user selects an item from suggestions.

**Parameters:**

- `item`: Selected item object `{value, label, description?}`
- `instance`: Reference to the AutocompleteInput instance

#### `onSearch(query)`

Async function for dynamic suggestion loading.

**Parameters:**

- `query`: Search query string

**Returns:** Promise that resolves to array of suggestion objects

#### `defaultSelect`

Automatically selects an item when suggestions are set.

**Values:**

- `string`: Matches against `item.value`
- `number`: Index in suggestions array (0-based)

## Public Methods

### `setSuggestions(suggestions)`

Sets the suggestion list for the autocomplete.

```javascript
autocomplete.setSuggestions([
  { value: "1", label: "First Option" },
  { value: "2", label: "Second Option" },
]);
```

### `updateSuggestions(suggestions)`

Alias for `setSuggestions()`.

### `getValue()`

Returns current selected value.

```javascript
const value = autocomplete.getValue();
// Returns: { label: "Selected Text", value: "selected_value", item: {...} }
```

### `setValue(item, triggerCallback)`

Programmatically sets a value.

```javascript
const item = { value: "1", label: "Option 1" };
autocomplete.setValue(item, true); // true = trigger onSelect callback
```

### `clear()`

Clears the input and selection.

```javascript
autocomplete.clear();
```

### `enable()`

Enables the input field.

```javascript
autocomplete.enable();
```

### `disable()`

Disables the input field and clears it.

```javascript
autocomplete.disable();
```

### `setLoading(loading)`

Shows/hides loading state.

```javascript
autocomplete.setLoading(true); // Show loading
autocomplete.setLoading(false); // Hide loading
```

### `setError(error)`

Shows error message.

```javascript
autocomplete.setError("Something went wrong");
```

### `clearError()`

Clears error message.

```javascript
autocomplete.clearError();
```

## Event Handlers

### Built-in Events

The class automatically handles these events:

- **Input**: Filters suggestions as user types
- **Focus**: Shows all suggestions
- **Click**: Shows all suggestions
- **Blur**: Hides suggestions
- **Keydown**: Handles arrow keys, Enter, Escape

### Keyboard Navigation

| Key         | Action                        |
| ----------- | ----------------------------- |
| `ArrowDown` | Navigate down in suggestions  |
| `ArrowUp`   | Navigate up in suggestions    |
| `Enter`     | Select highlighted suggestion |
| `Escape`    | Close suggestions             |

## Data Format

### Suggestion Objects

```javascript
{
  value: "unique_identifier",    // Required: Unique value
  label: "Display Text",         // Required: Text shown to user
  description: "Optional desc"   // Optional: Additional info
}
```

### Example Data

```javascript
const countries = [
  { value: "us", label: "United States" },
  { value: "uk", label: "United Kingdom" },
  { value: "ca", label: "Canada" },
];

const products = [
  {
    value: "laptop",
    label: "Laptop",
    description: "Electronics",
  },
  {
    value: "phone",
    label: "Smartphone",
    description: "Electronics",
  },
];
```

## Advanced Features

### Cascading Dropdowns

```javascript
// Country selector
const countrySelect = new AutocompleteInput(
  "countryInput",
  "country-suggestions",
  {
    onSelect: (item) => {
      // Clear dependent fields
      clearDependentFields(["state", "city"]);

      // Load states for selected country
      const states = getStatesForCountry(item.value);
      window.autocompleteInstances["stateInput"].setSuggestions(states);
      window.autocompleteInstances["stateInput"].enable();
    },
  }
);
```

### Default Selection

```javascript
const autocomplete = new AutocompleteInput("inputId", "suggestionsId", {
  defaultSelect: "us", // Will auto-select United States
  onSelect: (item) => console.log("Selected:", item),
});

// Set suggestions - defaultSelect will trigger
autocomplete.setSuggestions(countries);
```

### Error Handling

```javascript
const autocomplete = new AutocompleteInput("inputId", "suggestionsId", {
  onSearch: async (query) => {
    try {
      const response = await fetch(`/api/search?q=${query}`);
      if (!response.ok) throw new Error("Search failed");
      return await response.json();
    } catch (error) {
      // Error will be automatically displayed
      throw error;
    }
  },
});
```

## Examples

### Complete Working Example

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Autocomplete Example</title>
    <style>
      /* Include required CSS classes */
    </style>
  </head>
  <body>
    <div class="relative rounded error_wrapper">
      <label for="productInput" class="text-16 text-black">Product</label>
      <div class="relative mt-1.5">
        <div class="flex gap-2">
          <div class="w-full relative">
            <div class="flex items-center relative">
              <input
                id="productInput"
                type="text"
                placeholder="Search products..."
                class="w-full rounded outline-none focus:outline-none px-4 py-3 border border-gray-300 bg-white"
                autocomplete="off"
              />
              <svg
                class="absolute right-3 transform transition-transform"
                width="12"
                height="6"
                viewBox="0 0 12 6"
                fill="none"
              >
                <path
                  d="M11 1L6 5L0.999999 0.999999"
                  stroke="#0A192F"
                  stroke-width="1.5"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
              </svg>
            </div>
            <div
              id="productInput-suggestions"
              class="suggestions-container absolute w-full bg-white border border-gray-300 rounded mt-1 hidden max-h-[200px] overflow-y-auto z-10 shadow-lg"
            ></div>
          </div>
        </div>
      </div>
      <input type="hidden" id="selectedProduct" name="product_id" value="" />
      <p class="text-12 pt-1 text-red-500 hidden error-message">
        Error message will be shown here
      </p>
    </div>

    <script>
      // Initialize autocomplete
      const productAutocomplete = new AutocompleteInput(
        "productInput",
        "productInput-suggestions",
        {
          onSelect: (item) => {
            console.log("Product selected:", item);
            // Handle selection
          },
        }
      );

      // Set initial suggestions
      const products = [
        { value: "laptop", label: "Laptop", description: "Electronics" },
        { value: "phone", label: "Smartphone", description: "Electronics" },
        { value: "tablet", label: "Tablet", description: "Electronics" },
      ];

      productAutocomplete.setSuggestions(products);
    </script>
  </body>
</html>
```

### Async Search Example

```javascript
const searchAutocomplete = new AutocompleteInput(
  "searchInput",
  "searchInput-suggestions",
  {
    onSearch: async (query) => {
      if (query.length < 2) return [];

      const response = await fetch(
        `/api/search?q=${encodeURIComponent(query)}`
      );
      const data = await response.json();

      return data.results.map((item) => ({
        value: item.id,
        label: item.name,
        description: item.category,
      }));
    },
    debounceTime: 500,
    minSearchLength: 2,
    onSelect: (item) => {
      console.log("Search result selected:", item);
    },
  }
);
```

## Troubleshooting

### Common Issues

#### 1. Suggestions Not Showing

- **Check HTML structure**: Ensure suggestions container has correct ID
- **Verify CSS**: Make sure `.suggestions-container` has proper z-index
- **Check data format**: Ensure suggestions array has correct format

#### 2. Events Not Working

- **DOM ready**: Ensure DOM is loaded before initializing
- **Element IDs**: Verify input and suggestions container IDs match

#### 3. Async Search Issues

- **Error handling**: Wrap async functions in try-catch
- **Response format**: Ensure API returns correct data format
- **Network errors**: Handle fetch failures gracefully

#### 4. Cascading Not Working

- **Instance references**: Use `window.autocompleteInstances` for cross-instance communication
- **Clear dependencies**: Always clear dependent fields before setting new data

### Debug Tips

```javascript
// Enable console logging
const autocomplete = new AutocompleteInput("inputId", "suggestionsId", {
  onSelect: (item) => {
    console.log("Selection made:", item);
  },
});

// Check instance state
console.log("Suggestions:", autocomplete.suggestions);
console.log("Current value:", autocomplete.getValue());
console.log("Is open:", autocomplete.isOpen);
```

### Performance Considerations

1. **Debounce timing**: Adjust `debounceTime` based on API response time
2. **Min search length**: Set `minSearchLength` to reduce unnecessary API calls
3. **Suggestion limits**: Limit number of suggestions for better performance
4. **Memory management**: Clear suggestions when not needed

## Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Dependencies

- No external dependencies
- Requires modern JavaScript (ES6+)
- CSS classes for styling (provided in documentation)

---

For more examples and advanced usage, refer to the main implementation file.
