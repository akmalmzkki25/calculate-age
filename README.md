# calculate-age

A single-page age calculator that runs in the browser. Enter a birth date (day, month, year) and it shows the current age in years, months and days.

## Features

- Day, month and year inputs with basic range limits
- Submit button to calculate and Reset button to clear the form
- Messages when a field is empty or the input is not valid
- Dark themed layout styled with plain CSS

## Tech stack

- HTML
- CSS
- JavaScript (no frameworks, no build step)

## Structure

```
my_project/calculate_age.html   markup, styles and script in one file
```

## Run it

No installation is needed. Open `my_project/calculate_age.html` in any modern browser.

## How it works

The script reads the three inputs, compares them with today's date and borrows days from the previous month (using a table of month lengths) or months from the previous year when the current day or month is smaller than the birth day or month. February is treated as 28 days, so leap years are not handled.
