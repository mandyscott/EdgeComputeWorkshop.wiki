# 1. Prerequisites

1. Laptop or Computer (Mac/Linux/Windows)

2. Git https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

2. Your preferred development language toolchain

> * Fastly currently supports the following languages with SDKs:

> > * JavaScript / NodeJS https://docs.npmjs.com/downloading-and-installing-node-js-and-npm
> > * Rust https://www.rust-lang.org/tools/install
> > * Go https://go.dev/doc/install
> > * TinyGo https://tinygo.org/getting-started/install/

> * You may also choose to use another language if you are prepared and able to compile your code to a WASM binary (This will be much more work and possibly too time-consuming during this workshop.)

3. Your IDE (Visual Studio Code) or code editor (VIM ftw!)

4. (Mac only - this step is not required for Windows or Linux) Homebrew https://brew.sh/ (There are pre-built binaries for Linux/Windows.)

5. Install the Fastly CLI.

Fastly's CLI "fastly" is an [open-source](https://github.com/fastly/cli) command line tool for interacting with the [Fastly API](https://developer.fastly.com/reference/api). Use it to create services, manage backends and domains, upload VCL or build and deploy Compute@Edge packages. Convenient access to Fastly from where you are working with your code, or from your CI environment
https://developer.fastly.com/learning/tools/cli/#installing

6. Check the installation

`$ fastly version`

# 2. Getting Started Instructions

1. Initialise a project

`$ fastly compute init`

2. Locally run and test

`$ fastly compute serve`

# 3. Publish and Run on Fastly

1. Fastly API Token https://docs.fastly.com/en/guides/using-api-tokens

2. Set up your credentials. This is optional until you reach the publish or deploy step and want to push your code to Fastly. For this, you will need your API Token.

`$ fastly profile create`

3. Push to Fastly

`$ fastly compute publish`

# 4. Exercises

## 1. Hello World

1. If you have not done so already, do `fastly compute init` for the language of your choice.
2. Update the contents of the page to include your name or some other recognizable change.

## 2. Caching Concepts

## 3. Load Balancing

https://developer.fastly.com/learning/concepts/load-balancing/

## 4. Service Chaining and Shielding

![Service Chaining](https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/448f1232-ec0c-4f2e-8e4f-0810f1d51848)

Currently, Compute@Edge does not support shielding
![Shielding](https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/1f00aaf3-ad66-41e6-b29c-abf8ded27270)

![Chaining vs Shielding](https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/5ba8f287-7530-403c-9d6f-690690ebb0f8)

<img width="1788" alt="Screenshot 2023-10-16 at 7 56 44 pm" src="">
