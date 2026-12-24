# Onliner UI Tests

UI autotests for [onliner.by](https://www.onliner.by): product search and shopping cart.

## Stack

Java 21, Selenium 4, JUnit 5, Gradle, Allure, Jenkins

## What is tested

- product search
- adding a product to the cart
- checking the product in the cart
- removing a product from the cart

## Project structure

- `core` - WebDriver factory and element wrapper
- `pages` - page objects
- `test`, `suite` - tests and test suites
- `utils` - logging listener, screenshot on failure

## Run

```bash
./gradlew test -Dbrowser=chrome          # all tests
./gradlew sanityTest -Dbrowser=firefox   # main page tests only
./gradlew allureReport
```

Chrome runs in headless mode. The tests use the live site, so they depend on its current layout and product list.
