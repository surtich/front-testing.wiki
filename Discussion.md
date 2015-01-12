This is the starting point:

- We want to automate the Cucumber tests defined over the fron-end of a Web application.
- The client application communicates with a Restful server using XHR requests.
- During the tests execution we have no access to the real server and we have to implement a fake Restful server.


The tools we have finally chosen are:

- [Nock](https://github.com/pgte/nock) for the fake Restful server.
- [Cucumber.js](https://github.com/cucumber/cucumber-js) for running the client tests.
- [Zombie](https://github.com/assaf/zombie) for the headless browser.

Conclusions:

We have been able to automate the defined tests.

