# Fastly Forward 2023
## Prerequisites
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
4. (This step is required for Mac only) Homebrew https://brew.sh/ (There are pre-built binaries for Linux/Windows.)
5. Install the Fastly CLI
Fastly's CLI "fastly" is an [open-source](https://github.com/fastly/cli) command line tool for interacting with the [Fastly API](https://developer.fastly.com/reference/api). Use it to create services, manage backends and domains, upload VCL or build and deploy Compute@Edge packages. Convenient access to Fastly from where you are working with your code, or from your CI environment
[https://developer.fastly.com/learning/tools/cli/#installing](https://developer.fastly.com/learning/tools/cli/#installing)
6. Check the installation
`$ fastly version`
## Getting Started Instructions
2. Initialise a project
`$ fastly compute init`
3. Locally run and test
`$ fastly compute serve`
## Publish and Run on Fastly
1. Fastly API Token https://docs.fastly.com/en/guides/using-api-tokens
2. Setup your credentials
This is optional until you reach the publish or deploy step and want to push your code to Fastly.
For this, you will need your API Token.
`$ fastly profile create`
4. Push to Fastly
`$ fastly compute publish`

