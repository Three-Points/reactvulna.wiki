> This section will be to explain the vulnerabilities regarding good web security practices.

## Introduction

As developers, we must be as safe as possible when developing a software product.

Sometimes, we need to adjust our standards to try to intend complete and cover all vulnerabilities. Understand that nothing it will maintain covered.

> Before all, we need a tool that requirements scanner ex. [nodejs scanner](https://github.com/ajinabraham/nodejsscan) or [Synk](https://snyk.io/).

In order of analysis, I've documented the vulnerabilities of this project with Snyk.

After of initialize account and add the project to inspect, We have a little dashboard with a resume of our vulnerabilidades.

## False positive

To start document this project, I will analyze the false positives. For example, taking the next case:

![false_positive](https://github.com/Three-Points/zentrity/blob/development/project/assets/false_positive.png)

This dependency, when use a builder such as webpack, vite or babel, we can use the best practices to start development and use that tool around of the environment case.

`Webpack Dev Server` is a dependency with the propuse to launch an environment development. So, this case is a false positive but only when change the dependency to `devDependencies`.

> Note.
> It's recommendable to install the difference dependencies thinking to propose.

## Vulnerabilities

To understand, the vulnerabilities are cases that wrapper issues related to security cases. Sometimes, the vulnerability couldn't fix because we need to work deeper but the dependency does not allow it.

The next example, Snyk detected a vulnerability to CORS.

![vulnerability_1](https://github.com/Three-Points/zentrity/blob/development/project/assets/vulnerability_1.png)

`Node-Fetch` define a correct use to avoid CORS:
1. Create and keep anonymous the session thats the application works, using the correct environment variables.
2. Create a configuration module thats doesn't expose the variables to connect our application.

> Using this recommendation, the vulnerability around of API communication will be reducing.

The last example thats Snyk detected regarding to vulnerability is XSS.

![vulnerability_1](https://github.com/Three-Points/zentrity/blob/development/project/assets/vulnerability_2.png)

In this case, the react component show how create a node of the application. The case is risk because react is a SPA or Single Page Application where dynamically creates a html file with what is necessary to hydrate the information.

> Before, the servers have a versioning of styles and content. They only serve static content.

To remove this feature or replace with dynamic content using component function rendering should be enough.
