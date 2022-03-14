This application is covered by tests on backend, frontend and end-to-end (browser) tests. All tests are located in `spec` folder.

### Backend
![Rspec](https://img.shields.io/badge/Rspec-v4.0.0.beta4-green.svg?logo=Rspec)

Backend tests are written in Ruby using RSpec. To run the tests, run `rspec` on your terminal.

### End-to-end
![Cypress](https://img.shields.io/badge/Cypress-v4.0.1-green.svg?logo=Cypress)

End-to-end tests are written in Javascript using Cypress. To run the tests, run `yarn cypress` and cypress dashboard will open. To run the test suite without cypress dashboard, run `yarn cypress:ci`. Currently, Cypress only support tests on Chrome, so it is a dependency if you want to run end-to-end tests.
