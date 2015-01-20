## This is the starting point:

- We want to automate the Cucumber tests defined over the fron-end of a Web application.
- The client application communicates with a Restful server using XHR requests.
- During the tests execution we have no access to the real server and we have to implement a fake Restful server.
- We want to use Node.

## The tools we have finally chosen are:

- [Nock](https://github.com/pgte/nock) for the fake Restful server.
- [Cucumber.js](https://github.com/cucumber/cucumber-js) for running the client tests.
- [Zombie](https://github.com/assaf/zombie) for the headless browser.

## Conclusions:

We have been able to automate the defined tests.

Although we have found a couple of drawbacks:

- We have not been able to use the latest version of Zombie (currently 2.5.1) because a problem to test an XHR request to return a response with an error statusCode (4xx or 5xx). See [issue](https://github.com/assaf/zombie/issues/835).
- Zombie is very fast because It is not using a real browser but has the disadvantage that it could happen that the behavior of the application with Zombie differs from a real browser. However this has not happened in simple tests performed.

## Other tested tools:

- [Stubby](https://github.com/mrak/stubby4node): We have discarded this tool because it is not a fake server, but rather a DSL server. Stubby does not intercept requests, instead what it does is start a real server. This can cause problems of automation like need for permissions, DNS resolution, etc.

Stubby can be useful when the tests can not be run in the same process than the mock Web server, since then it will be necessary to start a real server.

An interesting feature of Stubby is that you can add or modify endpoints by doing HTTP calls. So, you can, for example, change the server response between the first and second invocation of an endpoint. With Nock we can do something similar with the `times` function ([see example](https://github.com/IGZJavierPerez/front-testing/blob/nock%2Bzombie%2Bcucumber/nock/server.js))

- [Mock Server](http://www.mock-server.com/): It is a tool very similar to Nock. We preferred Nock because it has seemed more intuitive and easy to use.

- [CasperJS](http://casperjs.org/): Although it has a more powerful interface than Zombie, it has not been possible for us to integrate with Cucumber.js. The reason is that Casper is running as an independent program and not like a Node library. As it turns out Cucumber.js is a separate program too, there is no way to integrate both easily.

- [SppokyJS](https://github.com/WaterfallEngineering/SpookyJS): It is a tool to embed CasperJS into Node. We have discarted it becaause there is a problem when running the [Cucumber example](https://github.com/WaterfallEngineering/SpookyJS/tree/master/examples/cucumber). In any case, Spooky requires a lot of extra configuration to integrate with Cucumber and we believe that is not the right solution. Furthermore Cucumber scenarios need to be defined in a special way (see the last step):

```cucumber
Scenario: Forward
  Given I go to "/1.html"
  And I go to "/2.html"
  And I go to "/3.html"
  And I go back
  When I go forward
  Then I should be on "3\.html"
  And run
```

- [Webdriver](http://docs.seleniumhq.org/projects/webdriver/) using [WebDriverIO](http://webdriver.io/) and [WD](https://github.com/admc/wd) clients. We have had problems with XHR requests. We think it is because WebDriver runs the client application in a different process than Node is running, therefore, Nock is unable to intercept XHR requests. One possible solution would be to use Stubby rather than Nock but we have already explained why we do not like Stubby.

## Tools we would like to try:

- [Sinon.js](http://sinonjs.org/): It has a fake server and we want to compare with Nock.

- [Karma](http://karma-runner.github.io/0.12/index.html): It would allow to run the tests in real browsers.

- [karma-cucumberjs](https://github.com/s9tpepper/karma-cucumberjs): To integrate Karma with Cucumber.

- [Capybara](https://github.com/jnicklas/capybara) with JavaScript driver.

- [Buster.JS](http://docs.busterjs.org/en/latest/)

- [Hock](https://github.com/mmalecki/hock): Nock based library but starting a real server.

- [Shmock](https://github.com/xetorthio/shmock): Built on the top of Express, it is a real HTTP server.

- [Pretender](https://github.com/trek/pretender) Seems similar to Nock.

- [Pact](https://github.com/realestate-com-au/pact): Mock server written in Ruby
