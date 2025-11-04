# Playwright Automation with Typescript (Page object model)

This is a boilerplate template to start automation testing for any web application. The page object model is used to structure the test.

## Built With

- [Playwright](https://playwright.dev)
- [Typescript](https://www.typescriptlang.org/)

## Installation

Prerequisites:
NodeJS 14(or above) and Java 8 (or above)

- Clone the repo using the below URL
https://github.com/priteshusadadiya/playwright-typescript.git
- Navigate to the folder and install npm packages using:
```bash
- npm install
```

- Install Playwright browsers
```bash
- npx @playwright/test install
```

## Usage

- Run all the spec files present in the "./tests" directory by using the below command
```bash
npm run test
```
- Run specific spec file
```bash
npx playwright test tests/{specfile_name.ts}
```

- To generate allure report 
```bash
npm run test:reporter 
npm run open:allure-report
```

## Contributing

Pull requests are welcome. For significant changes, please open an issue first
to discuss what you would like to change.
