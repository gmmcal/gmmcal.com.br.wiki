[![CodeClimate Maintainability](https://api.codeclimate.com/v1/badges/b5a87ae608a9e3957042/maintainability)](https://codeclimate.com/github/gmmcal/gmmcal.com.br/maintainability)
[![CodeClimate Test Coverage](https://api.codeclimate.com/v1/badges/b5a87ae608a9e3957042/test_coverage)](https://codeclimate.com/github/gmmcal/gmmcal.com.br/test_coverage)

This application is covered by tests on backend, frontend and end-to-end (browser) tests. All tests are located in `spec` folder.

### Backend
![Rspec](https://img.shields.io/badge/Rspec-v4.0.0.beta3-green.svg?logo=Rspec)

Backend tests are written in Ruby using RSpec. To run the tests, run `rspec` on your terminal.

### Frontend
![Jest](https://img.shields.io/badge/Jest-v24.9.0-green.svg?logo=Jest)

Frontend tests are written in Javascript using Jest. To run the tests, run `yarn test` and test suite will be running in watch mode. To run the test suite without test mode, you can run `yarn test:once`.

### End-to-end
![Cypress](https://img.shields.io/badge/Cypress-v3.8.1-green.svg?logo=Cypress)

End-to-end tests are written in Javascript using Cypress. To run the tests, run `yarn cypress` and cypress dashboard will open. To run the test suite without cypress dashboard, run `yarn cypress:ci`. Currently, Cypress only support tests on Chrome, so it is a dependency if you want to run end-to-end tests.
