## This is the starting point:

- We want to automate the Cucumber tests defined over the fron-end of a Web application.
- The client application communicates with a Restful server using XHR requests.
- During the tests execution we have no access to the real server and we have to implement a fake Restful server.

## The tools we have finally chosen are:

- [Nock](https://github.com/pgte/nock) for the fake Restful server.
- [Cucumber.js](https://github.com/cucumber/cucumber-js) for running the client tests.
- [Zombie](https://github.com/assaf/zombie) for the headless browser.

## Conclusions:

We have been able to automate the defined tests.

Although we have found a couple of drawbacks:

- We have not been able to use the latest version of Zombie (currently 2.5.1) for a problem to test an XHR request to return a response with an error statusCode (4xx or 5xx). See [issue](https://github.com/assaf/zombie/issues/835).
- Zombie is very fast to not use a real browser but has the disadvantage that it could happen that the behavior of the application with Zombie differs from a real browser. However this has not happened in simple tests performed.
