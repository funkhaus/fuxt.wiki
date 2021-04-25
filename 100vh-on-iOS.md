To address the [infamous 100vh on iOS bug/feature](https://medium.com/@susiekim9/how-to-compensate-for-the-ios-viewport-unit-bug-46e78d54af0d), this theme has a CSS var called `--unit-100vh` that is updated from a function in `/layouts/default.vue` called `set100vhVar()`.

You can simply use the CSS `height: var(--unit-100vh); transition: height 0.4s ease-in-out;` and it will work across all devices smoothly.
