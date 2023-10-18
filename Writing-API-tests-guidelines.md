In this wiki, we will describe how to write API tests and what you need to know before work

We use [RSpec](https://rspec.info/) gem for test managing. 
RSpec guide you can find [here](https://semaphoreci.com/community/tutorials/getting-started-with-rspec)

Also [Factory Bot](https://www.rubydoc.info/gems/factory_bot/file/GETTING_STARTED.md) for building payloads

There is also a guide in [the Readme file](https://github.com/Teladoc/acceptance_tests_redesign/blob/master/api/README.md) in the API project

## API Decision table 

A schema that allows you easily understand if you need to write API tests

![API Decision table](https://github.com/Teladoc/acceptance_tests_redesign/assets/107187126/de59f690-98ca-4735-b907-4d782aac2095)

## API tests structure

* `configuration` - configuration files for API tests. There are configuration files for gems (e.g. Allure, Logger, FactoryBot, faker, etc)
* `helpers` - helpers that store methods or other required information to use them inside tests. In other words, to reuse shared code inside tests

**There are some predefined helpers** that could simplify test writing
* `api_helper` - use to predefine let with a short helper name to use inside tests (like a variable name)
* `data_usage_helper` - use to store and reuse data in your tests
* `endpoints_helper` - use to create API class endpoints for method calls, located in the service folder
* `generators_helper` - use to predefine `let()` with short generators name to use inside tests.
<br>

* `teladoc` - API tests (in other words - spec files) related to the Teladoc project. Add specs for the Teladoc project here.

As you know how everything is organized, read [a short guide about writing RSpec tests](https://semaphoreci.com/community/tutorials/getting-started-with-rspec). You can start by creating a basic scaffold for your future tests

## Creating RSpec scaffold for API tests

* Create a `file_name_spec.rb` file. Important: `_spec.rb` at the end of the file name is required as your file will not be defined as a test file
* Start by using the `describe` block to group the end-to-end tests
* Within the `describe` block, use the `context` (or `describe`) block to further organize the tests based on specific scenarios or functionalities. You can use as many contexts or describe blocks to organize, as you need. But don’t overdo it
* Use the `let` block to define variables that can be shared across examples within the same describe or context block. Inside the `it` block it will create a new variable or call. This can be useful for setting up and reusing data(in other words - parametrization)
* Inside each `context` or `describe` block, you can use the `before` block to set up any necessary preconditions or common steps before running the tests. This can include things like authenticating a user, creating test data, or setting headers
* Use the `it` block to define individual end-to-end test cases. Within the `it` block, simulate real-world scenarios by making API requests and performing assertions on the response
* Use assertions like `expect` or RSpec expectations to validate the API response
* Use the `after` block to set up any necessary actions or common steps after running the tests

All examples can be found in `_spec` files

## Rules for API test creation

### UI e2e tests
* Use a decision table when you have a bunch of users and a bunch of flows. Each flow and each user need to be verified at least once. That means that each type of user should cover different flows.
* Randomize components population on the screens. That means that the first test checkboxes should be selected, but the next test shouldn't. Such elements as inputs (required fields) should be populated every time.
* When you are not sure about the optional field that needs to be filled/checked, you should think about end-user behavior. If the current case looks like not real, skip it.
* Verify the final result **ONLY** (consultation is created, a user is created, billing is updated, etc).
* When you need to verify that javascript works and the component is updated, just create integration tests where you verify the actual state on the screen.

### API tests
* All possible flows and variations (except those covered on UI) need to be covered via API test
* Verify only the final result (consultation is created, the user is created, billing is updated, etc)
* Each possible screen state with populated data (variants of populated data) should be tested in each flow, without all possible parameters (field 1 + value 1, field 1 + value 2, etc.): 
  * All field's first value
  * All field's second value

Here is an explanation of this point

![Fields and values](https://github.com/Teladoc/acceptance_tests_redesign/assets/107187126/645eab5d-a8f2-449d-ba68-089bbc888ab6)

## How to write a test

When you create a basic scaffold for your future test, **complete the flow via UI with the enabled Network tab**, where you can get the latest call you need

<img width="660" alt="api_info" src="https://github.com/Teladoc/acceptance_tests_redesign/assets/107187126/b526adbc-92cc-489f-a0f3-ab0438bb66e1">

After that copy all required information to the framework and [build the payload](https://github.com/Teladoc/acceptance_tests_redesign/wiki/API-Calls-Implementation) using the factory for factory_bot (payload, request URL, request method)

All related **factories for MAPI** can be found in `service/mobile_api/factories`

Additional information about building payload can be found [here](https://github.com/Teladoc/acceptance_tests_redesign/wiki/API-Calls-Implementation)

When you create a payload, **build it for your future call** (using FactoryBot.build(:payload_name)). Predefined calls can be found in the `helpers` folder. In these helpers there are methods, that generate a payload, merge them with parameters(if needed), and then make a call to the required service and return the payload for future actions with it. 

Now **test this payload** for required parameters using [RSpec expectations](https://www.rubypigeon.com/posts/rspec-expectations-cheat-sheet/)

## Our Conventions for RSpec

* On the high-level `describe` (the first one) block provide information about the test type, project, and what will be tested (example: API: Teladoc: Request a dermatology visit)
* Use `let` for variables
* Use `let` for parametrization
* Use `before` for preconditions or similar steps for tests
* Use `context` and `describe` to divide tests and functionality for a better understanding of what is going on. Try to provide as much information as possible
* Write what you check for the `it` name block
* Do not be afraid to use a few expectations inside the `it` block in case you do not need to do additional actions after checks
* Try not to use `shared_examples` for your tests
* Use `traits` for factories and build them with traits you need

## Brief describe all required steps to write an API test
1. Create a scaffold for your future test using the `_spec` file
2. Proceed with UI flow with the enabled Network tab and gather the required information for your test (payload, request URL, request method)
3. Create a factory with a payload using FactoryBot or use the existing one
4. Create an API call where you build your payload, build a request, send it, and return a response to check it
5. Finish your `_spec` file scaffold with all required data, method calls, etc
6. Check results using RSpec expectations
7. Run the test and check the result