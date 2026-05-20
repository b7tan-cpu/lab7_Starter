### 1) Where would you fit your automated tests in your Recipe project development pipeline? Select one and explain why.

I would fit automated tests **within a Github action that runs whenever code is pushed**.

This is the best option because it automatically checks the code every time someone pushes changes to the repository. It helps catch bugs early and makes sure new changes do not break existing features. It is also better than only running tests manually because developers might forget to run them before pushing.

---

### 2) Would you use an end to end test to check if a function is returning the correct output? Why or why not?

No.

I would not use an end to end test to check if a function is returning the correct output. End to end tests are mainly used to test user flows and interactions in the browser. To check whether a function returns the correct output, I would use a unit test instead.

---

### 3) What is the difference between navigation and snapshot mode?

Navigation mode analyzes the page right after it loads, so it is useful for checking page loading performance.

Snapshot mode analyzes the page in its current state, so it is better for finding accessibility issues, but it does not measure loading performance or JavaScript/DOM changes.

---

### 4) Name three things we could do to improve the CSE 110 shop site based on the Lighthouse results.

Based on the Lighthouse results, three things we could do to improve the CSE 110 shop site are:

1. Add a `lang` attribute to the `<html>` element, such as `<html lang="en">`.
2. Add a meta description to improve SEO.
3. Review and fix the issues shown in the Chrome DevTools Issues panel, such as improving security best practices with CSP or HSTS.





