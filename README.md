# Is Domain Valid
Dependency free domain name syntax validator with TLD checking and IDN support. See below examples to check what the validator checks for:

### Valid examples

```javascript
example.com
sub.example.com // allowSubdomain option is required
exa-mple.com
xn--c1yn36f.com // allowIdn option is required
*.wildcard.com // allowWildcard and allowSubdomain options are required
_dmarc.example.com // allowUnderscore and allowSubdomain options are required
```

### Invalid examples

The validator rejects leading, consecutive and trailing dots even when `checkTld` is `false`.

```javascript
123
123.123 // checkTld option is required
example
.example.com
example..com
example.com.
exam_ple.com // rejected by default unless allowUnderscore is true
-example.com
example-.com
exa--mple.com
example.doesnotexist // checkTld option is required
xn--c1yn--bb.com
*.com
example.*.com
```

## Installation

Install the library with `npm install is-domain-valid`.

## Usage

```javascript
const isDomainValid = require('is-domain-valid');
const res = isDomainValid('example.com');
if (res.result) {
  console.log('Domain is valid');
} else {
  console.error(`Domain is not valid because of: ${res.message}`);
}
```

## Options

Options can be passed as a second argument in `isDomainValid` function:

```javascript
const defaultOptions = {
  checkTld: true,
  allowIdn: true,
  allowSubdomain: true,
  allowWildcard: false,
  allowUnderscore: false
};
const res = isDomainValid('example.com', defaultOptions);
```

### Underscores in DNS names

Set `allowUnderscore` to `true` for DNS names such as those used by DMARC and SRV records.
This permits `_` anywhere in a label. All other checks, including label length and TLD validation, still apply.
Keep the default value (`false`) when validating hostnames.

```javascript
const options = { allowUnderscore: true };

isDomainValid('_dmarc.example.com').result;             // false
isDomainValid('_dmarc.example.com', options).result;    // true
isDomainValid('_sip._tcp.example.com', options).result; // true
isDomainValid('exam_ple.com', options).result;          // true
```

## Contributing

Pull requests are welcome. Run the tests with `npm test`.

## Author

Adam Blok: https://github.com/adamblok

## License

MIT
