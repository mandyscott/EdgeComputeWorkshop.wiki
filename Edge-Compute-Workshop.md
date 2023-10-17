# 1. Prerequisites

1. Laptop or Computer (Mac/Linux/Windows)

2. Git https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

3. Your preferred development language tooling

> * Fastly currently supports the following languages with SDKs:

> > 1. JavaScript / NodeJS https://docs.npmjs.com/downloading-and-installing-node-js-and-npm
> > > * Compiling JavaScript applications for Compute@Edge requires a recent version of [Node.js](https://nodejs.org/) (>= 16.6). Before building the app, you also need to be able to install dependencies using the [npm package manager](https://www.npmjs.com/) or an alternative.
> > 2. Rust https://www.rust-lang.org/tools/install
> > > * Compiling Rust applications for Compute@Edge requires that you have rustup installed, along with Rust's stable channel and the wasm32-wasi toolchain. Install Rust and its dependencies using rustup so you can begin building Compute@Edge services. More detailed steps can be found at https://developer.fastly.com/learning/compute/#install-language-tooling under the "Rust" section.
> > 3. Go https://go.dev/doc/install
> > > * Compiling Go applications for Compute@Edge requires Go 1.21 or higher.
> > 4. TinyGo https://tinygo.org/getting-started/install/
> > > * Compiling TinyGo applications for Compute@Edge requires [TinyGo](https://tinygo.org/) 0.26.0 or higher.

> * You may also choose to use another language if you are prepared and able to compile your code to a WASM binary (This will be much more work and possibly too time-consuming during this workshop.)

4. Your IDE (Visual Studio Code) or code editor (VIM ftw!)

5. (Mac only - this step is not required for Windows or Linux) Homebrew https://brew.sh/ (There are pre-built binaries for Linux/Windows.)

6. Install the Fastly CLI.

Fastly's CLI "fastly" is an [open-source](https://github.com/fastly/cli) command line tool for interacting with the [Fastly API](https://developer.fastly.com/reference/api). Use it to create services, manage backends and domains, upload VCL or build and deploy Compute@Edge packages. Convenient access to Fastly from where you are working with your code, or from your CI environment
https://developer.fastly.com/learning/tools/cli/#installing

7. Check the installation

`$ fastly version`

# 2. Getting Started Instructions

1. Create a new empty directory for your project and go into it

`mkdir hello-world && cd hello-world` (or the equivalent in your OS)

In this case we are naming the project "hello-world" but feel free to use a name of your choice.

2. Initialise a project

`$ fastly compute init`

Follow the instructions in the prompts:

![fastly-compute-init](https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/ce350c3e-21de-4def-b874-630aae9b6163)

3. Locally run and test

`$ fastly compute serve`

![fastly-compute-init](https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/6c914c86-9295-4a8e-8470-afcd5fd69879)

Visit the URL provided in the output. It should look like this "http://127.0.0.1:7676". If everything works as expected you should see this in the terminal:

<img width="704" alt="Screenshot 2023-10-17 at 12 39 41 pm" src="https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/58c89ce3-6124-420a-958f-6634e070b9a5">

In your browser you should see this:

<img width="1164" alt="Screenshot 2023-10-17 at 12 40 15 pm" src="https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/9ee999b0-e1e0-4ef9-9636-44575e414e11">

# 3. Publish and Run on Fastly

1. Create a Fastly API User Token https://docs.fastly.com/en/guides/using-api-tokens (not an Automation token for now).

2. Set up your credentials in the Fastly CLI. This is optional until you reach the publish or deploy step and want to push your code to Fastly. For this, you will need your API Token.

`$ fastly profile create`

3. Push to Fastly

`$ fastly compute publish`

# 4. Exercises

## 1. Hello World

If you have not done so already following the instructions above, do `fastly compute init` for the language of your choice.

${\color{fuchsia}Challenge: }$ Update the contents of the page to include your name or some other recognizable change.

${\color{lightgreen}Answer: }$ I changed the title and replaced the iframe with my own content.

<img width="618" alt="Screenshot 2023-10-17 at 1 00 09 pm" src="https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/cb8baab2-e0f6-4746-aee3-bd3bac314b84">
<img width="391" alt="Screenshot 2023-10-17 at 1 13 19 pm" src="https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/375d2a98-758a-4ed4-989c-250b0ba2dc78">

## 2. Caching Concepts

## 3. Load Balancing

https://developer.fastly.com/learning/concepts/load-balancing/

## 4. Service Chaining and Shielding

![Service Chaining](https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/448f1232-ec0c-4f2e-8e4f-0810f1d51848)

Currently, Compute@Edge does not support shielding
![Shielding](https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/1f00aaf3-ad66-41e6-b29c-abf8ded27270)

![Chaining vs Shielding](https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/5ba8f287-7530-403c-9d6f-690690ebb0f8)

<img width="1788" alt="Screenshot 2023-10-16 at 7 56 44 pm" src="">
