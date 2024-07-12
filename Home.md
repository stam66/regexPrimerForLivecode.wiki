## Introduction
LiveCode provides search and replace functions, but these are predicated on the string being searched for being known. Where that isn’t the case, LiveCode provides regex-based functions.

Regex refers to searching for a _pattern_ of text rather than a specific string - for example an email, a telephone, or even the area code from the telephone number. And that’s exactly what regex is - a string that describes a specific _pattern_ of text. 

At first glance regex can seem impenetrable because the syntax is extremely laconic and definitely un-LiveCode-ish. Operators (metacharacters) are usually 1 or 2 chars and it’s possible to generate rather bewildering regex. 

For example, [a post on StackOverFlow](https://stackoverflow.com/questions/201323/how-can-i-validate-an-email-address-using-a-regular-expression) suggests the below as best regex to validate an email by the RFC 5322 standard, and it’s breathtaking - but it covers every conceivable permutation of a valid email, including using an IP address as the server part:

```(?:[a-z0-9!#$%&'*+/=?^_\`{|}~-]+(?:\.[a-z0-9!#$%&'*+/=?^_`{|}~-]+)*|"(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21\x23-\x5b\x5d-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])*")@(?:(?:[a-z0-9](?:[a-z0-9-]*[a-z0-9])?\.)+[a-z0-9](?:[a-z0-9-]*[a-z0-9])?|\[(?:(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9]))\.){3}(?:(2(5[0-5]|[0-4][0-9])|1[0-9][0-9]|[1-9]?[0-9])|[a-z0-9-]*[a-z0-9]:(?:[\x01-\x08\x0b\x0c\x0e-\x1f\x21-\x5a\x53-\x7f]|\\[\x01-\x09\x0b\x0c\x0e-\x7f])+)\])```

This may seem overly complex and that a simpler validation could be done using LiveCode, but consider simple issues like not allowing 2 consecutive dots `..` in any part of the email, only having one “@“ symbol, having valid chars in respective local and domain portions as well as valid top-level domains. It rapidly becomes a complex task to allow for all the legal email format permutations and too unwieldy to do well with standard LiveCodeScript. 

Regex is more or less a universal format, which means the solutions for almost any pattern to search for are available online. The only caution is that there are a few different “flavours” of regex that may have a small number of differences and some regex may need modification to work with LiveCode, which implements the PCRE flavour of regex.

Within LiveCode, a regex pattern is passed as a parameter to match and replace functions.
Most commonly used are  [`matchText()`](#) and [`replaceText()`](#) functions. 
[`matchChunk()`](#) is another LC function that takes regex as an argument and returns the start and end offsets for matched patterns. The 
