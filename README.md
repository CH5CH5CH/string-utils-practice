# string-utils-practice

A tiny string utility library. This repo exists to practice the GitHub pull request workflow.

## Functions

- `capitalize(str)` - uppercases the first letter of a string.
- `reverse(str)` - reverses a string.
- `isPalindrome(str)` - checks whether a string is a palindrome, ignoring case and non-alphanumeric characters.

## Usage

```js
const { capitalize, reverse, isPalindrome } = require('./src/stringUtils');

capitalize('hello'); // 'Hello'
reverse('hello');    // 'olleh'
isPalindrome('A man, a plan, a canal: Panama'); // true
```

## Testing

Run the test suite with:

```bash
npm test
```
