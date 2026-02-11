# Using XPath to Sum Array Values

In Power Automate, summing values from a JSON array usually requires
looping through the array. However, a best-practice alternative is to
convert the JSON array into XML and use XPath aggregation functions,
such as `sum()`.

## Sample Array

``` json
[
  { "subject": "Mathematics", "marks": 95 },
  { "subject": "Physics", "marks": 88 },
  { "subject": "Chemistry", "marks": 92 },
  { "subject": "English", "marks": 85 },
  { "subject": "Computer Science", "marks": 98 }
]
```

## Sum the Marks Using XPath

``` text
xpath(
    xml(
        json(
            concat('{"root":{"item":', variables('Marksheet'), '}}')
        )
    ),
    'sum(/root/item/marks)'
)
```

## Explanation

-   **concat()** -- Wraps the JSON array inside a root object because
    `xml()` cannot process a raw array.
-   **json()** -- Parses the constructed JSON text into a JSON object.
-   **xml()** -- Converts the JSON object to XML.
-   **xpath()** -- Executes XPath over the XML.
-   **sum(/root/item/marks)** -- Adds all marks values.

## XPath Functions Available in Power Automate (XPath 1.0)

### 1. Node / Position Functions

-   `last()` -- Returns last node position
-   `position()` -- Returns current node position
-   `count(node-set)` -- Counts nodes
-   `id()` -- Selects nodes by ID

### 2. String Functions

-   `string()`
-   `concat()`
-   `starts-with()`
-   `contains()`
-   `substring()`
-   `substring-before()`
-   `substring-after()`
-   `string-length()`
-   `normalize-space()`
-   `translate()`

### 3. Boolean Functions

-   `boolean()`
-   `not()`
-   `true()`
-   `false()`
-   `lang()`

### 4. Number Functions

-   `number()`
-   `sum(node-set)`
-   `floor()`
-   `ceiling()`
-   `round()`

### Conversion Helpers

-   `string()`
-   `number()`
-   `boolean()`

## Functions Not Available in XPath (Power Automate)

XPath 1.0 does not provide: - `sub()` - `avg()` - `min()` - `max()` -
Arithmetic aggregation functions other than `sum()`

These must be performed using Power Automate expressions instead.

## Example -- Using contains()

Check if any subject contains **"Math"**:

``` text
xpath(
    xml(
        json(
            concat('{"root":{"item":', variables('Marksheet'), '}}')
        )
    ),
    'contains(string(/root/item/subject), "Math")'
)
```
